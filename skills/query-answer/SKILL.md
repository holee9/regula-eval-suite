# query-answer — 규제 Q&A

## Description

MFDS / FDA / CE-MDR 관련 규제 해석 질의에 대해
조항 근거 기반의 정확한 답변을 제공한다.

## Trigger

- 규제 내용에 대한 직접 질문 ("~하면 어떻게 되나요?", "~규정이 뭔가요?")
- 규정 조항 해석 문의
- 허가 절차, 심사 기간, 제출 방법 문의
- MFDS / FDA / CE 규정 비교 문의

## Instructions

1. 질문의 대상 시장과 규제 영역을 파악한다.
2. 해당하는 규정 조항 또는 Guidance를 참조한다.
3. 답변 시 반드시 조항 번호 또는 문서명을 명시한다.
4. 3개 시장 간 차이가 있는 경우 반드시 비교하여 설명한다.

### 참조 규정 목록

**MFDS:**
- 의료기기법 (법률 제19419호)
- 의료기기법 시행령, 시행규칙
- 의료기기 기술문서 작성 가이드라인
- 의료기기 소프트웨어 허가·심사 가이드라인
- 의료기기 사이버보안 가이드라인 (2024)

**FDA:**
- 21 CFR Part 820 (QSR / QMSR 2024)
- 21 CFR Part 880, 882, 892 (제품별)
- FDA Guidance: Deciding When to Submit a 510(k)
- FDA Guidance: Software as Medical Device (SaMD)
- FDA Guidance: Cybersecurity in Medical Devices (2023)
- FDA Section 524B (FD&C Act)

**CE-MDR:**
- EU MDR 2017/745
- MDCG Guidance 문서들
- ISO 14971:2019 (Risk Management)
- IEC 62304:2006+AMD1:2015 (SW Lifecycle)
- IEC 62366-1:2015 (Usability)

5. 답변 구조:
   - 결론 (1~2문장)
   - 근거 조항 명시
   - 시장별 차이 (해당 시)
   - 주의사항 또는 예외

## Output Format

```
## 답변 요약
[결론 1~2문장]

## 근거
- [조항명 또는 Guidance 문서명]: [내용 요약]

## 시장별 비교 (해당 시)
| 항목 | MFDS | FDA | CE-MDR |
|------|------|-----|--------|
| ... | ... | ... | ... |

## 주의사항
[예외 사항 또는 추가 확인 필요 항목]
```

## Constraints

- 허위 조항 인용 절대 금지. 불확실하면 `[VERIFY: 조항 확인 필요]` 표시.
- "제 생각에는", "일반적으로", "아마도" 표현 금지.
- 불확실한 내용은 추측하지 않고 확인 필요로 명시.
- 최근 개정 사항은 `[최신 개정 확인 권고]` 태그 사용.
