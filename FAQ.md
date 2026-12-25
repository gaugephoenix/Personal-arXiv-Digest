# Frequently asked questions

## Is this an app or a Python program?

No. It is a reusable prompt and Markdown profile convention. The assistant does the retrieval, ranking, reading and scheduling using available tools. There is no separate hosted crawler or automatic Zotero integration. See the [starter](arXiv-digest-starter.md).

## Do I need GitHub or a paid AI plan?

For the guided persistent workflow, use a GitHub account and a private repository authorized to the assistant. The exact ChatGPT features available depend on your plan, workspace and product surface. Check [GitHub access](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) and [Tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt). A manual run can work even if scheduled execution cannot read the repository.

## My assistant cannot access or write my private repository. What should I do?

1. Check that the connected GitHub account owns or can access your repository and the app was granted access to that specific repository.
2. Check the branch, exact case-sensitive profile path and extension. Request a full file read and confirm the file SHA.
3. If writes are not supported, create or edit the profile manually on GitHub, then request verification against that exact branch. Do not paste passwords, API keys or access tokens into chat.
4. If scheduled reads fail, use a manual digest or a platform with durable private file access. Do not switch silently to a stale Local or Library copy. Do not make your private profile public as a workaround.

## Can I choose my own classifiers or skip the appendix?

Yes. Choose personalized recommendation categories and complete-list categories independently. Use [arXiv category codes](https://arxiv.org/category_taxonomy); a field can span more than one code. Choose "none" for the appendix if you only want recommendations. Adjust your private profile to change categories, not the task prompt.

## Why is my digest late or missing this morning?

Check the dated headings on the official arXiv new and recent listings, [availability schedule](https://info.arxiv.org/help/availability.html), [blog](https://blog.arxiv.org/) and [operational status](https://status.arxiv.org/). The scheduled release, email receipt and local date can differ. The US Eastern time offset changes seasonally. Choose a delivery time with a buffer; add a second check if releases arrive late. Treat an unverified expected batch as pending, not empty. RSS is optional corroboration, not a replacement for reconciliation.

## Does the digest automatically pause during arXiv holidays?

Yes, when the schedule change is supported and verifiable. The task checks the [official arXiv schedule](https://info.arxiv.org/help/availability.html), [holiday announcements](https://blog.arxiv.org/) and [service status](https://status.arxiv.org/). It keeps the last expected normal scan, skips only confirmed no-release scan times and resumes at the first agreed scan at or after the published restart time in your time zone. The task remains enabled, with dated schedule exceptions or a safely deferred start rather than a separate restart task. Unexpected delays or unresolved expected batches are not treated as holidays.

If the restart time is unclear or the platform cannot reliably edit its own schedule, it retains lightweight checks and suppresses routine no-new-paper notifications during the confirmed break where supported. It still reports verified additions, failures and material coverage gaps. On resumption it catches up all missed announcements and unresolved gaps. Existing users can copy the updated Holiday-aware scheduling subsection from the starter into their private profile and ask the assistant to update the existing task using the starter's operational instructions. No manual restart should be necessary when scheduling is supported.

## Will I get duplicates if I run the task twice a day?

The prompt instructs deduplication by base arXiv ID and coverage tracking by announcement date, category and section. This requires access to prior delivered entries. If history or archive details cannot be retrieved, exact no-repeat and catch-up guarantees are not possible. It must report the gap rather than guess or silently mark it complete. Keep the two checks in the same digest thread when the platform supports this; no separate task per category is needed.

## What does a rating change?

A `++`, `+`, `-` or `--` rating changes the ranking of future similar papers. For example, `+rec 1` and `rec 1 +` are equivalent. A reason is optional. Only explicit ratings are saved; silence is not a downgrade. One row per base arXiv ID is retained, and a new rating replaces the prior one. Use `Remove rating arXiv:ID` to remove it. Ratings do not filter the complete appendix. Verify the commit confirmation after a requested change.

## Can I use another AI model?

The research profile, ranking rubric, selected categories and paper-command conventions are provider-independent text. The starter's GitHub tool name, branch verification and task scheduling steps target ChatGPT. For other assistants, adapt the operational steps to their supported tools; require fresh full reads of the same private profile, trusted web access, a scheduler and reliable coverage history. There is no tested or bundled implementation for other platforms. Manual review remains possible without scheduling, provided a verified current profile and sources are accessible. Never treat an old snapshot as the live profile.

## How do I save a paper in Zotero?

Open its abstract or PDF in a browser with the [Zotero Connector](https://www.zotero.org/download/) installed and Zotero running. Click the connector and verify that the metadata and PDF attachment are present. The Zotero Web link is a convenience for manual saving; it does not guarantee a PDF attachment. The task never automatically opens save links or imports records.

## Why are some affiliations or technical details absent?

Affiliations must come from the particular paper's PDF/HTML author block or another paper-specific record; current institutional positions are not acceptable substitutes. "Affiliation unverified" is intentional. If only an abstract is available, the digest labels it and does not invent a proof or theorem reference. Large appendices can hit message limits; the task should disclose incomplete output and leave it pending if it cannot provide the full list.

## Can I contribute or publish my own version?

Yes, subject to the [license](LICENSE). Share the generic starter, not your personal GitHub profile or schedule containing private repository details. Submit a redacted issue with reproducible steps, model/platform, categories, announcement date and actual versus expected output.
