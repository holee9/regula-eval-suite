# doc-draft — 인허가 문서 초안 생성

## Description

대상 규제기관(MFDS / FDA / CE-MDR)과 문서 종류를 입력받아
표준 구조에 맞는 인허가 문서 초안을 생성한다.

## Trigger

- "기술문서 작성", "초안 만들어줘", "문서 생성"
- 특정 문서 명칭 언급: "510(k) Summary", "CER", "PMCF", "위험관리보고서" 등
- "어떤 내용을 써야 하나요?" (문서 구조 문의)

## Instructions

1. 다음 정보를 확인한다:
   - 대상 규제기관 (MFDS / FDA / CE-MDR)
   - 문서 종류
   - 제품 정보 (등급, 용도, 구성)
   - 회사 SOP 적용 여부 (MD-process 참조)

2. 해당 규제기관의 요구 구조에 따라 문서를 생성한다.

### MFDS 기술문서 필수 섹션
- 제품명 및 모델명
- 제품의 사용 목적
- 성능 및 사양
- 안전성 및 유효성 자료 (성능시험, 위험관리)
- 제조방법 요약
- 표준 및 규격 적합성

### FDA 510(k) 필수 섹션 (eSTAR 기준)
- Device Description
- Substantial Equivalence Discussion
- Performance Testing Summary
- Software Documentation (해당 시)
- Biocompatibility (해당 시)
- Sterilization (해당 시)
- Labeling

### CE-MDR Technical Documentation (Annex II) 필수 섹션
- Device Description and Specification
- Design and Manufacturing Information
- General Safety and Performance Requirements (Annex I)
- Benefit-Risk Analysis and Risk Management
- Product Verification and Validation
- Clinical Evaluation (CER)
- Post-Market Surveillance (PMS/PMCF)

3. 미완성 섹션은 `[TBD: 내용 입력 필요]`로 명시한다.
4. 회사 SOP(MD-process)에서 정의한 문서 작성 규칙을 적용한다.
5. 결과를 Markdown 파일로 저장한다 (`draft_output.md`).

## Output Format

- 파일명: `draft_output.md`
- 구조: Markdown, ## 섹션 헤더 사용
- 미완성 항목: `[TBD: 설명]`
- 근거 조항: 각 섹션 하단에 `> 근거: 조항명` 형식

## Constraints

- 없는 데이터를 임의로 채우지 않는다. 반드시 `[TBD]`로 표시.
- 규제 요구사항과 다른 구조 생성 금지.
- 문서 분량: 최소 500자 이상 (의미 있는 내용 기준).
