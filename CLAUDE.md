# Working notes for this repo

## Before any UI change: read `design.md`

`design.md` is the design system **and** the rulebook for this app. It is not
reference-only — §0 is a checklist that must be walked every time UI is added
or changed, and §7 documents the UI traps that have already caused repeated
re-work. Traps about editing/deploying the code itself live below in
"코드베이스 함정".

At minimum, before touching UI:

1. Walk **§0 UI 작업 체크리스트**.
2. Take values (color, font size, radius, spacing) from §1–§4 rather than
   inventing new ones.
3. Reuse the patterns in §5–§6 (collapse/expand specs, component recipes)
   instead of styling from scratch.
4. Run the §0 "마무리" steps — `node --check` on **all three** `<script>` tags,
   plus a Playwright render check with zero page errors.

When a UI change establishes a new rule or fixes a new class of bug, **update
`design.md` in the same change** so the next round doesn't repeat it.

## Standing rules

- **New icons**: when adding a new icon, search Google Material assets
  (fonts.google.com/icons — Material Symbols, Outlined/Filled) for the
  actual icon rather than hand-drawing one. Pull the real SVG path data
  (e.g. via the `@material-symbols/svg-400` npm package) and convert its
  `0 -960 960 960` coordinate space into this app's shared `0 0 24 24`
  icon grid before adding it to the icon map. (Details: `design.md` §9)
- **UI work**: always double-check alignment by default (spacing,
  vertical centering, wrapped/multi-line layout) — don't leave it to a
  follow-up round unless asked to skip it. Verify alignment fixes by
  measuring `getBoundingClientRect()`, not by eyeballing a screenshot.
  (Details: `design.md` §0, §7-1)
- **Icons are the user's own choices** — don't "consolidate" or redraw
  existing icons during consistency passes unless explicitly asked.

---

## 코드베이스 함정 (실제로 터졌던 것들)

UI가 아니라 **이 코드베이스를 편집·배포할 때** 터졌던 것들입니다. 화면 규칙(정렬·간격·
컴포넌트)은 `design.md` §7에 따로 있습니다.

### 함정 1. `<script>` 태그가 3개다

| # | 내용 |
|---|---|
| 0 | 헤드 스크립트 (~2.4KB) |
| 1 | React 번들 (~420KB) |
| 2 | PWA/서비스워커 등록 + 업데이트 배너/토스트 + **집 와이파이 맥 동기화**(2026-10-04, ~6KB) |

**셋 다** `node --check` 해야 합니다. 실제로 런타임 버그 2건이 스크립트 **2번**에서 났고,
1번만 검사하던 동안에는 전혀 보이지 않았습니다.

```bash
python3 - <<'EOF'
import re, subprocess
data = open('index.html', encoding='utf-8').read()
for i, s in enumerate(re.findall(r'<script[^>]*>(.*?)</script>', data, re.S)):
    open(f'/tmp/s{i}.js','w',encoding='utf-8').write(s)
    r = subprocess.run(['node','--check',f'/tmp/s{i}.js'], capture_output=True, text=True)
    print(i, 'OK' if r.returncode==0 else 'FAIL', r.stderr[:400])
EOF
```

### 함정 2. ⭐ minify된 블록을 통째로 교체할 땐 괄호 수지를 맞출 것

큰 UI 블록을 새로 써서 갈아끼울 때, 잘라낸 원본이 **자기 바깥의 괄호까지 물고 있는 경우**가
있습니다. 예를 들어 원본이 `...,"추가")))` 로 끝나면 그 중 하나는 원본 요소의 것이 아니라
**바깥 구조를 닫는 괄호**입니다. 문법적으로 완결된 새 블록으로 바꾸면 그 하나가 사라져
파일 전체가 깨집니다.

실제로 이번에 그랬고, 파서는 **한참 뒤(다음 `}function ...`)** 를 가리켜서 원인 위치를
바로 알 수 없었습니다.

교체 전후로 **순증감(net)** 을 비교하세요. 문자열 안쪽은 세지 말 것.

```python
def net(s):  # 문자열 리터럴 무시하고 괄호만 계수
    ...
# OLD  ( 48  ) 49  net -1   <- 바깥 괄호 1개를 물고 있었음
# NEW  ( 124 ) 124 net +0   <- 그대로 넣으면 깨짐. ) 하나를 더해야 함
```

증상이 나오면 `node --check` 대신 **acorn으로 정확한 오프셋**을 찍고
(`npm install acorn --no-save`), 그 지점부터 역으로 블록 경계를 확인하세요.

> 같은 이유로, 새 블록에 넣는 문자열 안의 줄바꿈은 반드시 `\\n` 이스케이프로 쓸 것.
> 파이썬에서 만든 실제 개행 문자가 JS 문자열 리터럴 안에 들어가면
> `Invalid or unexpected token`이 납니다. 이것도 이번에 같이 터졌습니다.

### 함정 3. ⭐ 전역 토큰에 짧은 이름을 쓰면 minify된 지역변수에 가려진다

`var K={...}` 처럼 **한 글자 이름으로 전역 토큰을 만들면 안 됩니다.** 번들이 이미
minify돼 있어서 `K`, `T`, `z`, `b` 같은 이름이 지역변수로 수십 곳에서 쓰이고 있고,
그 안에서는 내 전역이 **조용히 가려집니다**.

증상이 특히 고약합니다 — 에러가 안 납니다.

```js
border:`1px solid ${K.line}`   // 지역 K에 가려짐 → "1px solid undefined"
                               // → React가 무효 속성을 그냥 버림
                               // → 보더가 아예 사라지고 UA 기본(2px inset #767676)이 나옴
```

콘솔은 깨끗한데 화면만 이상해서 원인을 찾기 어렵습니다. **`getComputedStyle`로
실제 값을 찍어보면** UA 기본값이 나오는 걸로 바로 판별됩니다.

새 전역은 `TK0`, `SB0`처럼 **숫자를 붙인 3글자 이상**으로 짓고, 넣기 전에
`grep`으로 충돌을 확인하세요.

### 함정 4. 문자열 인코딩이 파일 안에서 섞여 있다

같은 한글이라도 어떤 곳은 리터럴 UTF-8(`"필요시"`), 어떤 곳은 JS 유니코드 이스케이프
(`"\uD544\uC694\uC2DC"` — 백슬래시가 파일에 그대로 들어 있음)로 저장돼 있습니다. 그래서:

- 치환 전에 **반드시 `data.count(old)`로 정확히 1인지 확인**하고 진행할 것.
- 에디터의 퍼지 매칭에 의존하지 말고 Python으로 읽기→치환→쓰기.
- 작은따옴표 문자열 안의 폰트명은 `\"`로 이스케이프 (§2).

### 함정 5. 배포가 안 된 것처럼 보일 때

- GitHub Pages의 source 설정이 조용히 풀려서 머지해도 재빌드가 안 된 적이 있습니다.
- 서비스워커가 이전 버전을 캐시해 사용자에게 옛 화면이 보일 수 있습니다
  (`sw.js`가 `UPDATE_AVAILABLE`을 보내면 배너가 뜹니다).
- 즉 "고쳤는데 반영이 안 됐다"는 보고를 받으면, 코드를 의심하기 전에
  `git show origin/main:index.html`로 **배포 브랜치에 실제로 들어갔는지부터** 확인하세요.

### 함정 6. ⭐ GitHub Pages의 ETag는 "내용이 바뀌었다"는 뜻이 아니다

`sw.js`가 업데이트 감지에 ETag를 쓰는데, **ETag가 다르다고 해서 파일이 바뀐 건
아닙니다.** GitHub Pages는 ETag를 `"<mtime 16진수>-<크기 16진수>"`로 만들고, 사이트를
푸는 시각이 복제 서버마다 1~2초씩 어긋납니다. 그래서 **바이트가 완전히 같은 파일**이
어떤 노드에서는 `"6a7c5a15-6f684"`, 다른 노드에서는 `"6a7c5a16-6f684"`로 돌아옵니다
(2026-09-07 실측 — 두 값 모두 크기 `6f684` = 456,324바이트로 동일, 본문 `cmp` 일치).

폰이 이동하면서 다른 엣지 노드에 붙을 때마다 ETag가 갈리기 때문에, ETag 차이만 보고
`UPDATE_AVAILABLE`을 보내면 **앱을 열 때마다 "새 버전이 나왔어요" 배너가 뜹니다.**
새로고침해도 다음 번에 반대쪽 노드에 붙으면 다시 뜨므로 영원히 반복됩니다.

- ETag는 **"확실히 안 바뀌었다"는 빠른 신호로만** 쓸 것 — `If-None-Match`가 맞으면
  304로 끝나니 다운로드가 없습니다.
- ETag가 **다를 때는 반드시 본문을 비교**하고 나서 알릴 것. ETag가 어긋난 시점엔 이미
  200으로 본문을 받아온 뒤라 **추가 비용이 0입니다.**
- 캐시가 비어 있을 때(`!cached`)는 조용히 채우기만 할 것. 페이지는 이미 그 사본으로
  돌고 있으므로 알릴 "업데이트"가 없습니다.
- 검증법: 같은 바이트를 ETag만 번갈아 주는 로컬 서버를 띄우고 앱을 5번 열어
  배너가 한 번도 안 뜨는지 + 본문을 실제로 바꿨을 땐 뜨는지 **둘 다** 확인할 것.

### 함정 7. ⭐ `String.fromCharCode.apply(null, 큰배열)`은 RangeError로 죽는다

백업 암호화가 `"암호화에 실패했어요"`로 실패한 원인입니다. 바이트 배열을 base64로
바꿀 때 `btoa(String.fromCharCode.apply(null, new Uint8Array(b)))`를 쓰면 배열 길이가
**그대로 함수 인자 개수**가 되어 스택을 넘깁니다. 실측 한계(2026-09-07):

| 엔진 | 통과 | 실패 |
|---|---|---|
| Chromium | ~100KB | 128KB 이상 `RangeError: Maximum call stack size exceeded` |
| WebKit(데스크톱) | ~512KB | 1MB 이상 |

iOS의 JSC는 데스크톱보다 스택이 작아 한계가 더 낮습니다. **기록이 쌓여 백업이 이
크기를 넘어가는 순간부터 갑자기 실패**하기 때문에 "어제까진 됐는데"로 보고됩니다.

- 32KB(`0x8000`) 조각으로 잘라서 이어 붙일 것. 작은 입력에서 결과가 기존과 **바이트
  단위로 동일**함을 확인했습니다.
- 복원 쪽 `Uint8Array.from(atob(s), c => c.charCodeAt(0))`는 인자 전개가 없어 안전합니다
  — 같은 패턴을 새로 쓸 땐 이쪽을 따를 것.
- **`catch`에서 에러를 삼키지 말 것.** 원래 `alert("암호화에 실패했어요")`만 띄워서
  진짜 원인(RangeError)이 보이지 않았습니다. 지금은 메시지를 함께 표시합니다.

### 함정 8. ⭐ `localStorage.setItem` 을 가로채서 "저장됨"을 감지하지 말 것

스크립트 0(헤드)이 이미 `localStorage.setItem = function…` 으로 IndexedDB 미러를 걸어 두었습니다.
여기에 `Storage.prototype.setItem` 을 또 감싸면 **엔진마다 어느 쪽이 불리는지가 다릅니다** —
Chromium 은 인스턴스 대입을 저장소 키(`"setItem"`)로 넣어 버리고 프로토타입 쪽을 부르며, 그 상태에서
변경 감지가 조용히 안 됐습니다(2026-10-04, 에러 없음). 집 동기화는 그래서 **네 키의 내용 지문을
3초마다 비교**합니다(스크립트 2의 `sig()`/`watch()`). 새로 "데이터가 바뀌면 뭔가 한다"가 필요하면 같은
방식을 쓰세요.

### 집 와이파이 맥 동기화 (스크립트 2 뒤쪽 IIFE)

- 기록이 바뀌면 전체 상태를 집의 맥(`health/local_sync/sync_server.py`, https + 토큰)으로 보냅니다.
  집 밖·맥 꺼짐이면 조용히 실패하고 다음에 다시 시도합니다. 아이클라우드 백업 버튼은 그대로 예비 경로.
- **주소·토큰은 코드에 넣지 않습니다(공개 저장소).** 설정 문자열 `gh-sync:<base64 {url,token}>` 을 앱의
  아무 입력칸에 붙여 넣으면 `localStorage.ml_sync_cfg` 에만 저장됩니다. `gh-sync:off` 는 해제.
- 맥 → 앱 방향은 `GET /pending` 으로 받습니다: `meds` 는 통째 교체, `injM_add` 는 없는 날짜만 추가,
  **`logs` 는 통째로 받지 않습니다**(폰이 정본). 대신 `logs_patch`(v2, 2026-10-05)로 **날짜별 덧붙이기**만 받습니다 —
  증상·복약 체크는 없는 것만 추가, 강도는 비어 있을 때만, 메모는 뒤에 붙임. 기존 값은 덮어쓰지 않음.
  **v3(2026-10-12)**: `sleep`(수면 시간 구간)·`bedtime`(잠든 시각)도 받습니다 — 그 날짜 값이 비어 있을 때만.
  앱은 `/pending?v=3` 로 자기 버전을 알리고, 서버는 pending 의 `requires` 보다 낮은 앱에는 주지 않습니다.
  **v4(2026-11-09, 본인 지시)**: 본인이 맥(Claude)에게 대화로 말한 값은 **덮어씁니다** — `set`(sleep·sleepQuality·nap·energy·appetite·bedtime·neckPain만)과
  `symptoms_remove`(증상 체크 해제). 맥 쪽은 `health/app_queue.py --set 항목=값 --unset 증상`. 앱은 `/pending?v=4`.
- 검증: Chromium 은 `--disable-features=LocalNetworkAccessChecks` 가 있어야 사설망 요청이 나갑니다.
  WebKit(Playwright)은 미신뢰 인증서로 POST 가 멈추므로 서버의 테스트 모드
  (`GH_SYNC_TEST_ORIGIN=http://app.test`, 127.0.0.1:8897 평문)로 요청 로직만 따로 확인합니다.

### 정기 주사일 변경과 주 길이 (2026-10-12)

- 주간 목록 `c1` 은 마지막 고정 항목(금요일)에서 `days` 간격으로 이어 붙입니다. **정기 요일이 바뀌면 `RA0()` 의
  재기준일 배열에 새 첫 주사일을 추가**합니다(지금 `"261004"` — 금요일 → 일요일). 그 날짜 직전 후보가 재기준일로
  당겨지고 이후는 거기서부터 이어집니다.
- 한 주에 속한 날짜는 `Array.from({length:7}…)` 가 아니라 **`WK0(key)`** 로 구합니다 — 다음 주 시작까지 8~13일이면
  그만큼 늘어납니다(전환 주 9/25~10/3 은 9칸). 새로 "이 주의 날짜들"이 필요하면 `WK0` 을 쓸 것. 날짜 칩은 8칸
  이상일 때 `minWidth:0` 으로 줄여 390px 폭에 들어가게 했습니다.
- 동적 주의 정기 투약은 `ml_confirmed[주 key]` 로 셉니다. 재기준으로 새로 주 key 가 된 날에 `customInj` 가 켜져
  있으면 시작할 때 `ml_confirmed` 로 옮겨 적습니다(안 그러면 그 주사가 펜·회차 계산에서 빠집니다).
- "어제 기록 불러오기"는 **증상·컨디션(에너지·목 통증)·생리·식욕·복약만** 가져옵니다.
  수면(시간·질·잠든 시각)·낮잠·메모·투약(`customInj`)·배변·특이사항은 복사하지 않습니다(본인 지시 2026-10-12).
  수면은 캡처 자동 등록(sync v3)이 빈 칸에만 들어가므로, 어제 값이 미리 채워지면 안 됩니다.

### 기록 초기화·날짜 옮기기 (2026-10-16)

- 기록 편집 화면의 "어제 기록 불러오기" 아래 두 버튼. 부모(주간기록)의 `RZ0`(초기화)·`MV0(키)`(옮기기)를 `X3` 에 `onReset`/`onMove` 로 넘긴다. 날짜 표기는 전역 `DM0(키)` → "10월 16일".
- **초기화**: 저장된 기록이 있으면 확인 후 `logs` 에서 그 날짜 키를 **삭제**(빈 기록으로 덮지 않음). 없으면 폼만 비운다.
- **옮기기**: 버튼 위에 투명한 `<input type=date>` 를 덮어 폰 기본 날짜 선택기를 연다. **편집 중인 폼 내용(저장 전 포함)**을 대상 날짜로 옮기고 원래 날짜는 삭제. 대상 날짜에 기록이 있으면 **서로 맞바꾼다**(어느 쪽도 잃지 않음). 옮긴 뒤 그 날짜의 주로 이동. 취소하면 날짜 입력값을 원래대로 되돌린다.
- 일일 기록(`ml_logs`)만 다룬다 — 체중 등 신체 측정(`ml_injm`)·투약 확정(`ml_confirmed`)은 옮기지 않는다.

### 함정 9. ⭐ iOS 26+ 홈 화면 앱 상단 흐림 — status-bar meta를 다시 넣지 말 것 (2026-12-17)

`black-translucent`를 넣으면 iOS 26부터 상태바 아래 약 105pt까지 Liquid Glass 흐림이 덮이고, 페이지 쪽에선 끌 수 없다. meta는 지웠고 헤더(sticky·불투명·전체 폭)가 상태바 색을 정한다. 헤더 배경을 반투명·`backdrop-filter`로 바꾸면 흐림이 돌아온다. 자세한 건 design.md §7-11.
