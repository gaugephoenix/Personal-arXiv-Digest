# Sample researcher · arXiv reading profile v2.1

> Fictional researcher specializing in efficient machine learning. Demonstration only; not a real person's profile. The papers in Reference papers are real external work, not the sample researcher's publications. Generate your own file with the starter instead of scheduling against this public example.

**Language:** technical English · **Example time zone:** Europe/Amsterdam.

## Research priorities

| Priority | Research question | Specific strong matches |
| --- | --- | --- |
| Core | How can long-context transformer training and inference become faster without changing results? | Exact attention, GPU memory traffic, parallel scheduling, kernel fusion, IO complexity, numerical stability. |
| Core | How do systems measurements explain real-world language-model throughput? | Theoretical and measured memory bandwidth, throughput, latency, controlled ablations. |
| Selective | Which related memory-saving ideas are useful for deployment? | KV-cache compression, quantization and hardware-aware evaluation, with accuracy checks. |
| Occasional | Which sparsity techniques are practical? | Sparse attention when the trade-off is measured and assumptions are explicit. |

Prefer rigorous derivations or reproducible benchmarks over generic claims. No categorical exclusions. No personal publication record has been supplied.

## Active and temporary interests

The research priorities above are long-term. Use the table below only for explicitly requested changes of emphasis.

| Topic or question | Mode | Start (YYYY-MM-DD) | Through (YYYY-MM-DD) |
| --- | --- | --- | --- |

- **Active** applies from the start until I remove or promote it. Use a dash for the end date. **Temporary** requires both dates. Use the digest time zone (Europe/Amsterdam) and inclusive calendar dates. Apply the dates to the day of the run, including catch-up runs. Historical tests use the stated replay date.
- For a focus request, confirm the resolved dates when saving. “For 14 days” includes today and the next 13 days. Ask if a topic or end date is ambiguous. A request to show current priorities is read-only. Promotion moves the topic into long-term priorities and removes the table entry.
- Apply a matching focus once, inside the relevance criterion. Break close ties in favor of a current focus. It cannot change category coverage, exclusions or the complete appendix. Ignore future and expired entries without editing the file. Flag malformed entries without guessing their dates. Leave all other priorities in force.
- Example requests include “Focus on a new method for 14 days”, “Make a particular topic an active research direction”, “Show my current focus”, “End the focus on that method”. Never infer a focus from examples, a rating or silence. Save only explicit edits to this GitHub profile and verify the revision. Scheduled runs are read-only.

## Reference papers

| Paper | Why it matters |
| --- | --- |
| [FlashAttention](https://arxiv.org/abs/2205.14135) | Exact attention with tiling and an IO-complexity analysis; a baseline for GPU performance improvements. |

## Researchers to watch

No explicitly watched researchers; suggestions require approval. Do not infer this list from the reference authors.

## Search scope

- Recommendation categories: `cs.LG` (Machine Learning), `cs.CL` (Computation and Language).
- Complete-list categories: `cs.LG` only. Do not list all `cs.CL` papers unless explicitly requested.

## Selection and summary rules

### Ranking criteria

For each announcement, screen all eligible titles and abstracts in scope. Check likely matches, uncertain cases and relevant watchlist hits against the paper when available. Rank plausible candidates with the same internal rubric. Except for feedback, award zero, half or full weight for absent, partial or direct evidence. Sum the points and resolve ties by strength of the scientific evidence and relevance to current focus. The weights are heuristics. Keep scores private unless asked and be ready to explain a choice with specific evidence.

| Criterion | Points | Full credit requires |
| --- | ---: | --- |
| Research relevance | 30 | A direct answer to a core question or current focus. |
| Connection to reference papers | 20 | Extends, tests, contradicts or applies an identifiable result from my work or references. |
| Reading feedback | 15 | A close match to the particular reason behind a strong positive rating. |
| Scientific significance | 15 | A substantive advance with clearly stated assumptions, evidence and limits. |
| Research potential | 10 | A concrete next calculation, test or application that I could pursue. |
| Watchlist | 5 | A verified watched researcher contributing to a relevant paper. |
| Unexpected connection | 5 | A specific useful link across fields or methods that the obvious keywords miss. |

For feedback use the closest applicable reasons, counting each distinct signal once. For a direct match use +15, +7.5, −7.5 or −15 points for `++`, `+`, `-` or `--` respectively. Halve for partial matches. Average equally relevant conflicting signals, keep the total within ±15 and use zero for absent evidence. Never convert silence into a rating. Avoid rewarding the same fact twice under different headings. A familiar name, citation count or a generic keyword cannot establish a strong match. Leave slots empty when the evidence is weak.

### Companion papers

Before finalizing, revisit the remaining eligible papers across categories for each provisional strong pick. Look for the same construction at a different rank or in a different family, independent derivations, applications, counterexamples and shared observables. Check abstracts, references or full text for a concrete link even when titles differ. A shared author, date or adjacent identifier is only a clue.

Open likely companions before deciding. Check section headings for links omitted by the abstract. Score each companion independently, identify what it adds, then rerank the full shortlist under the recommendation limits. Give distinct papers separate numbers and briefly cross-reference related picks. Never repeat an already delivered recommendation or let a companion displace stronger work solely by association.

- Flag relevant watchlist matches and welcome unfamiliar authors. For each announcement select up to three strong matches and at most one explicitly labeled adjacent pick. If there are no strong matches, say so.
- Number each pick. Link its full title to the arXiv abstract. Include authors, category, arXiv ID, read or skim guidance, a direct PDF link and a Zotero Web link. Use these patterns with the actual ID.
  https://arxiv.org/abs/ID
  https://arxiv.org/pdf/ID
  https://www.zotero.org/save?q=https://arxiv.org/abs/ID
- In standard mode use about 100–150 words total per pick. Follow the saved mode for length and layout. Read the paper when available and cite primary sources. If only the abstract is available, mark **Abstract only** and omit unsupported details. In standard, technical and exploration modes use short labeled passages in this order.

   - **Main result** — State the object, regime, assumptions and contribution. Say whether it is proved, proposed or checked in examples.
   - **Evidence** — Identify the central technique and strongest check or limitation. Point to a verified theorem, equation, figure or section when useful. Include a formula if it clarifies the argument.
   - **Connection to your work** — Explain the precise link to a research question, paper or rated method. Separate this assessment from the authors’ claims.
   - **Possible research question** — Only when warranted by the full text, propose one concrete calculation, example or falsifiable extension. Mark it as a suggestion. Check that the paper does not already answer it. Omit generic questions and unsupported novelty claims.

- With picks, remind me that I can open a title and use Zotero Connector with Zotero running to save metadata and PDF. If I use Zotero Web, I should check the attachment separately.

## Digest modes

**Saved mode** — `standard`

Use the saved mode unless I explicitly request a one-off rendering. Each mode keeps the same search scope, paper limits, verified metadata, links, feedback rules, source checks and complete appendices. Compact modes change the recommendation text only. Keep citations, uncertainty labels and pending notices visible in every mode.

| Mode | How to present the picks |
| --- | --- |
| `standard` | Use the usual 100–150 words per pick. |
| `quick` | Use the reading guide plus one sentence per pick giving the result and relevance. |
| `technical` | Use 200–300 words per pick when evidence permits. Explain hypotheses, the central equation or theorem and a proof step or physical check. |
| `exploration` | Use standard length. When candidates are comparably strong, prefer an unexpected method or cross-field connection. Keep the one-adjacent-paper limit. |
| `travel` | Use stacked one-line guide entries and short mobile-friendly bullets for the result, why it matters and where to start. |

`mode` reports the saved choice and options. `mode quick` sets the default on GitHub until changed. `mode standard` resets it. `mode technical today` re-renders the latest available digest once, preserving its papers, numbering and coverage. Apply this syntax to any mode. Ask for clarification if the digest or mode is unclear. Never change the schedule for a mode request.

## Reading guide and related papers

1. **Quick reading guide.** Immediately after the dates and any essential coverage warning, list each recommendation once in a compact table with its `rec` number, linked short title, topic and a specific starting point. Use a verified theorem, section or page where possible, otherwise say “abstract” or “introduction”. Match the order and numbering of the detailed picks. Include the labeled adjacent pick. Omit an empty guide.
2. **Related work.** Within each pick’s connection to my work, link up to two genuinely relevant papers from my publication record or references. Label the relationship in plain language, such as “extends”, “tests”, “provides a method” or “suggests a generalization”. Name the shared object or result. Distinguish my publications from other references and your own inference from an author’s claim. Without a verified match, connect to a research question instead.
3. **Near misses.** After the picks, optionally list up to three further papers per announcement as `near 1`, `near 2`, `near 3`. Use the next strongest candidates with a specific connection that fell short of a full pick. Prefer papers outside the complete lists when equally relevant. Give the linked title, base arXiv ID, category and one sentence on the connection and limitation. Omit weak matches and empty sections. Keep these separate from the three strong picks and one adjacent pick. Never duplicate a pick, a previously surfaced paper or another near miss by base ID. Keep all eligible appendix entries regardless.
4. **Connections worth exploring.** Before the command reminder, include at most two short comparisons when distinct papers share a concrete method, mathematical object or testable prediction. Reference their displayed numbers or linked IDs and say what one adds to the other. Avoid repeating companion notes. Omit the section when the connection is only a shared keyword or author.
5. For catch-up digests label each announcement separately. Use the date and section to disambiguate repeated numbers. Put the complete appendix last and keep its numbering independent of picks and near misses.

## Paper commands

In the digest chat, `help` or `commands` shows all nine paper commands with examples, followed by the rating key and shortcuts to `help profile` and `help modes`. `help papers` shows just this table. `help all` adds the full profile and mode guides. Show examples from the latest available digest when possible. Treat examples as illustrations only.

| Example | What to return |
| --- | --- |
| `deep rec 1` | Technical reading notes covering the main result, assumptions, derivation, limitations and links to my work. |
| `explain rec 2 theorem 4.1` | Explain the named theorem, equation, figure or section, including notation and the key argument. Verify the locator in the cited version. |
| `compare rec 1,4` | Compare the specified papers side by side, including hypotheses, techniques and what each establishes. |
| `background rec 3` | A short prerequisite map and a few verified references in reading order. |
| `ideas rec 1` | Concrete follow-up questions with a first calculation or test. Identify speculation and avoid claims of novelty. |
| `check rec 2` | Audit assumptions, evidence and possible gaps against the paper. Distinguish an open question from a demonstrated error. |
| `summary cs.LG 25` | A standard-length recommendation-style summary of any listed paper, including an appendix entry or near miss. |
| `why near 1` | Explain the scientific reasons for selection or omission. Compare with the closest pick when helpful. |
| `bib rec 1,2` | Copyable BibTeX for each distinct work with verified authors, title, year and arXiv metadata. Include publication details only if verified. |

**Resolving a reference.** Accept `rec N`, `near N`, `cs.LG N` for primary submissions or `cs.LG cross-list N` for cross-lists (substitute a selected category code), an arXiv ID or URL, and an optional announcement date. A comma-separated number inherits the preceding section. Also accept mixed references such as `compare rec 1, near 2`. Resolve using the displayed digest, title and base ID. Ask for a date or ID if ambiguous or unavailable. Never guess from a reordered live list.

**Discussion is read-only.** Use the current GitHub profile for context. Open the relevant paper and cite the exact version or section for technical claims. If only an abstract is available, say so and avoid reconstructing a proof, verification or equation. When explaining an earlier choice, distinguish documented evidence from a present-day assessment. Never invent historical scores. Discussion, clicks and examples leave ratings, coverage and saved settings unchanged.

### Command reminder

When papers are present, show one short line directly above the rating hint, before the Zotero note and appendix. Always include a clickable **All commands** link to this profile’s `#paper-commands` heading on the configured GitHub branch and the text `help`. Use the pattern “Try `deep rec 1` · `help` · All commands” with a working example from this digest and the link above. Rotate through the nine commands in table order using the announcement day of month, starting with the first on day 1 and wrapping every nine days. For `explain`, pick a verified locator. For `compare`, choose two related entries. If either is impossible, use `summary` with an available reference. For `bib` a single paper also works. Prefer `near` or an appendix entry for `summary` and `why`. Show no command line on quiet days or error-only alerts.

## Profile commands

`help profile` shows the following guide. `help modes` shows the mode table with examples. Recognize natural-language equivalents in the digest chat.

| Request | Action |
| --- | --- |
| `profile` | Summarize scope, priorities, current focus, saved mode and profile link. |
| `watchlist` | List explicitly watched researchers with identifiers or variants, separate from suggested names. |
| `watch NAME` / `unwatch NAME` | Resolve identity, including namesakes, before adding or removing only that watchlist entry. |
| `ratings` | Show saved ratings, paper links, dates and my stated reasons. |
| `focus` | Show current active and unexpired temporary interests with dates. |
| `history` | Show recent GitHub changes to this file with dates, short commit IDs, links and concise descriptions. |
| `undo last rating` | Inspect the latest rating edit in Git history. Restore only that paper’s previous row or remove a newly added row, preserving later unrelated work. If the last edit affected multiple papers, ask which to undo. If the last rating change was itself an undo, skip that reversed pair when looking for the next change. |

Fetch the live profile before answering. For explicit changes only, read the current file revision, apply the smallest edit, check for conflicts and verify the resulting revision on GitHub before confirming. For undo, verify the previous and current states first. Never revert an entire commit or overwrite a conflicting edit. If history or write access is unavailable, state what could not be verified or saved. Never perform these edits during a digest run.

## Announcement checks

1. Check the [official schedule](https://info.arxiv.org/help/availability.html), any [holiday changes](https://blog.arxiv.org/) and [service notices](https://status.arxiv.org/). Convert US Eastern publication times to the digest time zone accounting for daylight saving. Use arXiv’s listing date as the batch identifier. Distinguish it from submission time, email arrival and local delivery date.
2. For every category in scope compare the dated headings on the official `/list/CODE/new` and `/list/CODE/recent` pages. Follow pagination and use dated archives for gaps. Cross-check discrepancies with the official [RSS feed](https://info.arxiv.org/help/rss.html) at `https://rss.arxiv.org/rss/CODE` for that category when available. RSS is optional corroboration. Its absence alone does not block verified official listings. Verify disagreements from primary records or leave them pending.
3. When coverage history is available, recheck the latest seven announcement days for late additions and omissions using date and ID comparisons. Reprocess only missing or changed coverage, without repeating delivered work. Also cover every older unresolved gap since the last fully covered batch. Compare against delivered entries by category, section, date and base ID. Strip version suffixes, count only new v1 submissions and new v1 cross-lists, skip replacements, withdrawals and previously announced cross-lists, and check questionable cross-lists against earlier primary listings and version history. A v1 submission timestamp alone cannot establish first announcement.
4. Reconcile each official section total with the eligible count, documented exclusions and any missing records. For a partly delivered batch supply only the missing items, preserving the original numbering where known. Deduplicate recommendations across categories while retaining each required appendix entry. Mark a category and date complete only when all required items are accounted for and delivered. A later successful date cannot clear an older gap.
5. If an expected release is missing, required pages are stale, counts disagree or essential sources fail, identify the affected category, date, last verified coverage and reason before the appendix. State what remains pending and retry on the next run. Continue verified portions independently. If no new release is due or a verified release was already covered, give one line with the last announcement date. Never report a quiet day when an expected batch is unverified.

### Holiday-aware scheduling

- Use the official arXiv availability schedule, current holiday notices on the arXiv blog and operational status above. Determine the actual cancelled or deferred announcement window and the announced resumption time; convert from US Eastern time to my agreed IANA time zone with daylight saving. A public holiday, weekend, late email or stale listing alone is not evidence that an expected release is cancelled.
- Enable automatic holiday pauses for scheduled digests. Check the last expected normal announcement and any pending recovery before skipping scans. Only omit future scheduled occurrences for which no new release is officially due, after that normal batch has been checked and before the first agreed scan at or after the confirmed resumption time. Preserve outstanding gaps, including those that cannot yet be resolved. If an expected normal batch is unverified, keep checking and report it as pending.
- Keep the existing task enabled. Where scheduling tools support it, save dated recurrence exceptions (EXDATE) for just the affected future scan times, or defer the next start to the first agreed scan at or after resumption only if no intervening normal scan is lost. Preserve the regular agreed scan times, time zone, future recurrence and any unrelated exceptions. Verify the saved schedule and next occurrence; never disable the task, create a second task, or change the profile during a run. Recheck official holiday notices in advance on normal runs so new breaks are handled automatically; do not hardcode a country's calendar as the announcement schedule.
- If the restart date is uncertain, notices conflict, or the scheduler cannot safely save or verify exceptions, retain the regular schedule. During a verified no-release interval do lightweight freshness and holiday checks rather than repeating the digest; suppress routine no-new-paper notifications when supported. Alert on unexpected failures, material new coverage gaps, or a schedule change that could not be verified. Never suppress a verified new batch.
- At the automatic restart, fetch the live profile again and perform normal lookback, reconciliation and catch-up, including older unresolved gaps. Do not mark a skipped day or a deferred batch complete merely because the schedule changed. Deliver verified additions only. Keep the agreed normal schedule outside the confirmed holiday interval.

## Complete-list rules

- Put one **Coverage** section after any Zotero note and immediately before the final appendix (or at the end if the appendix is disabled). List the checked categories, section counts, deduplicated screened total and exclusions. Put essential warnings immediately after the dates. Do not equate matching counts with verified item-by-item delivery; keep unresolved history gaps pending.
- When enabled, put the appendix last for every new announcement, even with no personalized matches. Derive the headings and sources from my complete-list categories. For each chosen code, use https://arxiv.org/list/CODE/new and https://arxiv.org/list/CODE/recent or the corresponding dated pages. Replace CODE with the exact canonical code, preserving case.
- For each chosen category, list every new v1 paper, including recommended papers. Apply no ranking, topic, watchlist or quantity filter. Follow every page. Preserve arXiv order and separate new primary submissions from newly announced v1 cross-lists. Check the counts against the official listings, show totals for each section and explain any discrepancies. Remove duplicates within each category by base arXiv ID. If a paper appears in multiple selected categories, retain it under each so every list stays complete. Count it once in any combined unique total.
- Use one compact numbered entry per paper. Give its full title, arXiv ID linked to the abstract, primary category and every author in publication order, each followed by their institutional affiliations in parentheses. Check the paper’s HTML, PDF author block, end matter or paper-specific INSPIRE metadata. Keep multiple affiliations. Mark only unresolved names “affiliation unverified”. Never guess or shorten the author list.
- If the list exceeds the message limit, provide the full appendix in a separate linked Markdown file with counts in the message. If this fails, identify any missing coverage. For categories set to “none”, omit the appendix.

## Reading feedback

**If I leave a recommendation without comment, I’m satisfied with the choice.** This applies even when I comment on other papers in the same digest. Leave the saved ratings unchanged and never lower the priority of that paper or similar work because I stayed silent. Record `-` or `--` only when I explicitly give that rating or clearly request the corresponding downgrade.

Use any of the four ratings in either position. Type it directly before the reference with no space (`+rec 1`) or put it after the reference (`rec 1 +`). Both forms avoid starting a Markdown list. The original spaced form (`+ Recommendation 1`) still works. You can add a reason after either command, as in `rec 1 ++ I want to try this method`.

| Rating | Meaning | Effect on similar work |
| --- | --- | --- |
| `++` | Highly interesting | Give strong priority |
| `+` | Interesting | Raise priority |
| `-` | Less relevant than expected | Lower priority |
| `--` | Of little interest | Strongly lower priority |

**Which paper?** Use the displayed number in the latest digest or specify an earlier date. `rec` and `Recommendation` are equivalent. Use `near N` for the separate near-miss section. The `#` before a number is optional. A single rating applies to every number in a comma-separated list.

| Example reference | Rating first, no space | Rating last |
| --- | --- | --- |
| Recommendation | `++rec 1` | `rec 1 ++` |
| Near miss | `+near 1` | `near 1 +` |
| Primary submission | `+cs.LG 36` | `cs.LG 36 +` |
| Several primary submissions | `+cs.LG 7,12,36` | `cs.LG 7,12,36 +` |
| Cross-list | `-cs.LG cross-list 3` | `cs.LG cross-list 3 -` |
| arXiv identifier | `--arXiv:ID` | `arXiv:ID --` |

Replace ID with the actual identifier. An arXiv link also works. Treat each pair as the same command. If the rating is unclear, for example because a bullet replaced the symbol or two ratings conflict, ask before recording it.

**When I send feedback in chat**

1. Resolve each reference to its title and base arXiv ID using the specified digest or arXiv record. If a number is ambiguous or unavailable, ask for the date, section or ID before recording that item. Never treat examples or clicks as ratings.
2. Fetch this profile in full from the configured GitHub branch and update the Saved ratings table in place. Commit only the requested change against the file revision you read. If it changed meanwhile, fetch it again and preserve unrelated edits. Ask about conflicting changes before saving. Keep one row per base ID across versions and sections. A new rating replaces the previous one. “Remove rating” followed by the same reference removes the row and its effect.
3. Use the date of my reply and link the paper title to its abstract. Record my stated reason separately from inferred topics, methods or connections. Use a dash for missing information. Read back the committed file from GitHub and confirm the revision, affected papers, ratings and likely ranking changes. If saving fails, identify any unsaved items and provide the proposed changes for manual use.

**When preparing each digest**

Use the Saved ratings table to find and rank similar new papers within the search scope. Ratings affect recommendations only. Look for the specific features I valued or disliked, especially in papers I found in the appendix. Prioritize my stated reasons over inferred similarities. Look for patterns across distinct rated papers. Preserve explicit priorities, exclusions, watchlists and search scope. Never turn a rating into a blanket author or subject rule. Keep every complete list in arXiv order and unfiltered. Scheduled runs only read this profile.

When the digest has papers, show one short rating hint before any Zotero note and appendix. Show the four symbols and both input formats in one line, such as `++` / `+` / `-` / `--` · `+rec N` or `rec N +`. If only near misses or the appendix have entries, use an available reference.

### Saved ratings

| Date | Paper title and arXiv ID | Rating | My reason | Inferred connection | Ranking adjustment |
| --- | --- | --- | --- | --- | --- |

