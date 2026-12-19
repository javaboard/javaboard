# 설계 검토 03 · 홈페이지와 게시판 성능

**스킨 정리 완료 후 교차 검토 예정 · 메인테이너 결정 전**

기준은 [javaboard 4973ec59](https://github.com/2cpukr/javaboard/commit/4973ec59)와 [2cpu-custom a582dc9](https://github.com/2cpukr/2cpu-custom/commit/a582dc9)다. 스킨 정리가 끝나면 두 저장소의 새 기준 커밋을 댓글에 적고, 아래 결과가 여전히 유효한지 확인한다. 스킨 정리로 해결된 항목은 따로 표시한다.

## 먼저 확인할 문제

게시판 20개 중 하나만 홈에 배치하고 전체 최근 글을 빼도 첫 요청에서 게시글 조회가 32회 발생했다. 댓글 하나를 등록한 뒤에는 21회 발생했다. **표시할 항목을 조회 전에 결정하는 R01을 먼저 검토하고, 남는 중복을 기준으로 R02와 R03의 범위를 정하자.**

| 비회원 홈의 조건 | Hibernate SQL 중 `from articles` 횟수 |
|---|---:|
| 기본 배치, 첫 요청 | 32 |
| 위젯 하나만 배치, 첫 요청 | 32 |
| 위젯 하나만 배치, 캐시가 채워진 뒤 | 0 |
| 해당 게시판에 댓글 하나 등록 후 첫 요청 | 21 |

다음 표는 **전체 Hibernate SQL**을 센 결과다. 두 배치에서 반복 요청의 횟수가 같았다.

| 화면 | 비회원 | 로그인 회원 |
|---|---:|---:|
| 홈 | 1 | 4 |
| 게시판 목록 | 1 | 7 |
| 글 읽기 | 4 | 12 |

### 재현 조건과 한계

1. 별도 임시 사본의 [PageQueriesTest](../../src/test/java/com/javaboard/controller/board/PageQueriesTest.java)에 측정용 메서드를 추가했다. H2 메모리 DB를 쓰고 `.env`를 불러오지 않았다. 코어에 `JAVABOARD_CUSTOM_DIR`로 사이트의 `custom/`을 연결했다. 사이트 Java 코드까지 합친 운영 빌드는 측정하지 않았다.
2. 테스트 설정에서 캐시 시간 0초 지정들을 제거해 기본값을 쓰고, 기존 테스트의 게시판 설정·ACL 캐시 60초와 조회수 반영 간격 10초를 적용했다. 기존 게시판에 글 2개와 댓글 1개를 두고, 공개 그룹에 빈 게시판 19개를 추가했다.
3. 기본 배치와 `home.left=pageq_board`, 오른쪽 비움 조건을 별도 실행했다. 홈 첫 요청을 [SqlLog.during](../../src/test/java/com/javaboard/support/SqlLog.java)으로 감쌌다. 두 번째 배치에서는 2cpu 머리글이 있고 `recent-posts`가 없는지 확인했다. 작성자가 두 번째 글에 댓글을 추가한 직후 비회원 홈을 다시 측정했다.
4. 비회원과 작성자가 각 화면을 한 번 연 다음 두 번씩 반복했다. SQL 수는 두 번 모두 같았다. 검사기가 다른 스레드의 SQL도 기록할 수 있다. 원래 테스트에는 측정용 메서드가 없고 이 PR에도 포함하지 않았다.

운영 PostgreSQL의 지연 시간, 동시 처리량, 브라우저 렌더링 시간은 측정하지 않았다. SQL 횟수만으로 응답 시간의 개선 폭을 예측하지 않는다.

## R01. 실제로 표시하는 홈 위젯만 준비한다

[BoardHomeService](../../src/main/java/com/javaboard/service/board/BoardHomeService.java#L65-L100)는 메뉴 앞쪽 최대 12개 게시판의 위젯과 전체 최근 글을 준비한다. 이후 [index.html](../../src/main/resources/templates/index.html#L11-L24)이 [HomeLayout](../../src/main/java/com/javaboard/service/board/HomeLayout.java)을 호출해 표시할 항목을 고른다.

배치와 접근 권한으로 필요한 게시판을 먼저 정하고, 사용자 지정 배치에 `recent`가 없으면 전체 최근 글 조회를 건너뛰자. 같은 위젯을 두 번 놓아도 데이터는 한 번만 준비한다. 기본 배치, 기존 12개 제한, 본인 글만 보이는 게시판 제외와 스킨별 부가 데이터가 유지되는지 확인한다. 위젯 하나만 표시할 때 다른 게시판의 글을 조회하지 않는지 검사해 달라.

## R02. 게시판별 최근 글 조회 결과를 재사용한다

[ArticleQueryService](../../src/main/java/com/javaboard/service/board/ArticleQueryService.java#L136-L161)의 전체 최근 글과 위젯 조회가 겹친다. 첫 요청의 32회는 전체 20회와 위젯 12회다. 댓글 변경 시 [HomeCache](../../src/main/java/com/javaboard/service/board/HomeCache.java)가 해당 게시판이 포함된 전체 최근 글 목록도 비워 20회와 위젯 1회가 다시 발생했다.

[기존 인덱스 조회의 근거](../../src/main/java/com/javaboard/repository/board/ArticleSummaryRepository.java#L48-L54)를 고려해 게시판별 최신 글 조회를 유지하자. 한 요청에서 두 목록에 필요한 수 중 큰 값만큼 한 번 읽는 방법과, 변경된 게시판의 후보만 갱신해 전체 상위 10개를 다시 구성하는 방법을 비교해 달라. 목록·읽기 권한, 비밀 전환, 삭제, 댓글 수, 서로 다른 스킨의 표시 개수를 확인한다. 사용자별 결과가 잘못 공유되지 않도록 한다.

## R03. 캐시가 비었을 때 같은 조회가 겹치는지 확인한다

[VisitorCache.get](../../src/main/java/com/javaboard/service/board/VisitorCache.java#L29-L43)은 [RecentCache](../../src/main/java/com/javaboard/service/common/RecentCache.java)의 조회와 저장 사이에서 데이터를 생성한다. 여러 요청이 같은 키를 동시에 조회하면 각각 생성할 수 있다. 주석의 단일 조회 보장은 코드만으로 확인되지 않는다.

같은 키와 서로 다른 키로 동시 요청을 보내 실제 생성 횟수를 세어 달라. 중복 비용이 크면 같은 키에서만 결과를 공유하는 방식을 검토한다. 실패 후 재시도, 대기 중 DB 연결 점유, 무효화 직전 읽은 값의 재저장도 확인한다. 전체 조회를 하나의 잠금으로 직렬화하는 방식은 피한다.

## R04. 투표와 첨부가 없는 글의 조회 비용

[BoardReadController](../../src/main/java/com/javaboard/controller/board/BoardReadController.java#L145-L166)에서 일반 글에도 투표와 첨부 조회가 각각 한 번씩 실행됐다. 나눔의 `mayHave`처럼 생략할 근거가 있는지 검토한다. 기능을 끈 게시판에 과거 자료가 남을 수 있다. 안전하게 구분할 수 없거나 확인 쿼리가 더 들면 현행을 유지한다. 새 컬럼 추가는 전제하지 않는다.

## R05. 비회원 글 읽기에서 큰 본문을 다시 읽는 비용

반복 조회 4건은 게시판, 글, 투표, 첨부였다. [ArticleReading.open](../../src/main/java/com/javaboard/service/board/ArticleReading.java)이 글을 연 다음 [ArticleViewQuery](../../src/main/java/com/javaboard/service/board/ArticleViewQuery.java)가 캐시를 확인한다. 긴 글에서 본문 전송량과 렌더링 비용을 따로 측정해 달라. 요약 정보로 먼저 판단하는 경우에도 읽기 권한, 비밀글, 삭제·이동, 열람 이벤트와 조회수 처리가 유지돼야 한다.

## R06. Tailwind와 테마는 유지 권고

기준 커밋의 파일을 `gzip -c`로 압축하면 코어 site.css 12,281바이트, 사이트 custom.css 5,733바이트다. 편집기 번들은 128,739바이트이며 [글쓰기 화면](../../src/main/resources/templates/board/write.html#L7-L8)에서 조건부로 불러온다. 지금은 테마 수를 줄일 근거가 부족하다. 스킨 정리 후 CSS 크기와 실제 첫 화면 요청을 다시 비교해 달라.

## R07. 공통 스크립트를 화면별로 나눌 실익

[공통 머리말](../../src/main/resources/templates/fragments/head.html)은 광고·글자 수·작성 복구 스크립트를 여러 화면에 싣는다. 광고와 글자 수 기능이 없는 화면에서 요청을 생략할 실익을 검토한다. 압축한 slots.js와 char-count.js는 각각 557바이트와 792바이트다. 작성 복구는 다른 화면에서도 이어쓰기 안내에 쓰이므로 유지한다. 조건 분기의 복잡도가 더 크면 보류한다.

## R08. 작은 화면에서 숨긴 배너와 노출 집계

[2cpu 머리글](https://github.com/2cpukr/2cpu-custom/blob/a582dc9/custom/templates/fragments/header.html#L12-L13)은 화면 폭에 따라 배너를 숨긴다. [SiteBanners.show](../../src/main/java/com/javaboard/service/banner/SiteBanners.java#L53-L69)는 기기와 기간을 확인한 뒤 서버에서 노출을 센다. 같은 기기에서 폭만 바꿔 표시 여부, 이미지 요청, 노출 집계를 대조해 달라. 이미지 지연 로딩도 적용돼 있다. 실제 과다 집계나 다운로드는 아직 확인하지 않았다. 노출의 의미를 먼저 합의하고 추가 추적은 전제하지 않는다.

## R09. 비회원 HTML ETag의 효과를 측정한다

[VisitorPageEtags](../../src/main/java/com/javaboard/config/VisitorPageEtags.java)는 화면을 만든 뒤 응답을 버퍼에 담아 비교한다. 304로 전송량을 줄여도 DB 조회와 화면 생성은 거친다. 동일 화면 재방문 시 304 비율, 압축 후 절약한 바이트, CPU와 메모리 비용을 비교해 유지 여부를 판단한다. 지금은 제거를 권하지 않는다.

## 교차 검토와 최종 결정

Claude Code는 스킨 정리 후 R01~R09별로 동의 여부, 코드 근거와 반례, 발생 가능성과 영향, 개선 비용과 부작용, 담당 저장소, 지금 할 일과 보류할 일을 PR 댓글에 남겨 달라. 새로 발견한 문제와 합의가 필요한 사항도 구분한다.

Claude Code 교차 검토(PR #205 댓글, 2026-12-19): R01·R02 동의, R03 사실 확인(주석 정정, 동시 요청 묶기는 R01·R02 뒤 측정), R04·R06·R07·R09 현행 유지, R05 보류, R08 동의. 새로 찾은 것은 B1(댓글 작성·삭제가 홈 캐시를 비움), B2(캐시가 찬 홈에서도 매번 `boards.findAllById` 1회), B3(권한 묶음마다 따로 만드는 최근 글, R02로 해결), B4(`slots.js`가 숨은 AdSense 칸도 채움). Codex 재검토(C1~C5)와 Claude 2차 검토로 정렬·권한 보존(C2), 스킨 확장 시그니처 유지(C3), 홈 PR과 광고 PR 분리(C5)에 합의했다. C1에서 갤러리 위젯은 이미 댓글 수를 보인다는 점을 바로잡았다.

**최종 결정** (메인테이너, 2026-12-19)

| 항목 | 결정 | 근거 |
|---|---|---|
| R01 | 채택. 배치(`home.left`·`home.right`)에 적은 위젯만 준비하고, `recent`가 없으면 최근 글을 읽지 않는다. **배치에 적은 게시판은 메뉴 앞 12개 제한을 푼다**(기본 배치는 앞 12개 유지). | 메뉴 순서와 첫 화면 배치를 떼어 관리자가 덜 헷갈림. 부하는 적은 위젯 수만큼이라 늘지 않음 |
| R02·B2·B3 | 채택. 게시판별 후보 캐시(`createdAt`·`id` 보존, `max(10, posts)`개), 글이 바뀌면 그 게시판만 다시 읽음. `LatestSkin.widgetExtras` 시그니처는 유지하고, 지키지 못하면 B2만 보류. | 변경 뒤 재조회가 게시판 수만큼에서 1회로 줄어듦 |
| B1·댓글 수 | 채택. **첫 화면 최근 글과 위젯에 댓글 수를 보인다**(시안 승인 뒤). 댓글 작성·삭제 때 홈 캐시를 비우지 않고, 댓글 수는 기존 설정 `home.cache_minutes`(기본 10분)만큼 늦을 수 있다. 글 변경·게시판 설정 무효화와 세대 번호는 유지. | 댓글 수는 글 행의 칸이라 조회가 늘지 않음. 새 설정 없음 |
| R08·B4 | 채택. **304 응답도 노출로 센다. 화면 폭 때문에 CSS로 숨긴 배너는 노출로 세지 않는다**("안 보이는 배너를 세는 것은 사기"). 숨은 AdSense 칸은 채우지 않는다. 집계 방법(보일 때만 세기와 숨은 것 빼기 중 무엇으로 할지, "보임"의 뜻)은 추가 결정 대기. | 광고 통계의 정직성 |
| R03 | `VisitorCache` 주석만 바로잡고, 동시 요청 묶기는 R01·R02 뒤 측정해 결정 | 개선 뒤에는 중복 비용이 작음 |
| R04·R06·R07·R09 | 현행 유지 | 이득이 작거나 이미 캐시됨 |
| R05 | 보류 | 스킨 확장 시그니처(`postExtras`)를 바꿔야 함 |

작업은 홈 PR(R01·R02·B1·B2·B3·댓글 수·R03 주석)과 광고 PR(R08·B4, 2cpu-custom MANUAL 한 줄)로 나눈다.

**구현과 검증 결과** [검토 작업 기록](../prompts/2026-12-20-home-board-performance.txt). 채택 후 개선 PR과 검증 결과를 여기에 연결한다.
