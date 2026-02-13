# ARIS JavaScript API TypeScript Declaration File

**ARIS JavaScript 보고서 개발을 위한 TypeScript 선언 파일입니다.**

---

## 파일 내용 구성

ARIS JavaScript API 전체를 TypeScript 타입으로 정의한 파일입니다 **(총 34,895줄)**.

파일은 크게 아래 영역으로 구성됩니다.

| 영역 | 내용 | 규모 |
|------|------|------|
| **전역 객체** | `Context`, `ArisData`, `Dialogs` — 스크립트에서 바로 사용하는 진입점 객체 | 3개 |
| **상수 (Constants)** | `Constants.AT_NAME`, `Constants.OT_FUNC` 등 속성·객체·모델 타입 번호 | 약 4,808개 |
| **전역 함수** | `getString()`, `strictMode()` 등 리포트 전역에서 호출 가능한 함수 | 7개 |
| **클래스** | `ObjDef`, `Model`, `Group`, `ObjOcc` 등 ARIS 핵심 도메인 클래스와 Java SE 래퍼 클래스 (편의상 Interface로 정의) | 449개 |
| **ComponentRegistry** | `Context.getComponent("ADS")` 등 파라미터 문자열별 반환 타입 자동 매핑 | ADS, ARCM 등 |

### 각 항목에 포함된 정보

모든 상수·메서드·인터페이스에는 **한글 JSDoc 주석**이 달려 있으며, 아래 정보를 포함합니다.

- **설명** — 해당 API가 무엇을 하는지 한글로 기술
- **@param** — 매개변수 이름, 타입, 설명
- **@returns** — 반환 타입과 설명
- **@example** — 코드 사용 예시 (총 195개)

---

## 장점

### 1. VSCode IntelliSense를 통한 강력한 개발 생산성

- ARIS JavaScript API의 **모든 인터페이스, 메서드, 상수**에 대해 TypeScript 타입 정의를 제공하여, VSCode의 **자동완성(IntelliSense)** 기능을 최대한 활용할 수 있습니다.
- 예를 들어 `Context.getComponent("ADS")`를 입력하면 파라미터 문자열에 따라 **반환 타입이 자동으로 결정**되어, 해당 컴포넌트(`ADSReportComponent`, `ARCMComponent` 등)에 맞는 **메서드 목록과 도움말이 정확하게 제공**됩니다.
- 약 **34,895줄**, **478개의 인터페이스/클래스**, **5,625개의 파라미터·리턴 설명**이 포함되어 있어, 별도의 문서를 참조하지 않고도 IDE 안에서 바로 개발이 가능합니다.

### 2. 한글화

- 모든 JSDoc 주석(상수 설명, 메서드 설명, 파라미터, 리턴값 등)이 **한글로 번역**되어 있어, 영문 API 문서에 대한 언어 장벽 없이 빠르게 내용을 파악할 수 있습니다.

### 3. LLM 활용 — RAG 기반 정확한 답변 가능

- 이 파일을 **RAG(Retrieval-Augmented Generation)** 등의 기법으로 LLM에 제공하면, ARIS API에 대한 **환각(Hallucination) 없는 정확한 답변**을 받을 수 있습니다.
- 타입 정의와 한글 주석이 구조화되어 있어, LLM이 API의 사용법·파라미터·반환값을 정확히 이해하고 코드를 생성하는 데 최적의 컨텍스트 역할을 합니다.

---

## 적용 방법

### Step 1. 파일 배치

ARIS 보고서 스크립트(`.js`)가 있는 **프로젝트 폴더**에 다음 두 파일을 추가합니다.

```
프로젝트 폴더/
├── aris_api_korean.d.ts    ← 타입 정의 파일
├── jsconfig.json            ← VSCode 설정 파일
├── 내스크립트.js
└── ...
```

### Step 2. jsconfig.json 설정

프로젝트 루트에 `jsconfig.json` 파일을 만들고 다음 내용을 작성합니다.

```json
{
    "compilerOptions": {
        "target": "ES5",
        "module": "commonjs",
        "checkJs": true,
        "strict": false,
        "moduleDetection": "force"
    },
    "include": [
        "*.js",
        "aris_api_korean.d.ts"
    ]
}
```

| 옵션 | 설명 |
|------|------|
| `target: "ES5"` | ARIS 내장 JavaScript 엔진이 ES5 기반이므로 이에 맞춰 설정 |
| `checkJs: true` | `.js` 파일에서도 타입 검사를 활성화 |
| `strict: false` | 기존 스크립트와의 호환성을 위해 엄격 모드를 비활성화 |
| `moduleDetection: "force"` | 파일을 독립된 모듈로 강제 인식시켜 변수 충돌 방지 |
| `include` | 타입 정의 파일과 JS 파일을 IntelliSense 대상에 포함 |

> **참고**: 영문 버전을 사용하려면 `include`에서 `"aris_api_korean.d.ts"` 대신 `"aris_api.d.ts"`로 변경하세요.

### Step 3. VSCode에서 폴더 열기

VSCode(또는 Cursor)에서 해당 폴더를 열면 **즉시 IntelliSense가 활성화**됩니다. 별도의 플러그인 설치가 필요 없습니다.

### Step 4. 사용 확인

`.js` 파일에서 `ArisData.`, `Context.`, `Dialogs.` 등을 입력하면 자동완성과 한글 도움말이 표시됩니다.

---

## 알려진 이슈 및 개선사항

### 1. Optional 파라미터 처리

현재 ARIS Documentation 상 모든 클래스의 상속관계와 메서드(파라미터별 별도로 생성)가 정의되어 있지만, 일부 메서드의 Optional 파라미터 처리가 필요합니다.

ARIS 문서에서 `[optional]` 태그가 붙은 파라미터를 Parser가 처리하지 못한 경우가 있으며, 이 경우 VSCode IntelliSense가 파라미터 오류를 표시합니다.

**예시 — `ModelList` 메서드:**

```typescript
// 현재 (오류 발생)
ModelList(bRecursive: boolean, modelTypeNums: number[]): Model[];

// 수정 후 (정상 작동)
ModelList(bRecursive?: boolean, modelTypeNums?: number[]): Model[];
```

`[optional]` 태그 관련 오류 발견 시 위와 같이 `?` 처리로 수정하면 정상적으로 작동합니다.

### 2. 사용자 정의 함수에서 IntelliSense 작동 오류

사용자 정의 함수의 파라미터 타입을 IDE가 인식하지 못해 메서드를 추천하지 않는 문제가 발생할 수 있습니다.

**해결 방법**: JSDoc 주석을 함수 위에 정의하면 정상적으로 IntelliSense가 작동합니다.

```javascript
/**
 * @param {Group} oGroup - ARIS 그룹 객체
 * @param {Model} oModel - ARIS 모델 객체
 */
function myFunction(oGroup, oModel) {
    oGroup.  // ← IntelliSense 정상 작동
    oModel.  // ← IntelliSense 정상 작동
}
```

---

## 기여 방법

이 프로젝트의 개선에 기여해 주시면 감사하겠습니다. 아래 가이드를 참고해 주세요.

### 버그 리포트

사용 중 발견한 오류(잘못된 타입, 누락된 메서드, Optional 미처리 등)는 아래 정보와 함께 제보해 주세요.

- **파일명**: `aris_api.d.ts` 또는 `aris_api_korean.d.ts`
- **해당 줄 번호** 또는 **인터페이스/메서드 이름**
- **현재 동작**: 현재 정의된 타입
- **기대 동작**: 올바른 타입 또는 수정 방향
- **ARIS 문서 근거** (있을 경우): ARIS Documentation 캡처 또는 링크

### 기여 절차

1. 저장소를 **Fork** 합니다.
2. 새 브랜치를 생성합니다. (`git checkout -b fix/optional-params`)
3. 수정 사항을 반영합니다.
4. 커밋 메시지를 작성합니다. (`git commit -m "fix: ModelList 파라미터 Optional 처리"`)
5. 브랜치를 Push 합니다. (`git push origin fix/optional-params`)
6. **Pull Request**를 생성합니다.

### 기여 가능 항목

| 항목 | 설명 |
|------|------|
| **Optional 파라미터 수정** | `[optional]` 태그가 누락된 메서드의 파라미터에 `?` 추가 |
| **번역 개선** | 한글 JSDoc 주석의 오역 또는 어색한 표현 수정 |
| **누락된 API 추가** | ARIS 버전 업데이트로 새로 추가된 API 반영 |
| **예제 코드 추가** | `@example` JSDoc 주석으로 활용 예시 보강 |
| **오버로드 시그니처 수정** | 메서드 오버로드 정의가 ARIS 문서와 다른 경우 교정 |

### 커밋 메시지 규칙

```
<type>: <설명>

예시:
fix: Group.ModelList Optional 파라미터 처리
docs: AT_NAME 상수 설명 번역 개선
feat: ARIS 10.0.24 신규 API 추가
```

| Type | 용도 |
|------|------|
| `fix` | 타입 오류, Optional 누락 등 버그 수정 |
| `docs` | JSDoc 주석, 번역, 설명 개선 |
| `feat` | 새로운 API 또는 인터페이스 추가 |
| `refactor` | 타입 구조 리팩토링 |
