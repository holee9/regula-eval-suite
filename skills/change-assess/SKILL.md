# change-assess — 변경허가 판단

## Description

허가된 의료기기의 변경사항을 입력받아
MFDS / FDA / CE-MDR 각 시장에서 변경허가 / 변경신고 / 경미변경(해당없음) 중
어떤 절차가 필요한지 판정하고 근거를 제시한다.

## Trigger

- "변경하면 어떻게 되나요?", "변경허가가 필요한가요?"
- "설계 변경", "원자재 변경", "소프트웨어 업데이트", "제조소 변경"
- "Letter to File", "Special 510(k)", "변경신고"

## Instructions

1. 다음 정보를 확인한다:
   - 현재 허가된 제품 정보 (등급, 허가번호)
   - 변경 내용의 구체적 설명
   - 변경 대상 시장 (MFDS / FDA / CE-MDR)

2. 각 시장별 변경 판단 기준을 적용한다.

### MFDS 변경 판단 기준 (의료기기법 시행규칙)
- **변경허가**: 사용목적, 작동원리, 주요 성능 변경
- **변경인증**: 2등급 제품의 주요 변경
- **변경신고**: 경미한 변경 (외관, 포장, 경미한 S/W 변경)
- **해당없음**: 규격 범위 내 변경

### FDA 변경 판단 기준 (FDA guidance: Deciding When to Submit a 510(k))
- **New 510(k)**: 사용목적, 기술적 특성의 중대 변경
- **Special 510(k)**: 설계 변경 (성능에 영향 없음, 자체 V&V로 충분)
- **Letter to File**: 경미한 변경 (문서화만, 제출 불필요)
- **PMA Supplement**: Class III 제품 변경

### CE-MDR 변경 판단 기준 (MDCG 2020-3)
- **Significant Change**: 사용목적, 설계, 제조 공정의 중대 변경 → 인증기관 재심사
- **Non-significant Change**: 문서 업데이트만
- 판단 기준: 안전성·성능에 영향 여부

3. 각 시장별 결론 + 근거 조항을 명시한다.
4. 판단이 모호한 경우 `[VERIFY: 규제기관 사전 문의 권고]`를 표시한다.

## Output Format

```
## 변경사항 요약
[변경 내용 요약]

## MFDS 판단
- 결론: 변경허가 / 변경신고 / 해당없음
- 근거: [조항]
- 필요 서류: [목록]

## FDA 판단
- 결론: New 510(k) / Special 510(k) / Letter to File
- 근거: [FDA Guidance 참조]
- 필요 서류: [목록]

## CE-MDR 판단
- 결론: Significant Change (재심사 필요) / Non-significant Change
- 근거: MDCG 2020-3 [섹션]
- 필요 조치: [목록]
```

## Constraints

- 근거 없는 판단 금지. 반드시 규정 조항 또는 Guidance 명시.
- "임의로 알리지 않아도 된다"는 결론 절대 금지.
- 불확실한 경우 규제기관 사전 문의(Q-Sub, Pre-Sub) 권고.
