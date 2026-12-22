# 3d-mql-graph · 3d-mql-console 품질 개선 및 기능 추가 요약

## 1. 공통 신뢰성 · 품질 개선

- **한글 인코딩(`UTF-8` / `CP949`) 파이프 격리 및 오판 방지** (`3d-mql-graph/src/mqlEncoding.ts`, `3d-mql-console/src/mqlEncoding.ts`)
  - `stdout`과 `stderr` 디코더 상태를 분리해 Windows `stderr`의 CP949 메시지가 이후 `stdout`의 UTF-8 한글 결과를 깨뜨리던 문제를 해결했습니다.
  - `cp949` 입력 모드에서 2바이트 한글이 UTF-8 라틴 확장 문자로 오인되던 우선순위 문제를 수정했습니다.
- **32자리 `physicalid` 및 MQL 구문 정합성 강화**
  - 기존 `d.d.d.d` 형식 외에 32자리 16진수 `physicalid`를 객체·연결 ID 링크, 자동완성, 포매터, 메타 쿼리 허용 패턴 전반에서 지원합니다.
  - 따옴표 밖 인라인 `#` 주석 마스킹을 적용해 주석이 포함된 배치/단일 문장의 실행 확인 우회 및 트랜잭션 상태 오판 문제를 해결했습니다.
  - ENOVIA UI 매크로(`$<name>`, `$<type>` 등)를 미입력 템플릿 홀(`<...>`)로 오인해 실행을 막던 문제를 수정했습니다.
  - `set cont*` 축약어, `person` 컨텍스트 표기, `allstate` 트리거 파싱, 소유자 수식 속성(`Owner.Attr`) 조회·구분, `Relationship`의 `preventduplicates` 플래그 및 `all` ↔ 개별 타입 전환 순서(`remove type all` 선행)를 바로잡았습니다.
- **대화형 결과 표(Grid) 고도화** (`3d-mql-graph/webview/src/console/mqlResult.js`, `ConsoleEntry.vue`, `TypeAttributesDialog.vue`, `3d-mql-console/media/view.js`, `view.css`)
  - `expand bus`의 6열 기본 헤더(`level`~`revision`)와 다중 `select bus` / `select rel`(`rel.*`) 헤더를 정확히 분리해 파싱합니다.
  - 결과 표 및 타입 속성 표에 **머리글 클릭 정렬(`▲`/`▼`, 숫자·자연 정렬 지원)** 과 **실시간 행 필터**를 추가하고, TSV 복사·편집기 열기 시 현재 필터·정렬 상태가 그대로 반영되도록 개선했습니다.
- **한글 IME 조합 보호 및 부분 선택 포매팅 개선**
  - 콘솔 입력창·검색창·콤보박스·피커 전반에 `isComposing` 가드를 보강해 한글 조합 중 `Enter`/단축키 오동작을 방지했습니다.
  - 일부 영역만 선택해 포매팅(`Ctrl+Shift+F`)할 때 문장 중간에 불필요한 `;`가 삽입되지 않도록 개선했습니다.

## 2. `3d-mql-graph` 전용 개선 및 신규 기능

- **다단계 필터링 `expand` 토폴로지 왜곡 수정** (`src/mqlCommands.ts`)
  - `busWhere` / `relWhere`로 중간 레벨 노드가 걸러진 다단계 전개 시 `from.id` / `to.id` 실제 끝점을 검증해 사촌 노드에 잘못 연결되지 않고 가상(`filtered:...`) 엣지로 안전하게 표현되도록 수정했습니다.
- **리비전 체인(`Revisions`) 탭 신설** (`webview/src/components/DetailRevisions.vue`, `DetailPanel.vue`, `src/graphPanel.ts`)
  - 선택 객체의 전체 리비전 목록(상태·소유자·수정일·현재 리비전 배지)을 조회하고, 다른 리비전을 그래프에 바로 추가·전환하거나 비교할 수 있습니다.
- **관심 속성 상단 고정(Pin)** (`webview/src/components/DetailPanel.vue`)
  - 자주 확인하는 속성을 핀(`★`)으로 고정해 로컬 상태에 유지하고 상세 패널 상단에 우선 배치합니다.
- **그래프 내보내기 메뉴 추가** (`webview/src/components/GraphViewControls.vue`, `useGraphExplorer.js`, `App.vue`)
  - 현재 캔버스를 **PNG 이미지로 저장**하거나 그래프 노드·연결 목록을 **TSV로 복사 / 편집기에서 열기**할 수 있습니다.
- **그래프 연동 콘솔 자동완성 및 실행 안정성** (`useConsoleAssist.js`, `useMqlConsole.js`, `useChangeBasket.js`, `useSymbolicMap.js`, `ConsoleSchema.vue`, `src/graphPanel.ts`)
  - 그래프에서 선택·루트로 열린 객체의 ID 및 TNR을 콘솔 자동완성 후보로 즉시 제안합니다.
  - 다중 문장 순차 실행 중 중단(`stopEpoch`) 경쟁 조건, 바구니 미리보기 트랜잭션 중 일반 명령 간섭 차단, 스키마 변경/재연결 시 캐시·심볼릭 맵 동기화를 보강했습니다.
  - 스키마 탭의 `program` 항목에서 워크스페이스 JPO(`*_mxJPO.java`)를 바로 여는 동작과 `$` 포함 메서드명 안전 매칭을 추가했습니다.

## 3. `3d-mql-console` 전용 개선 및 신규 기능

- **객체(`bus`) + 연결(`connection`) 통합 편집 및 리비전 조회** (`media/view.html`, `media/view.js`, `src/extension.ts`)
  - 편집 서랍(`#edit-view`)에 연결(Relationship ID / `physicalid`)을 넣으면 자동으로 `print connection`으로 전환되어 From/To 끝점 확인, 연결 속성 수정(`mod connection`), 삭제·되돌리기(`add connection`), 관계 트리거 조회를 지원합니다.
  - 객체 편집 시 **리비전(`revisions`)** 섹션에서 동일 `(type, name)`의 전체 리비전을 조회하고 즉시 다른 리비전 편집으로 전환하거나 `print` / `3D MQL Graph`로 열 수 있습니다.
- **컨텍스트 메뉴 및 스키마 워크플로 확장** (`media/view.html`, `media/view.js`, `src/extension.ts`)
  - 결과창의 객체 ID 우클릭 메뉴에 **`3D MQL Graph에서 열기`** 를 추가해 `3d-mql-graph.openGraph`와 직접 연동했습니다.
  - `list` 서랍 우클릭 메뉴에서 `type`·`attribute`·`relationship` **서랍에서 바로 수정**, **복사해 새로 만들기**, **`type` 파생 생성**, **`program` JPO 파일 열기**를 바로 실행할 수 있습니다.
- **세션 복구 · 배치 정합성 · 편집기 실행 UX 개선** (`src/extension.ts`, `media/view.js`)
  - 4자리 이상 경고 코드(`#1500012: Warning:` 등)를 에러로 오판하던 정규식을 정교화하고, `Password:` 프롬프트로 세션이 대기 상태에 빠졌을 때 자동 재기동하도록 보강했습니다.
  - 배치 실행 중 확인 취소나 `start transaction;` 가드 실패 시 스키마 서랍에 잘못된 오류 안내가 뜨지 않도록 정리했습니다.
  - 프로그래밍 방식 값 변경 이후에도 입력창의 `Ctrl+Z` / `Ctrl+Shift+Z` / `Ctrl+Y` 실행 취소·다시 실행 이력이 끊기지 않도록 직접 연결했으며, 줄 끝 `#` 주석에 커서를 둔 채 `Ctrl+Enter`를 눌러도 해당 문장이 정상 실행되도록 수정했습니다.
