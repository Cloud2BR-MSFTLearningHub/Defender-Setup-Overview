---
name: defender-documentation-format
description: Format Defender Setup Overview guides, diagrams, Microsoft Learn screenshots, references, and final badges.
---

# Defender documentation format

Use this format for pages in the Defender Setup and Overview Hub.

## Page structure

- Begin with a clear H1 title.
- Place a `Last updated: 2026-12-06` line below the title.
- Use a collapsible `<details markdown>` references block near the top.
- Add a back-link to the documentation hub when appropriate.
- Explain purpose, prerequisites, setup, verification, operations, and business impact.
- Add at least one diagram or screenshot when the page explains architecture or a portal workflow.
- End with the repository badge HTML block.

## References format

```md
<details markdown>
<summary>References</summary>

- [Microsoft official title](https://learn.microsoft.com/)
- [Microsoft pricing or support resource](https://azure.microsoft.com/)

</details>
```

## Public Microsoft Learn images

- Store downloaded Microsoft Learn public images under `docs/images/learn-public/`.
- Preserve the original image alt text and add a source caption.
- Use a relative Markdown path in the source page.
- Do not describe public screenshots as privately captured evidence.
- Re-check public screenshots after major portal or documentation changes.

## Generated diagrams

- Store repository-created visuals under `docs/images/generated/`.
- Use `Atlanta, USA` or no location styling only when the repository owner requested it.
- Use neutral Microsoft-style blue, navy, green, and amber without real customer data.
- Name files descriptively and use relative Markdown paths.

## Required badge block

```md
<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-40-limegreen" alt="Total views">
  <p>Refresh Date: 2026-04-07</p>
</div>
<!-- END BADGE -->
```

Do not add a `Badge` heading. The badge block must be the final content on the page.
