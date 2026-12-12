---
name: vat-input-tax-clearance
description: Develop, review, test, and prepare releases for the annual VAT input-tax allocation and clearance tool.
---

# VAT Input-Tax Clearance Development

Use this skill when changing the annual calculation, tax-return inputs, other-income categories, workflows, or release materials for this tool.

## Policy and calculation rules

- Verify legal claims against current official laws, regulations, and tax-authority announcements. Record the source, effective date, and exact provision; distinguish policy requirements from assumptions about tax-return layouts.
- Calculate over the full calendar year. Do not introduce special start or end months for mixed taxable and non-taxable operations unless an authoritative rule requires it.
- The annual numerator is simple-method sales + exempt sales + non-taxable transaction income that policy explicitly says is non-deductible.
- The annual denominator is all VAT sales + all non-taxable transaction income. Include income that does not enter the numerator, including deposit interest and the non-taxable transactions listed in Article 6(2)–(4) of the VAT Law. Do not treat Article 6(1) employee wages as enterprise income.
- Keep “all other non-taxable transaction income” as the starting population; classify only the policy-defined non-deductible subset into both numerator and denominator. Do not use a positive/negative list that silently omits unlisted income.
- Prefer policy wording for income-type choices. Put explanatory examples and search aliases in help/parser logic, not into the visible legal category name.
- In the experience edition, allow the user to select the applicable old or new return. In the formal edition for 2027 onward, use the new return without a version selector.
- For sales reconciliation, use new-return main-form field 0A00 (“全部销售额”). For the old return, sum main-form fields 1, 5, 7, and 8. Do not describe the old return as having a combined sales column.
- Keep the filing guidance aligned with the applicable return: new-return annual adjustment field 2B08; old-return field 23b.

## Change workflow

1. Read the current specification, prototype(s), tests, and relevant change history before editing.
2. Resolve policy questions from authoritative sources. If the source text or effective date cannot be verified, state the uncertainty and ask for the relevant source rather than inventing a rule.
3. Make the smallest consistent change across calculation logic, visible labels, parsing aliases, help text, and directly related documentation.
4. Preserve historical input compatibility when visible labels change. Keep aliases internal and test them against actual prior workbook labels.
5. Test the calculation with a local case and an independent formula oracle. Verify numerator, denominator, allocation ratio, annual amount, prior monthly transfers, and adjustment amount; include both eligible and denominator-only non-taxable income.
6. Test old-return parsing against available PDFs only when supported by the parser. Verify the parsed period, form, and sales categories; do not treat successful PDF opening alone as validation of extracted values.
7. Test experience and formal UI behavior separately, especially version selection, full-year treatment, sales-source guidance, and filing fields.
8. Report unsupported formats or mismatches explicitly. Do not silently coerce failed or ambiguous values into successful results.

## Data handling and release

- Keep taxpayer workbooks, returns, identifiers, and case-specific amounts local. Never commit or upload them to a public repository, issue, pull request, deployment, or third-party service.
- Use synthetic fixtures for public tests and demos. Check archives and generated files as well as tracked files before publishing.
- Publish only material the project owner has rights to distribute. Link to official policy sources instead of copying policy PDFs unless redistribution rights are clear.
- Before creating a public repository, pull request, or deployment, confirm the repository, base branch, license, publication scope, and hosting target with the owner.
- Describe the prototype’s limitations and policy-validation date; do not present the tool as a substitute for professional tax advice or official tax-authority guidance.
