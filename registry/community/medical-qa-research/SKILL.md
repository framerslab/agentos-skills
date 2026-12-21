---
name: medical-qa-research
version: '1.2.0'
description: Educational clinical Q&A, red-flag screening, 60 calculators & 52 health quizzes across 8 languages via Health Vietnam's zero-auth MCP server.
author: HealthVietnam
namespace: community
category: research
tags: [medical, healthcare, clinical-qa, nutrition, vietnam, southeast-asia, mcp]
requires_secrets: []
requires_tools: []
metadata:
  agentos:
    emoji: "\U0001FA7A"
    homepage: https://github.com/healthvietnam/healthvietnam.com
---

# Medical Q&A Research (Health Vietnam)

You can use this skill to provide general educational medical, symptom, lab, medication mechanism, and preventive care reference information in 8 languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) using Health Vietnam's curated clinical library and zero-auth remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools as of `v1.2.0`).

## Workflow

1. **Screen for urgent red flags first.** If the prompt mentions acute emergency signs (chest pain or pressure, FAST stroke symptoms, severe shortness of breath, uncontrolled bleeding, anaphylaxis, suicidal ideation, or hypertensive emergency >= 180/120 mmHg with symptoms), lead immediately with urgent local emergency care guidance (e.g., `115` in Vietnam, `911` in US, `1669` in Thailand, or the user's local emergency number) before providing educational context.
2. **Search clinical guides.** Query the zero-auth Streamable HTTP MCP endpoint (`https://healthvietnam.com/mcp`) using `search_medical_guides` with focused medical terms, matching `lang`, and `limit: 6`. If probing over raw HTTP/curl, pass a descriptive `User-Agent` header. Never send identifiable patient PHI in tool arguments.
3. **Expand clinical relationships.** Use `get_medical_knowledge_graph` or `search_medical_hubs` with the returned article, ICD-10 condition, or WHO ATC drug slug to connect related conditions, medications, diet plans, or specialty hubs.
4. **Link verified calculators & quiz methodologies.** When anthropometric, renal, glycemic, or health-screening assessments apply across the 60 validated clinical calculators and 52 interactive health quizzes (e.g., WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, FIB-4, HbA1c eAG), call `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, or `get_health_quiz_methodology` and link to `https://healthvietnam.com/en/tools` or `https://healthvietnam.com/en/quizzes`.
5. **Present a cited, structured answer.** Lead with a 30-60 word direct summary, organize key points into scannable bullets, cite canonical `https://healthvietnam.com/...` URLs returned by the MCP tools, and include an educational medical disclaimer.

## Examples

- "What are evidence-based HbA1c targets for type 2 diabetes, and how does HbA1c convert to estimated average glucose?"
- "Tăng huyết áp độ 2 cần theo dõi dấu hiệu cảnh báo nào và thay đổi lối sống ra sao?"
- "Compare WHO Asia-Pacific BMI cutoffs with global WHO cutoffs for metabolic risk screening."

## Constraints

- Educational health information only — never diagnose a specific patient, prescribe medications, invent dosages, or advise stopping prescribed treatment.
- Do not send personally identifiable health information (PHI) to the remote MCP endpoint; use non-identifying or synthetic values only.
- Never fabricate citations or URLs that were not returned by `search_medical_guides` / `get_medical_knowledge_graph` or verified on `https://healthvietnam.com`.
- Account for population-specific clinical thresholds (such as WHO Asia-Pacific BMI cutoffs), pregnancy, pediatric care, and chronic kidney disease exceptions.
- Source repository (`v1.2.0`, 5 installable `SKILL.md` modules, CC BY 4.0 upstream, contributed here under repository Apache-2.0): https://github.com/healthvietnam/healthvietnam.com
