## Before
<!-- What the user does today and what comes out. One scene with real values, one or two lines. Not the units' BEFORE lines stacked up -->

## After
<!-- The same action once the whole PR is merged, and what comes out. One scene, one or two lines -->

## What
<!-- The sentences under the plan heading: what was changed to get from Before to After, repeating neither. Whole sentences ending in a verb, for a reader who has never seen the plan -->

## Review order
<!-- First a Files list: one line per file, `path:first changed line (+N -M): what the file is`, and under it what this PR did to it. Four or more files of more than one kind are split under `Runs` (what runs in production, outermost layer first), `Checks` (tests, hurl) and `Docs` (specs, docs), each with its counts added up. Then one Shape per data flow, titled `Shape N. <when it runs>: <what it does>`: from the outermost entry to the external command or file at the bottom, one `→ path Function: what it does` per line, indented two spaces for a function the line above calls. Then "Why": only what no Shape shows. A 📄 PR is merged after reading only the code these lines point at, so point exactly -->

## Risks
<!-- What could break -->

## Verified
<!-- Checks run, by name, and their result. Say "not run" for what was not run -->

---

## Before
<!-- 쓰는 사람이 지금 하는 일과 나오는 것. 실제 값으로 장면 하나, 한두 줄. 유닛 BEFORE를 모아 붙이지 않는다 -->

## After
<!-- PR 전체가 합쳐진 뒤 같은 일을 했을 때 나오는 것. 장면 하나, 한두 줄 -->

## What
<!-- 계획 제목 밑 문장: Before에서 After로 가려고 무엇을 바꿨는지. 두 칸을 되풀이하지 않는다. 계획을 본 적 없는 사람에게, 동사로 끝나는 문장으로 -->

## Review order
<!-- 맨 앞에 Files 목록: 파일마다 `경로:처음 바뀐 줄 (+N -M): 그 파일이 무엇인지` 한 줄, 그 밑에 이 PR이 그 파일에 한 일. 종류가 둘 이상인 파일이 넷 이상이면 `Runs`(운영에서 도는 것, 바깥 층부터) · `Checks`(테스트, hurl) · `Docs`(스펙, 문서)로 나누고 묶음마다 줄 수를 더한다. 그다음 데이터 흐름마다 Shape 하나, 제목은 `Shape N. <언제 도는지>: <무엇을 하는지>`: 맨 바깥 입구부터 맨 아래 외부 명령이나 파일까지, 한 줄에 `→ 경로 함수: 하는 일` 하나, 윗줄 함수가 부르는 함수는 두 칸 들여쓴다. 그 밑에 「Why」: 어느 Shape에도 안 보이는 것만. 📄 PR은 여기가 가리키는 코드만 읽고 합치니 정확히 가리킨다 -->

## Risks
<!-- 깨질 수 있는 것 -->

## Verified
<!-- 돌린 검사 이름과 결과. 안 돌린 건 "안 돌림"이라고 -->
