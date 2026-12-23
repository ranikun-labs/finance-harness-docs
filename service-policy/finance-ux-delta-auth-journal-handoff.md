# Finance UX Delta — Auth, Journal Creation and Review Handoff

## 0. Metadata

```text
policy_id: finance-ux-delta-auth-journal-handoff
document_type: product-service-policy
product_policy_status: draft
legal_review_status: required
architecture_status: not_started
implementation_status: not_started
runtime_support: not_supported
release_status: not_released
launch_values_status: not_applicable
owner: Product Owner (prototype stage: Project Owner)
canonical_refs:
  - ./finance-product-policy.md
  - ./finance-onboarding-and-identity-policy.md
  - ../05-product-legal-ops/finance-user-data-policy.md
  - ../05-product-legal-ops/finance-disclaimer-and-copy-guide.md
```

이 문서는 최신 Independent Product UX Review의
`UX_DELTA_APPROVED_FOR_FE_CANONICALIZATION` 결과를 제품·UX 계약으로 고정한다.
이 문서는 FE 구현, Backend/API/Auth protocol, persistence schema, runtime 지원 또는
출시 승인을 의미하지 않는다.

우선순위는 다음과 같다.

```text
Finance Safety / Product Policy
> this UX contract
> FE-local implementation guidance
> historical prototype or review evidence
```

Review transcript와 prototype은 입력 근거이며 canonical source가 아니다. Product
Policy, Identity Policy, Backend Architecture 또는 Safety Contract와 충돌하면 해당
owner가 우선한다.

## 1. Product IA and task

Primary IA는 **검토 / 저널**을 유지한다.

```text
검토
→ 판단 기록 또는 학습 노트
→ 저널 상세
→ 복기
↺ 다음 검토 개선
```

핵심 사용자 task는 다음과 같다.

> 무엇을 판단했고 왜 그렇게 판단했는지 남긴다.

Review 결과는 사용자가 명시적으로 선택하기 전까지 transient/operational result다.
Review 전체를 자동으로 Journal로 저장하지 않는다.

## 2. User-facing naming and discriminator

| Internal discriminator | User-facing name | Meaning                                           |
| ---------------------- | ---------------- | ------------------------------------------------- |
| `investment`           | 판단 기록        | 무엇을 판단했고 왜 그렇게 판단했는지 남기는 기록  |
| `study`                | 학습 노트        | 검토에서 배운 내용과 더 확인할 질문을 남기는 기록 |

`investment | study` discriminator는 기존 내부 계약으로 유지한다. 사용자에게
`투자 기록` 또는 `공부 노트`를 기본 이름으로 노출하지 않는다.

Investment Action과 Emotion taxonomy는 기존 계약을 유지한다.

- Action: 관심 / 관망 / 매수 / 매도
- Emotion: FOMO / 불안 / 확신 / 관망 / 혼란

새 enum을 만들지 않는다. Reasoning 안의 사용자 작성 표현은 taxonomy가 아니다.

## 3. Entry and focused editor

### 3.1 Direct Entry

Direct Entry는 다음 순서다.

```text
저널
→ 새 기록
→ 판단 기록 / 학습 노트 한 번 선택
→ 선택된 Focused Editor
```

Entry Choice는 독립 surface이며 Link 또는 Button으로 제공한다. Editor 안에서
`[판단 기록 | 학습 노트]`를 persistent tab처럼 항상 노출하지 않는다.

필요한 경우 `기록 유형 변경`을 secondary action으로 제공할 수 있다. 사용자가 이미
입력한 dirty state에서는 기존 warning을 유지한다. 이 action은 type 선택의 UX이며
새 route architecture나 transport contract를 만들지 않는다.

### 3.2 Review Entry

Review Result 하단에는 `기록으로 이어가기` surface를 둔다.

- **판단 기록 남기기** — 검토한 내용을 바탕으로 내 판단과 이유를 기록한다.
- **학습 노트로 남기기** — 검토에서 배운 내용과 더 확인할 질문을 정리한다.

각 CTA는 해당 Focused Editor로 직접 이동한다. Guest가 이 CTA를 선택하는 경우 Auth
Entry를 거친 뒤 원래 선택과 intent를 resume할 수 있어야 한다.

판단 기록 CTA에서 허용되는 draft 후보는 명시적으로 확인된 대상, Original Question
context, Decision Context candidate다. Action, Reasoning, Emotion은 user-owned
입력으로 두며 Review 결과가 자동으로 prefill하지 않는다.

## 4. Focused Editor contracts

### 4.1 판단 기록

표시 hierarchy는 다음 순서를 따른다.

1. 대상
2. Action
3. Reasoning
4. Emotion (optional)
5. 기록 시점
6. Review-derived인 경우 Decision Context

Reasoning은 핵심 user-owned body다. Action, Reasoning, Emotion은 Review 결과가
자동으로 결정하거나 prefill하지 않는다.

`occurredAt`은 현재 local date-time을 기본값으로 제공할 수 있지만 Form 상단의
dominant field로 크게 노출하지 않는다. `기록 시점`, `방금 전 · 변경`과 같은
secondary presentation을 사용한다. 내부 `occurredAt` 의미와 기존 RPL-48 mapping은
변경하지 않는다.

### 4.2 학습 노트

Direct Entry의 최소 구조는 다음과 같다.

- 무엇을 배웠나요?
- 핵심 정리
- 더 확인할 것 (optional)
- 기록 시점 (secondary)

Review-derived Learning Note는 빈 Form으로 시작하지 않을 수 있다. 단, 사용자가
Review 화면에서 실제로 본 stable content만 Editable Draft 후보가 될 수 있다.

```text
title        ← Original Question
key content  ← visible Analysis Guidance / learning 핵심
open questions ← Unknown / Verification Targets
```

이 draft는 `Review/AI Result → Editable Draft → User Edit → User-owned Durable Note`
순서다.

- 모든 prefill은 사용자가 수정·삭제할 수 있다.
- 전체 Review 결과를 복제하지 않는다.
- 숨겨진 AI output을 prefill하지 않는다.
- 자동 저장하지 않는다.
- Stable Review Field Contract가 없으면 Backend DTO를 추측하지 않는다.

표현 의미는 다음과 같다.

> 검토 결과에서 가져온 초안입니다. 저장하기 전에 자유롭게 수정하거나 지울 수
> 있습니다.

## 5. Decision Context

Decision Context는 Live Review Link가 아니라 immutable historical snapshot이다.

- Review → 판단 기록 진입에서만 노출한다.
- Direct Journal Entry에서는 숨긴다.
- Review-derived 판단 기록에서는 기본 ON 후보를 사용하되 사용자가 OFF할 수 있다.
- ON의 최소 context는 Original Question, checklist wording/version, confirmation
  state, capturedAt이다.
- 이 네 가지 minimum field는 하나의 historical minimum으로 함께 남기며 개별적으로
  deselect할 수 없다. Optional evidence는 별도 선택 영역이다.
- 당시 상태를 그대로 보여주며 이후 live Review와 동기화하지 않는다.
- AI Review 전체 결과나 전체 session transcript를 저장하지 않는다.

권장 presentation은 다음 의미를 전달한다.

```text
검토 맥락 함께 남기기 [ON]
이 판단을 내릴 때 참고한 검토 맥락도 함께 남깁니다.
질문, 체크리스트 버전, 확인 상태와 기록 시점을 당시 상태 그대로 남깁니다.
AI 검토 결과 전체를 저장하지는 않습니다.
```

Decision Context persistence DTO, schema, API 또는 저장 방식은 이 문서에서
확정하지 않는다.

## 6. Auth Entry and resume UX

Guest Review는 제한적으로 허용한다.

Finance Auth Entry의 Product UX 방향은 **OAuth-first**다. Login과 Signup을 별도의
primary user journey로 나누지 않고 하나의 provider-neutral Auth Entry에서 기존
사용자의 authentication 또는 첫 이용자의 registration 흐름으로 이어지게 한다.
UI는 특정 provider를 전제로 하지 않으며, Kakao/Google/Apple 등 exact provider는
현재 확정하지 않는다.

- Review Start: guest 가능
- Review Result: guest 가능
- Journal List / Detail: Auth required
- Direct Journal Entry: Editor 진입 전 Auth required

Review → Journal handoff에서 Guest가 CTA를 선택하면 다음 semantic flow를 사용한다.

```text
Guest Review
→ Auth Entry
→ Login / Signup through one provider-neutral entry
→ (유효한 Finance 동의가 없을 때만) Finance 동의 — 6.1
→ selected Editor + original intent/context resume
```

Auth Entry의 user-facing concept는 다음과 같다.

> 계속하려면 로그인해 주세요. 처음 이용하는 경우 계정이 함께 만들어집니다.

계정이 만들어지는 것과 Finance 이용을 시작하는 것은 다르다. 계정을 만들 때는 Finance
약관 동의를 받지 않으며, 동의는 6.1에서 받는다.

로그인 취소는 기존 Review Result로 돌아간다. 인증 실패도 Review Result를 파괴하지
않는다. 성공 후 무조건 `/app`으로 보내지 않는다.

Resume candidate는 original intended route, selected record type, review context,
review-derived draft intent, Decision Context choice다. 실제 state storage와 resume
protocol은 Shared Identity와 FE integration contract가 소유한다.

이 문서는 cookie/bearer, issuer, audience, JWKS, OAuth callback, provider, Capacitor
callback 또는 session handoff를 결정하지 않는다.

### 6.1 Finance 최초 이용 동의

이 절은 화면 상태와 사용자 행동을 정한다. 아직 구현되지 않았으며 출시를 뜻하지 않는다.
동의의 판정, 저장, 요청 처리 순서는 `harness-foundation-docs`의 인증 계약
(`platform-v2-auth-contract.md`) 부록 R.5가 정한다. 이 문서와 다르면 부록 R.5가 우선한다.

**Owner 결정(2026-12-23, RPL-559).** Finance를 처음 이용할 때 Finance 전용 약관 동의를
받는다. 유효한 동의가 있으면 다시 묻지 않는다. 동의가 없거나 재동의가 필요하면 Finance
이용만 제한하고, 계정과 다른 제품에는 영향을 주지 않는다. 다른 제품의 동의로 대신하지
않으며, 동의만으로 이용 권한이 생기지 않는다.

아래 화면 규칙은 이 결정에 맞춘 작성 측 제안이다. **로그인 ID와 비밀번호로 로그인할 때만**
적용한다. 다른 로그인 방식은 미정이다(6.1.7).

```text
로그인
├─ 유효한 동의 있음 → 동의 화면 없이 원래 가려던 화면
├─ 동의 필요        → 동의 화면
│                     ├─ 동의       → 원래 가려던 화면
│                     ├─ 약관 바뀜  → 새 약관으로 동의 화면을 다시 표시
│                     └─ 동의 안 함 → Finance 이용만 제한
├─ 로그인 거절      → 이유를 구분하지 않는 기존 로그인 실패 안내
└─ 이용할 수 없음   → 잠시 뒤 다시 시도 안내
```

Finance를 쓰려면 이용 자격이 따로 필요하다. 로그인 화면은 이 안내를 로그인 전부터 모두에게
같은 문구로 보여 준다. 로그인 결과나 계정에 따라 문구를 바꾸지 않는다.

#### 6.1.1 서버 결과와 화면

요청 경로, 필드 이름, 오류 코드 이름은 이 문서가 정하지 않는다. "동의 필요"의 HTTP 상태도
인증 계약에서 정한다.

| 서버 결과 | 화면 |
| --- | --- |
| 로그인 성공 | 동의 화면을 보이지 않는다. 원래 가려던 화면으로 간다. |
| 로그인 결과가 "동의 필요" | 로그인 실패로 표시하지 않는다. 받은 약관 버전으로 동의 화면을 연다. 로그인된 상태로 취급하지 않고 개인 기록을 조회하지 않는다. |
| 동의 요청 성공 | 원래 가려던 화면으로 간다. |
| 동의 요청 결과가 다시 "동의 필요" | 동의한 뒤 약관이 다시 바뀐 경우다. 응답의 새 버전으로 약관을 다시 표시하고 확인란을 모두 해제한다. 앞의 동의는 이미 기록됐을 수 있으므로 저장되지 않았다고 쓰지 않는다. |
| 400 (필수 확인 누락) | 동의 화면에 남아 빠진 항목을 알린다. |
| 401 | 로그인 화면으로 돌아가 기존 로그인 실패 안내를 보인다. 계정, 이용 권한, 동의 가운데 무엇이 원인인지 추측해 알리지 않는다. |
| 409 (약관이 바뀜) | 동의가 저장되지 않았다고 알린다. 현재 버전은 이 응답에서 받아 약관을 다시 표시하고 확인란을 모두 해제한다. 응답에 버전이 없으면 로그인부터 다시 한다. 자동으로 다시 보내지 않는다. |
| 429 | 잠시 뒤 다시 시도하도록 안내한다. 자동으로 반복하지 않는다. |
| 503 | 지금은 Finance를 이용할 수 없다고 알리고 다시 시도하게 한다. 약관 준비 전과 일시 장애를 구분해 단정하지 않는다. 동의한 것으로 처리하지 않는다. |
| 응답을 받지 못함 | 결과를 확인하지 못했다고 알리고 다시 시도하게 한다. 다시 보내도 동의는 한 건으로 남는다(부록 R.5). |

#### 6.1.2 동의 화면

- 제목, 약관 버전, 약관과 고지를 읽는 방법, 필수 확인란, `동의하고 계속`, `동의하지 않고
  나가기`를 둔다.
- 확인란은 처음에 꺼져 있다. 미리 켜 두거나 다른 동의와 묶지 않는다. 광고 수신 동의를
  받지 않는다.
- 화면에 표시한 약관의 버전과 동의 요청에 넣는 버전이 같아야 한다. 해당 버전의 약관을
  표시할 수 없으면 확인란과 동의 버튼을 보이지 않고 이용할 수 없음으로 처리한다.
- 요청 중에는 중복 제출을 막는다.
- 동의를 요청할 때 로그인 정보가 다시 필요하다. 로그인 정보는 진행 중인 화면의 메모리에만
  둘 수 있다.
  - 저장소, URL, 화면 이동 상태, 로그, 오류 수집 도구, 화면 기록 도구에 넣지 않는다.
  - 성공, 401, 나가기, 화면 이탈, 앱이 백그라운드로 갈 때 지운다. 그 밖에도 로그인 결과를
    받은 때부터 최대 10분(작성 측 제안)이 지나면 지운다. 409로 약관을 다시 표시해도 시간을
    늘리지 않는다.
  - 약관은 같은 화면이나 별도 창에서 연다. 이용자가 약관을 열어 화면이 가려진 때는 지우지
    않는다. 최대 시간은 그대로 적용한다.
  - "지운다"는 화면과 코드가 가진 참조를 없앤다는 뜻이다. 메모리에서 즉시 사라지는 것을
    보장하지 않는다.
  - 지워졌으면 로그인부터 다시 한다. 원래 가려던 화면과 Review 선택은 유지한다.
- FE는 동의 여부를 저장하거나 판정하지 않는다. 판정은 서버 결과만 따른다.

#### 6.1.3 동의하지 않을 때

- Finance 이용만 제한한다. 계정을 지우거나 정지한다고 안내하지 않는다.
- Review에서 왔으면 기존 Review Result로, 그 밖에는 Guest가 볼 수 있는 화면으로 돌아간다.
  작성 중이던 Review 결과와 선택을 버리지 않는다.
- Guest가 쓸 수 있는 기능은 그대로다. 동의 전의 상태는 6A의 Guest 규칙을 따른다.
- 다음에 로그인하면 다시 동의할 수 있다.
- 재동의를 거부한 이용자가 기존 기록을 조회·내보내기·삭제하는 방법은 미정이다. 정해지기
  전에는 방법이 있다고 안내하지 않는다.

#### 6.1.4 약관이 바뀐 경우

- 재동의가 필요한 변경이면 다음 로그인 때 "동의 필요"를 받아 같은 동의 화면을 쓴다. 이전에
  동의한 적이 있으면 약관이 바뀌었다고 알릴 수 있으나, 서버가 알려 준 경우에만 그렇게 한다.
- 재동의가 필요 없는 변경이면 묻지 않는다.
- 이용 중인 화면을 약관 변경만으로 바로 닫지 않는다. 확인은 로그인 때 하며, 이미 받은 이용
  상태는 최대 300초 동안 유효하다.

#### 6.1.5 화면 문구 제안

확정 문구가 아니다. ko/en 의미를 같게 유지한다.

| 자리 | ko | en |
| --- | --- | --- |
| 제목 | Finance를 처음 이용합니다 | Before you start using Finance |
| 안내 | Finance를 이용하려면 Finance 약관 동의가 필요합니다. 다른 제품의 동의와는 별개입니다. | Finance has its own terms. Your agreement in other products does not apply here. |
| 재동의 제목 | Finance 약관을 다시 확인해 주세요 | Please review the Finance terms again |
| 동의하지 않을 때 | 동의하지 않으면 Finance만 이용할 수 없습니다. 계정과 다른 제품은 그대로 이용할 수 있습니다. | If you don't agree, only Finance is unavailable. Your account and other products are not affected. |
| 이용 자격 안내(로그인 화면, 모두에게) | Finance를 이용하려면 이용 자격이 필요합니다. 계정이 있어도 자격이 없으면 로그인할 수 없습니다. | You need access to use Finance. Without it, you can't sign in even if you have an account. |
| 동의 뒤 다시 "동의 필요" | 약관이 새로 바뀌었습니다. 새 약관을 확인해 주세요. | The terms have changed again. Please review the new terms. |
| 409 | 약관이 바뀌어 동의가 저장되지 않았습니다. 새 약관을 확인해 주세요. | The terms have changed, so your agreement was not saved. Please review the new terms. |
| 503 | 지금은 Finance를 이용할 수 없습니다. 잠시 뒤 다시 시도해 주세요. | Finance is unavailable right now. Please try again later. |

제목은 처음인지 재동의인지 서버가 구분해 줄 때만 나누어 쓴다. 구분이 없으면 `Finance 약관
동의가 필요합니다` / `Finance terms agreement required`를 쓴다.

온보딩 화면의 `동의하고 시작하기` / `Agree and get started`는 동의를 저장하지 않는다. 동의로
읽히지 않게 `시작하기` / `Get started`로 바꾸는 것을 제안한다. 온보딩을 지난 것은 동의가 아니다.

#### 6.1.6 접근성

7.2 계약에 더해 다음을 지킨다.

- 동의 화면이 열리면 제목으로 포커스를 옮긴다. 409나 다시 받은 "동의 필요"로 약관이 다시 표시되면 바뀌었다는 안내를
  스크린리더가 읽게 하고, 제목으로 포커스를 옮긴다.
- 확인란마다 필수 여부가 이름에 들어간 native label을 연결한다. 약관 링크는 확인란 label과
  따로 조작할 수 있게 한다.
- 필수 확인이 빠지면 텍스트로 알리고 첫 번째 빠진 확인란으로 포커스를 옮긴다. 버튼을
  비활성화하는 것만으로 이유를 대신하지 않는다.
- 요청 중, 실패, 이용할 수 없음을 색만으로 구분하지 않고 상태 메시지로 알린다.
- 약관을 키보드만으로 끝까지 읽을 수 있어야 한다. 끝까지 스크롤해야만 동의할 수 있게 만들지
  않는다.
- `동의하지 않고 나가기`는 동의 버튼과 같은 방법으로 접근할 수 있어야 한다.

#### 6.1.7 미정

- 약관과 고지의 본문, 약관을 화면에 전달하는 방법
- 연령 기준, 연령 확인란을 둘지, 그 문구
- 투자 서비스 성격에 관한 고지 문구
- 재동의를 거부한 이용자의 기존 기록 처리 방법
- 비밀번호가 아닌 로그인 방식의 동의 흐름. 소셜 로그인을 붙일 때 로그인 정보를 다시 보내는
  대신 한 번만 쓸 수 있는 동의 대기표를 검토한다

정해지기 전에는 임시 문구로 채워 공개하지 않는다.

## 6A. Home (/app) recent records and Review Start

`/app` 홈은 Review Start를 소유하며, 최근 기록 영역은 보조 정보다. 이 절은 화면 상태와
사용자 행동만 정하며 API·저장 구조·인증 protocol은 정하지 않는다.
이 절은 새 API, 백엔드 변경, 새 인증 정책·Token Refresh 방식을 요구하지 않으며, Shared Identity·Finance 인증 계약에 이미 정의된 내용은 복제하지 않고 참조한다.

| 상태 | 화면 |
| --- | --- |
| 인증 상태 확인 중 | 활성화된 인증 시스템이 아직 상태를 판정하지 않은 동안에만 적용. 기록 영역 자리만 유지(로딩 표시). 판정 전에는 예시 기록·개인 기록·빈 화면을 보여주지 않는다. |
| Guest | 예시 기록 + 예시 안내 문구 유지. 예시 기록은 체험용 표시 데이터이며, 클릭·탭으로 상세 화면에 이동하지 않는다. 링크·버튼·클릭 가능한 카드처럼 보이게 만들지 않는다. 본인 기록처럼 보이지 않게 한다. |
| 로그인 · 조회 중 | 로딩 표시. 예시 데이터를 보여주지 않는다. |
| 로그인 · 0건 | 빈 화면. [검토 시작] CTA는 질문 입력칸으로 포커스를 옮긴다(입력 오류를 띄우지 않는다). |
| 로그인 · 1건 이상 | 본인 최근 Journal 최대 2건, 서버가 준 순서 그대로. |
| 로그인 · 조회 실패 | 별도 오류 상태 + 다시 시도. 0건 빈 화면이나 예시로 대체하지 않는다. |
| 로그인 · 인증 만료(401) | 일반 조회 실패나 0건과 구분되는 인증 필요 상태를 보인다. 이전 사용자 기록은 즉시 화면에서 제거한다. 재인증은 이 문서 6절 Auth Entry와 기존 Shared Identity 흐름을 그대로 쓴다. 예시 데이터로 임의 전환하지 않는다. |
| 로그아웃 · 계정 전환 | 이전 사용자 기록을 즉시 제거하고 새 상태로 다시 판정한다. |

- 사용 가능한 인증이 없는 빌드(예: 참조 인증 비활성)에서는 개인 조회가 불가능하므로 인증 상태를 Guest로 취급하고 Guest 표시 규칙을 적용한다. 이 경우 개인 API를 호출하지 않고 개인 기록을 보여주지 않는다. 근거: 결정 F2-A(2026-12-09), RPL-455, ranikun-labs/finance-harness-fe#99.
- 이전 계정의 늦은 응답, 로그아웃 뒤 캐시·지연 응답이 현재 사용자 화면에 표시되면 안 된다. 요청을 시작한 사용자와 현재 사용자가 다르면 그 응답을 저장하거나 렌더링하지 않고 버린다. 로그아웃·재로그인·인증 만료로 인증 세대가 바뀐 뒤 도착한 이전 세대 요청의 응답도 같은 방식으로 버린다. 인증 세대가 바뀌면(로그아웃·계정 전환·재로그인·인증 만료) 이전 세대의 캐시·저장된 응답도 함께 폐기하고, 새 세대 조회 결과만 표시한다.
- 최근 기록은 finance-harness-be `docs/contracts/journal-filter-and-retrospective-v1.md`의 Journal list 계약을 재사용한다.
  순서·사용자 범위·페이지 크기는 그 계약과 Finance Backend가 정하며, 이 절은 서버가 준 순서를 그대로 쓰고 최대 2건만 표시한다.
  클라이언트는 재정렬하지 않는다.
  읽기 API 계약 변경은 Finance Backend가 소유하고, 이 절은 API를 정하지 않는다.
- Journal List / Detail의 Auth required 경계(이 문서 6절)를 약화하지 않는다.
- 접근성: 빈 화면 CTA는 클릭과 키보드(Enter/Space)로 동작하고, 포커스 이동 후 스크린리더가
  입력칸 이름을 읽을 수 있어야 한다. 7.2 계약을 따른다.
- 비범위: 질문 입력·Review 실행 계약, Guest 화면 구성, 그래픽, API·백엔드 변경은 이 절이
  바꾸지 않는다. 구현 추적: RPL-455.
- 8절 Journal List/Detail API의 Deferred 상태는 이 절이 바꾸지 않으며, 실제 운영 연결 여부는 10절 원칙대로 owner contract 준비 여부를 별도로 확인한다.

## 7. Responsive and accessibility contract

### 7.1 Responsive

| Viewport            | Contract                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Phone 393           | Entry Choice independent surface; Editor single column; no persistent type switch; Decision Context collapsible; occurredAt secondary |
| Tablet Portrait 834 | No 480px phone cap; wider readable Editor; single column                                                                              |
| Portrait 1024×1366  | Wider Editor; no forced rail; no excessive empty margin                                                                               |
| Landscape 1194      | Main Editor + Context/Record Info, max two major surfaces                                                                             |
| Desktop 1360+       | Main Editor + Context Rail, max two major surfaces; no 3-pane                                                                         |

Review Result와 Editor를 무조건 동시에 2-pane으로 열지 않는다. Trading Terminal
density를 만들지 않는다.

### 7.2 Accessibility and i18n

기존 FE accessibility contract를 시각 polish보다 우선한다.

- native label, fieldset/legend, `aria-invalid`, `aria-describedby`
- error summary와 first-error focus
- radio keyboard focus, visible focus, 44px 이상 target
- keyboard submit, text-based errors, dirty warning
- ko/en semantic parity
- Entry Choice Link/Button semantics
- Context toggle native semantics
- prefill 후 accessible status
- Auth Resume 후 heading focus
- Finance 동의 화면은 6.1.6을 함께 따른다
- DOM order와 visual rail order 일치

## 8. Deferred Contract Matrix

| Deferred item                           | Owner                                   | Why deferred                                                   | Required input                                                         |
| --------------------------------------- | --------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Auth protocol and provider integration  | Shared Identity / Backend Architecture  | UX concept만 승인됐고 protocol은 제품 UX owner가 소유하지 않음 | Shared Identity contract, provider decision, security review           |
| Auth Resume persistence/transport       | Shared Identity + FE integration        | Resume candidate만 정의됐고 저장·session handoff는 미확정      | Auth state contract, lifecycle, failure/cancel semantics               |
| Finance consent API and terms delivery  | Shared Identity (record, API) / Finance (terms) | 6.1은 화면 의미만 정하며 경로·필드·약관 본문은 미확정          | auth contract Appendix R.5, Finance terms, legal review                |
| Decision Context persistence DTO/schema | Finance Backend Architecture            | immutable presentation과 persistence는 별도 경계               | approved Journal/Context API, data retention and privacy decision      |
| Review API DTO and lifecycle            | Review Engine workstream                | FE는 production API seam을 선행하지 않음                       | Backend Phase 1 Review contract, section/status/error mapping          |
| Stable Review Prefill Field Contract    | Review Engine + Product/UX              | visible field 후보만 있으며 stable DTO는 미확정                | Review section ownership, provenance, user-edit rules                  |
| Production Journal Create activation    | Finance Backend + RPL-48 contract owner | existing transport is protected and Production Create is OFF   | backend readiness, integration approval, RPL-48 compatibility evidence |
| Journal List/Detail API                 | Finance Backend Architecture            | current FE presentation/fixture is not production read model   | owner-scoped read model, auth and not-found contract                   |
| Guest Review exact limits               | Product + Entitlement/Usage owners      | “limited” is semantic only; no numbers are approved            | entitlement policy, abuse/cost evidence, legal/privacy review          |

Deferred item을 완료된 것으로 표시하거나 이 문서에서 DTO·endpoint·schema를
발명하지 않는다.

## 9. Protected boundaries

다음 기존 계약은 이 UX Delta로 변경하지 않는다.

- `JournalCreateCommand`
- `JournalCreateRequest`
- `JournalCreatePort`
- `HttpJournalCreatePort`
- `POST /finance/journals`
- `create_failed` / `invalid_result`
- internal discriminator `investment | study`
- Production Create: OFF
- RPL-68 Primary IA: 검토 / 저널

Transport가 UX 구현과 충돌하면 직접 변경하지 않고 별도 Future Contract Delta로
보고한다.

## 10. Implementation slice proposal

이 제안은 구현 승인이 아니라 FE 작업 경계를 정리한 것이다.

| Slice | Scope                                                                                                         | Explicit non-goals                                          |
| ----- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| UX-1  | Direct Entry Choice, naming, focused route entry, persistent switch removal                                   | transport, auth protocol, backend                           |
| UX-2  | 판단 기록/학습 노트 focused editor hierarchy, occurredAt secondary, validation and dirty warning preservation | new taxonomy, API/persistence                               |
| UX-3  | Review Handoff CTAs and editable Learning Draft fixture/view-model semantics                                  | hidden prefill, full-result copy, autosave, Review DTO      |
| UX-4  | Review-derived Decision Context presentation plus Auth Entry/resume seam                                      | persistence DTO, OAuth/session protocol, backend activation |
| UX-5  | Responsive, A11Y, ko/en regression and protected-contract verification                                        | architecture redesign, Production Create activation         |
| UX-6  | Finance 최초 이용 동의 화면과 결과별 안내(6.1), 온보딩 CTA 문구                                               | 약관 본문, 연령 기준, 동의 저장·판정, API 이름              |

각 slice는 실제 구현 전에 필요한 owner contract가 준비됐는지 별도로 확인한다.

## 11. Related canonical documents

- [Finance Product Policy](./finance-product-policy.md)
- [Finance Onboarding and Identity Policy](./finance-onboarding-and-identity-policy.md)
- Future Review Engine Contract — Deferred (owner: Finance Review Engine workstream)
- [Finance Core Loop and Domain Contract](../04-backend-architecture/finance-core-loop-and-domain-contract.md)
- [Finance User Data Policy](../05-product-legal-ops/finance-user-data-policy.md)
