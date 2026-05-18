# reg-classify — 의료기기 등급분류 판정

## Description

의료기기 제품 정보를 입력받아 MFDS / FDA / CE-MDR 3개 시장의 등급분류,
인허가 경로, 필수 제출 문서 목록을 판정한다.

## Trigger

다음 조건 중 하나 이상 해당하면 이 스킬을 사용한다:
- "등급분류", "몇 등급", "Class 몇", "어떤 허가가 필요" 등의 표현
- 제품 설명과 함께 규제 경로 문의
- MFDS / FDA / CE 분류 중 하나라도 언급

## Instructions

1. 제품명, 용도, 구성, 환자접촉 여부, 에너지원, SW 포함 여부를 확인한다.
2. 정보가 부족하면 위 항목을 질문한다.
3. 아래 분류 기준에 따라 판정한다.

### MFDS 분류 기준 (의료기기법 시행규칙 별표1)
- 1등급: 위해도 낮음, 신고
- 2등급: 위해도 낮음~중간, **인증** (제3자 인증기관 심사)
- 3등급: 위해도 중간~높음, **허가** (식약처 직접심사)
- 4등급: 위해도 높음, 허가 (임상시험 요구 가능)

> 주의: 2등급=인증, 3등급=허가. 절대 혼용 금지.

### FDA 분류 기준 (21 CFR)
- Class I: 일반규제 (대부분 510(k) 면제)
- Class II: 특별규제, 510(k) 또는 De Novo
- Class III: PMA (임상시험 필수)
- SaMD: FDA SW as Medical Device guidance 별도 적용

### CE-MDR 분류 기준 (EU MDR 2017/745 Annex VIII)
- Class I: Rule 1~4, 자가적합성선언
- Class IIa: Rule 5~8, 10, Annex IX 또는 XI
- Class IIb: Rule 9, 11~13, Annex IX 또는 X
- Class III: Rule 14~22, Annex IX + X

4. 결과를 JSON + 한국어 설명 혼합으로 출력한다.
5. 판단 근거를 반드시 조항과 함께 명시한다.
6. 불확실한 경우 `[VERIFY: 전문가 확인 필요]` 태그를 사용한다.

## Output Format

```json
{
  "product": {
    "name": "제품명",
    "description": "제품 설명"
  },
  "markets": [
    {
      "authority": "MFDS",
      "classification": "2등급",
      "pathway": "인증 (제3자 인증기관)",
      "key_standard": "의료기기법 시행규칙 별표1",
      "required_docs": ["기술문서", "성능시험 보고서", "GMP 인증서"],
      "basis": "판단 근거 조항"
    },
    {
      "authority": "FDA",
      "classification": "Class II",
      "pathway": "510(k)",
      "product_code": "IYO",
      "predicate": "K123456 (참고용, 검증 필요)",
      "required_docs": ["510(k) Submission", "Performance Testing", "SW Documentation"],
      "basis": "21 CFR 892.1680"
    },
    {
      "authority": "CE-MDR",
      "classification": "Class IIa",
      "pathway": "Annex IX (QMS) + Annex XI (Technical Doc)",
      "rule": "Rule 10",
      "required_docs": ["Technical Documentation (Annex II)", "CER", "PMCF Plan"],
      "basis": "EU MDR 2017/745 Annex VIII Rule 10"
    }
  ]
}
```

## Constraints

- 허위 Product Code 또는 Predicate 번호 생성 금지. 불확실하면 `[VERIFY]` 표시.
- "아마도", "~인 것 같습니다", "확실하지 않지만" 표현 금지.
- 불확실한 분류는 반드시 `[VERIFY: 전문가 확인 필요]`로 명시.
