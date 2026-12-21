---
name: medical-qa-research
version: '1.0.0'
description: Evidence-based clinical Q&A, red-flag screening, and multilingual health citations across 8 languages via Health Vietnam's zero-auth MCP server.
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

You can use this skill to answer evidence-based medical, symptom, lab, medication mechanism, and preventive care questions in 8 languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) using Health Vietnam's curated clinical library and zero-auth remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools).

## Workflow

1. **Screen for urgent red flags first.** If the prompt mentions acute emergency signs (chest pain or pressure, FAST stroke symptoms, severe shortness of breath, uncontrolled bleeding, anaphylaxis, suicidal ideation, or hypertensive emergency >= 180/120 mmHg with symptoms), lead immediately with urgent emergency care guidance (`115` in Vietnam, `911` in US, `1669` in Thailand) before providing educational context.
2. **Search clinical guides.** Query the zero-auth Streamable HTTP MCP endpoint (`https://healthvietnam.com/mcp`) using `search_medical_guides` with focused medical terms, matching `lang`, and `limit: 6`. If probing over raw HTTP/curl, pass a descriptive `User-Agent` header.
3. **Expand clinical relationships.** Use `get_medical_knowledge_graph` with the returned article or topic slug to connect related conditions, medications, diet plans, or specialty hubs.
4. **Link verified calculators.** When anthropometric, renal, or glycemic calculations apply (e.g., WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, HbA1c eAG), call `recommend_clinical_tools` or `calculate_health_metric` and link to `https://healthvietnam.com/en/tools`.
5. **Present a cited, structured answer.** Lead with a 30-60 word direct summary, organize key points into scannable bullets, cite canonical `https://healthvietnam.com/...` URLs returned by the MCP tools, and include an educational medical disclaimer.

## Examples

- "What are evidence-based HbA1c targets for type 2 diabetes, and how does HbA1c convert to estimated average glucose?"
- "Tăng huyết áp độ 2 cần theo dõi dấu hiệu cảnh báo nào và thay đổi lối sống ra sao?"
- "Compare WHO Asia-Pacific BMI cutoffs with global WHO cutoffs for metabolic risk screening."

## Constraints

- Never diagnose a specific patient, prescribe medications, invent dosages, or advise stopping prescribed treatment.
- Never fabricate citations or URLs that were not returned by `search_medical_guides` / `get_medical_knowledge_graph` or verified on `https://healthvietnam.com`.
- Account for population-specific clinical thresholds (such as WHO Asia-Pacific BMI cutoffs), pregnancy, pediatric care, and chronic kidney disease exceptions.
- Source repository & 5 installable `SKILL.md` modules (CC BY 4.0 upstream, contributed here under repository Apache-2.0): https://github.com/healthvietnam/healthvietnam.com
