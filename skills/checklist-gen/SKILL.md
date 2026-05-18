# checklist-gen — 인허가 체크리스트 생성

## Description

제품 등급과 대상 시장을 입력받아
인허가 신청에 필요한 전체 문서 체크리스트를 생성한다.
담당 부서 매핑 및 최신 규제 요구사항(사이버보안, PMCF 등)을 포함한다.

## Trigger

- "체크리스트 만들어줘", "어떤 서류가 필요해요?"
- "인허가 준비 목록", "제출 서류 목록"
- 특정 제품 + 특정 시장 조합으로 문서 목록 문의

## Instructions

1. 다음 정보를 확인한다:
   - 제품 종류 및 등급 (MFDS 등급 또는 FDA Class)
   - 대상 시장 (MFDS / FDA / CE-MDR, 복수 가능)
   - SW 포함 여부 (SaMD 여부)
   - 특수 사항 (멸균 여부, 체내삽입 여부, 진단용 여부)

2. 각 시장별 필수 문서 목록을 생성한다.

### MFDS 2등급 인증 기본 서류
- 기술문서 (성능, 안전성)
- 위험관리보고서 (ISO 14971)
- 전기안전 시험성적서 (IEC 60601-1, 해당 시)
- EMC 시험성적서 (IEC 60601-1-2, 해당 시)
- SW 문서 (IEC 62304, SaMD 시)
- GMP 적합인정서 (ISO 13485)
- 사이버보안 문서 (SW 포함 시, MFDS 가이드라인 2024)

### FDA 510(k) 기본 서류 (eSTAR)
- Device Description
- Substantial Equivalence
- Performance Testing
- Biocompatibility (ISO 10993, 해당 시)
- SW Documentation (FDA SW guidance, SaMD 시)
- Cybersecurity Documentation (Section 524B, SaMD 시)
- SBOM (SaMD 시)
- Labeling

### CE-MDR Technical Documentation 기본 서류
- Technical Documentation (Annex II)
- Clinical Evaluation Report (CER)
- PMCF Plan + Report
- Risk Management File (ISO 14971)
- IFU / Labeling (EU MDR Annex I)
- Post-Market Surveillance Plan
- Declaration of Conformity
- EU Authorized Representative 지정

3. 각 항목에 담당 부서를 매핑한다:
   - R&D: 성능시험, SW 문서, 설계 문서
   - QA: GMP, 위험관리, 프로세스 검증
   - RA: 기술문서 총괄, 규제 제출
   - 생산: 제조방법, 공정 검증

4. JSON 구조로 출력한다.

## Output Format

```json
{
  "market": "MFDS",
  "product_class": "2등급",
  "checklist_items": [
    {
      "item": "기술문서",
      "responsible_dept": "RA",
      "template_ref": "templates/mfds/technical-doc.md",
      "standard": "의료기기법 시행규칙 별표3",
      "status": "미착수"
    }
  ]
}
```

## Constraints

- 최신 규제 강화 사항 반드시 포함:
  - FDA: Cybersecurity (Section 524B, 2023), SBOM
  - CE-MDR: PMCF (강화), PMS (강화)
  - MFDS: 사이버보안 가이드라인 (2024~)
- 담당 부서 매핑은 현실적으로 작성 (RA가 모든 문서 담당 불가).
- 누락 항목 없도록 체크 후 출력.
