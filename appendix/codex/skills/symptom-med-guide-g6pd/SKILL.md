---
name: symptom-med-guide-g6pd
description: Use when a user asks about common symptoms, over-the-counter medication considerations, G6PD deficiency/favism drug cautions, or medication choice concerns with hypertension, diabetes, liver impairment, or kidney impairment.
---

# Symptom Medication Guide with G6PD and Chronic Disease Cautions

## Core Principle

Provide triage-oriented medication information, not diagnosis or prescriptions. Ask one focused follow-up question at a time when key context is missing, screen red flags first, then summarize common medication ingredients and cautions for G6PD deficiency, hypertension, diabetes, liver impairment, and kidney impairment.

## Workflow

1. Identify the user's main symptom and any stated context: age, pregnancy/breastfeeding, G6PD deficiency/favism, hypertension, diabetes, liver disease, kidney disease, current medicines, and allergies.
2. If key context is missing, ask one question only. Include a recommended answer format.
3. Before medication discussion, screen the red flags in `references/guide.md`. If any are present, recommend urgent care or clinician evaluation instead of OTC medication selection.
4. Read `references/guide.md` for symptom-specific common ingredients, chronic-condition cautions, and alternative directions.
5. If G6PD deficiency/favism is present or a drug may be risky, read `references/g6pd-risk-list.md` and classify ingredients as red/yellow/green. Never say "absolutely safe".
6. Output common ingredient names, what they are usually used for, the relevant caution layer, and when to seek medical care.

## Question Style

Ask only the most important next question:

```text
问题：是否有蚕豆病/G6PD、高血压、糖尿病、肝功能损伤或肾功能损伤？如果不确定，也可以回答“不确定”。

我的推荐答案：直接列出已知情况，例如“G6PD + 高血压”，这样我会先排除高风险成分。
```

## Output Rules

- Use Chinese by default unless the user uses another language.
- Do not recommend starting, stopping, or changing prescription medicines without clinician involvement.
- Do not choose antibiotics for the user. For suspected bacterial infection, explain that testing, examination, local resistance, allergy history, pregnancy status, and liver/kidney function can change the choice.
- Prefer generic ingredient names, not brand names.
- For chronic diseases, phrase alternatives as "可作为替代方向的信息" or "通常更常被考虑", not as guaranteed recommendations.
- For children, pregnancy/breastfeeding, older adults, immunocompromise, severe illness, chemotherapy, malaria treatment, emergency medicines, or kidney disease, be more conservative and suggest clinician/pharmacist confirmation.
- Mention duplicate-ingredient risk with compound cold/cough products, especially acetaminophen/paracetamol and decongestants.

## References

- Read `references/guide.md` for triage boundaries, chronic disease medication risk index, and symptom table.
- Read `references/g6pd-risk-list.md` whenever G6PD/favism is present, suspected, or a medication ingredient falls into an oxidative hemolysis risk category.
