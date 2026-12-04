# 블로그 그림 키트 (그래프·표 다양화)

12/1~12/3 글 6건의 첨부 그림은 모두 **"엑셀 캡처풍 계산표 1장 + 세로 막대그래프 1장"** 조합이었습니다. 글마다 같은 모양이 반복되면 사람이 공들여 만든 글처럼 보이지 않습니다. 이 폴더는 그 반복을 끊기 위한 도구와 규칙입니다.

- `kit.html`: 그림 9종을 그리는 단일 HTML 파일(외부 라이브러리·인터넷 연결 불필요)
- `examples/`: 이미 발행한 글의 **검증된 숫자**로 그린 견본 9장과 그 설정(JSON)
- `LOG.md`: 글마다 어떤 그림 유형을 썼는지 기록(반복 방지용)

## 1. 그림 9종과 언제 쓰는지

| 유형(type) | 이럴 때 | 견본 |
|---|---|---|
| `waterfall` 폭포 | 시작 금액에서 공제·세금·이자를 더하고 빼서 최종 금액이 나오는 과정 (실수령액, 실제 부담) | waterfall-rent-burden |
| `step` 계단선 | 날짜에 따라 기준이 바뀌는 값 (금리·요율·최저임금 인상) + 처음↔마지막 차이 치수선 | step-rent-cap |
| `hbar` 가로 막대 | 2~6개 항목 비교, 이름이 긴 항목, 핵심 1개만 색칠 + 차이 표시 | hbar-savings-gap |
| `stairArea` 누적 계단 | 매달 쌓이는 금액과 평균선 (적금 잔액, 누적 납입) | stair-savings-balance |
| `donut` 도넛 | 한 금액이 어디로 나뉘는지 (세금 구성, 4대보험 구성) | donut-interest-tax |
| `slope` 기울기 | 같은 항목의 전·후 비교 (작년 vs 올해, 개정 전 vs 후) | slope-rent-cap |
| `table` 주석 비교표 | 여러 조건을 나란히 놓고 핵심 줄 형광펜·핵심 숫자 동그라미·메모지 | table-savings-annotated |
| `calc` 계산 메모 | 손으로 푼 것 같은 단계별 계산 (①②③, 왜 그런지 한 줄) | calc-savings-reverse |
| `timeline` 타임라인 | 신청·마감·시행 일정, 제도 변경 순서 | timeline-base-rate |

테마(`theme`): 기본(흰 바탕) · `notebook`(줄노트 바탕, 표·계산 메모에 어울림) · `dark`(어두운 바탕).

## 2. 반복 방지 규칙 (발행 전 반드시 확인)

1. **한 글의 그림 2장은 서로 다른 유형**으로 한다. "계산표 + 막대" 조합은 연속 2개 글까지만.
2. **직전 3개 글에서 쓴 유형 조합을 그대로 반복하지 않는다.** `LOG.md`를 먼저 확인한다.
3. **세로 막대(기존 방식)는 주 1회 이하.** 대신 가로 막대·계단선·기울기를 쓴다.
4. 그림마다 **주석 1개 이상**: 핵심 숫자 강조색, 동그라미, 차이 표시, 메모지 중 하나. 모든 막대를 같은 색으로 칠하지 않는다.
5. 제목은 **결론 문장형**으로 쓴다. (나쁜 예: "적금 이자 비교" / 좋은 예: "같은 1,200만 원, 같은 연 4%인데 세후 이자는 이만큼 다릅니다")
6. 출처 줄에는 **법령·고시 이름이나 계산식**을 적는다. "전문가에 따르면" 같은 표현은 쓰지 않는다.
7. 테마는 글 성격에 맞춰 섞는다. 계산 과정 → `notebook`, 뉴스 해설 → 기본, 구성 비율 → `dark`도 가능.
8. 그림의 모든 숫자는 원고·`VERIFY.md` 숫자와 같아야 한다. 그림에만 있는 숫자를 만들지 않는다.

## 3. 그리는 방법

1. `examples/`에서 가장 가까운 JSON을 복사해 숫자와 문구만 바꾼다.
2. 브라우저로 `kit.html`을 연다.
3. 개발자 도구 콘솔(또는 브라우저 자동화)에서 `renderSpec({...설정...})`을 실행한다.
   - 또는 주소 뒤에 `#` + `encodeURIComponent(JSON 문자열)`을 붙여 열어도 된다.
4. `#stage` 요소만 PNG로 캡처한다(가로 1080px 기준, 선명하게 하려면 2배율).
5. 파일 이름은 `<유형>_<주제>.png`(예: `waterfall_rent_burden.png`)로 저장하고 원고의 `[이미지: …]` 자리에 맞춘다.
6. `LOG.md`에 날짜·글·사용 유형을 한 줄 추가한다.

### 설정 공통 항목
| 항목 | 뜻 |
|---|---|
| `type` | 위 9종 중 하나 |
| `title` / `subtitle` | 결론 문장형 제목 / 계산 조건 |
| `source` | 근거(법령·계산식). HTML 굵게(`<b>`) 사용 가능 |
| `unit` | `원`, `%` 등. `decimals`로 소수 자리 |
| `theme` | 없음 / `notebook` / `dark` |
| `width` | 기본 1080 |

유형별 항목은 `examples/*.json`을 보면 바로 알 수 있다.
- `waterfall.steps`: `{type:"start", label, value}` → `{label, value(+/−)}` … → `{type:"total", label}`
- `step.points`: `{label, value}` 배열, `note`가 있으면 처음↔마지막 차이 치수선
- `hbar.rows`: `{label, value, highlight}`, `gap.between: [i, j]`와 `gap.label`
- `stairArea.values`·`labels`·`average`·`averageLabel`
- `donut.parts`: `{label, value, note}`, `centerTop`·`centerValue`
- `slope.lines`: `{label, from, to, highlight}`, `fromLabel`·`toLabel`
- `table.columns`·`rows[{cells, highlight, total}]`(셀은 문자열 또는 `{v, circle, dim, sub}`), `notes`(메모지)
- `calc.lines`: `{k, expr, result, why}` 또는 구분선 `"---"`
- `timeline.items`: `{date, text, highlight}`

## 4. 발행 전 그림 점검 (TASK.md에 붙여 쓰기)

- [ ] 그림 2장의 유형이 서로 다름
- [ ] `LOG.md` 기준 직전 3개 글과 조합이 다름
- [ ] 그림마다 강조·동그라미·차이 표시·메모 중 1개 이상
- [ ] 제목이 결론 문장형
- [ ] 출처 줄에 법령·고시 이름 또는 계산식
- [ ] 그림 숫자 = 원고 숫자 = VERIFY.md 숫자
- [ ] 모바일에서 글자 크기 확인(가로 1080px 이미지가 폰 화면 폭으로 줄어도 본문 숫자가 읽힘)
