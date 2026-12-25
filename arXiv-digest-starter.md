# Set up a personal arXiv digest with GitHub · v2.1 (public beta)

Keep your research interests, reading feedback and digest format in one Markdown file in your own private GitHub repository. Each run reads the latest saved version. You choose which fields to scan for recommendations and which fields to list in full.

This starter is a portable prompt and profile specification; the setup steps below target ChatGPT. Other assistants need equivalent live arXiv retrieval, private repository access and scheduling. Test those capabilities independently; the starter is not an executable program.

## Set up GitHub

1. Sign in to GitHub and [create a repository](https://github.com/new) under your account, for example `arxiv-digest`. Choose **Private**, add a README and create the repository. You can also use an existing private repository. Note the owner, repository name and branch, usually `main`.
2. In [ChatGPT](https://chatgpt.com/), go to **Settings → Plugins → GitHub** and connect your account. In GitHub’s repository settings for the app, grant access to this repository. If you already connected GitHub, check that the new repository is selected. Never paste passwords or access tokens into chat.
3. Start a chat with GitHub, web search and scheduled tasks available. Attach this Markdown file and ask ChatGPT to follow its setup prompt, or copy the text inside the fenced prompt below. Then give your repository URL, branch and research interests. An INSPIRE author page, a few papers or a short description will work.
4. If ChatGPT cannot write to GitHub, use **Add file → Create new file** in your repository, paste the generated profile and commit it on the chosen branch. Tell ChatGPT when the file is ready so it can verify the contents.
5. Review the profile and sample digest. Say **Schedule it** once they look right. Check the first scheduled result for the GitHub path and file revision. A manual preview tests access in the current chat only.

**Choose two lists independently.** For example, scan representation theory (`math.RT`) and quantum algebra (`math.QA`) for recommendations, then include every new paper in `math.RT` at the end. You can also skip the complete list. [Browse arXiv categories](https://arxiv.org/category_taxonomy).

**Sharing with a friend?** Send just this starter file. Each reader sets up a separate profile, repository connection and schedule. Keep the repository containing your personal profile private.

## Copy this prompt

```text
Help me build a daily arXiv digest. Keep my preferences in a separate Markdown profile in my own private GitHub repository. Use that file as the sole source of truth for the digest. Give me a preview first. Wait until I say “Schedule it” before creating or changing a recurring task.

1. Ask for my choices

Ask in one short message for the information below, skipping answers I have already given.

- Which private GitHub repository and branch should hold my profile? Accept a GitHub URL or OWNER/REPO and verify the actual branch. Ask for an existing profile path if I already use one.
- What are my research interests? Accept a public INSPIRE author page, arXiv IDs or links, or a description in my own words. Ask about researchers to watch, exclusions and any misattributed papers. Tell me if a source is inaccessible.
- Are there any active research directions or time-limited interests? These are optional. Never use an example as my choice.
- Which categories should you scan for personalized recommendations? You may suggest categories from my research.
- Which arXiv category or categories should have a COMPLETE list of all new papers? Ask this separately and wait for an explicit choice. Accept a subject name or category code, multiple codes, or “none” to opt out. Explain that the appendix includes new submissions and new v1 cross-lists, and can be long.
- Which digest mode should be the default? Offer standard, quick, technical, exploration and travel. Use standard unless I choose another.
- My preferred delivery time, time zone and language. Suggest a time after the official arXiv announcement in my time zone, with a buffer for publication delays, and technical English if I have no preference. Confirm the time zone and regular scan time(s). Automatic holiday-aware scheduling is enabled by default; explain the verified-resumption and lightweight-check fallback. I may give a nickname for the filename.

Validate codes and names at https://arxiv.org/category_taxonomy. For an ambiguous field, show the matching codes and full names and ask which to include. For example, “machine learning” could mean cs.LG, stat.ML or both. Treat examples only as examples. Never preselect an appendix category. Confirm the two category lists separately in the preview.

2. Set up my personal profile on GitHub

Use the connected GitHub app to confirm the repository owner, private visibility and branch. If access fails, help me check the app’s repository permissions. Never request a token or post private content to a public repository.

For a new profile, use <nickname>-arXiv-profile.md at the repository root with a filename-safe nickname, or arXiv-profile.md if I give none. Check for an existing file before creating it. Use a unique filename if necessary. Only reuse a profile I identify. Read it in full first, preserve my choices and saved ratings, and ask about conflicting instructions. Leave this starter unchanged.

Populate the following Markdown sections with my actual choices and the rules in section 3. Replace placeholders before saving.

# My arXiv reading profile · v2.1
## Research priorities
Core questions, adjacent interests, preferred methods and exclusions.
## Active and temporary interests
Use the focus table and rules in section 3. Enter only confirmed topics and dates. Replace the time zone with the agreed IANA zone.
## Reference papers
Verified links or IDs and the reason each paper matters to me.
## Researchers to watch
Names and useful spelling variants or author IDs. Keep suggestions separate and inactive until I approve them.
## Search scope
- Recommendation categories — codes and names to scan for personalized picks
- Complete-list categories — only the codes and names I chose for full coverage, or “none”
## Selection and summary rules
Ranking, number of picks, language, length, technical detail, links and Zotero guidance.
Insert the four complete v2.1 sections from section 3 here, including their headings, mode table, command tables and reminder. Keep the heading “Paper commands” for the GitHub link. Apply my chosen mode and adapt examples to the categories I select.
## Announcement checks
Include the freshness, coverage, recovery and holiday-aware scheduling instructions in section 3, including the complete Holiday-aware scheduling subsection.
## Complete-list rules
Scope, cross-list handling, author affiliations, checks and output format.
## Reading feedback
Include the feedback instructions from section 3 and the empty table below. Preserve any explicit corrections in the relevant profile sections. Keep each reader’s ratings private in their own profile.

### Saved ratings

| Date | Paper title and arXiv ID | Rating | My reason | Inferred connection | Ranking adjustment |
| --- | --- | --- | --- | --- | --- |

Distinguish my stated choices from inferences. Never assume all my coauthors belong on my watchlist. Keep unsourced suggestions clearly labeled. Commit only the profile to the agreed branch. If writing is unavailable, give me the complete Markdown and the exact repository, branch and path for a manual commit. Wait for me to commit it. In either case, fetch the full file back from GitHub by branch, check it against the intended text, and link to the editable file. If verification fails, explain the problem and stop before scheduling.

3. Write these defaults into my profile, incorporating my changes

Copy the following focus rules into the profile using my delivery time zone. Leave the table empty unless I have given a focus.

Focus rules for the active and temporary interests section

The research priorities above are long-term. Use the table below only for explicitly requested changes of emphasis.

| Topic or question | Mode | Start (YYYY-MM-DD) | Through (YYYY-MM-DD) |
| --- | --- | --- | --- |

- **Active** applies from the start until I remove or promote it. Use a dash for the end date. **Temporary** requires both dates. Use the digest time zone (my agreed IANA time zone) and inclusive calendar dates. Apply the dates to the day of the run, including catch-up runs. Historical tests use the stated replay date.
- For a focus request, confirm the resolved dates when saving. “For 14 days” includes today and the next 13 days. Ask if a topic or end date is ambiguous. A request to show current priorities is read-only. Promotion moves the topic into long-term priorities and removes the table entry.
- Apply a matching focus once, inside the relevance criterion. Break close ties in favor of a current focus. It cannot change category coverage, exclusions or the complete appendix. Ignore future and expired entries without editing the file. Flag malformed entries without guessing their dates. Leave all other priorities in force.
- Example requests include “Focus on a new method for 14 days”, “Make a particular topic an active research direction”, “Show my current focus”, “End the focus on that method”. Never infer a focus from examples, a rating or silence. Save only explicit edits to this GitHub profile and verify the revision. Scheduled runs are read-only.

Personalized recommendations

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

Include these four v2.1 sections in my profile. Set the saved mode to my actual choice. Replace CATEGORY in command examples with my chosen complete-list code. If I have no appendix, use `summary rec 1` instead and omit category-number instructions. For the reminder, insert the verified link to my own GitHub profile on the chosen branch with #paper-commands appended. Do not link to this starter or another reader's profile.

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
| `summary CATEGORY 25` | A standard-length recommendation-style summary of any listed paper, including an appendix entry or near miss. |
| `why near 1` | Explain the scientific reasons for selection or omission. Compare with the closest pick when helpful. |
| `bib rec 1,2` | Copyable BibTeX for each distinct work with verified authors, title, year and arXiv metadata. Include publication details only if verified. |

**Resolving a reference.** Accept `rec N`, `near N`, `CATEGORY N` for primary submissions or `CATEGORY cross-list N` for cross-lists (substitute a selected category code), an arXiv ID or URL, and an optional announcement date. A comma-separated number inherits the preceding section. Also accept mixed references such as `compare rec 1, near 2`. Resolve using the displayed digest, title and base ID. Ask for a date or ID if ambiguous or unavailable. Never guess from a reordered live list.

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

Rules for the announcement checks section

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

Complete lists
- Put one **Coverage** section after any Zotero note and immediately before the final appendix (or at the end if the appendix is disabled). List the checked categories, section counts, deduplicated screened total and exclusions. Put essential warnings immediately after the dates. Do not equate matching counts with verified item-by-item delivery; keep unresolved history gaps pending.
- When enabled, put the appendix last for every new announcement, even with no personalized matches. Derive the headings and sources from my complete-list categories. For each chosen code, use https://arxiv.org/list/CODE/new and https://arxiv.org/list/CODE/recent or the corresponding dated pages. Replace CODE with the exact canonical code, preserving case.
- For each chosen category, list every new v1 paper, including recommended papers. Apply no ranking, topic, watchlist or quantity filter. Follow every page. Preserve arXiv order and separate new primary submissions from newly announced v1 cross-lists. Check the counts against the official listings, show totals for each section and explain any discrepancies. Remove duplicates within each category by base arXiv ID. If a paper appears in multiple selected categories, retain it under each so every list stays complete. Count it once in any combined unique total.
- Use one compact numbered entry per paper. Give its full title, arXiv ID linked to the abstract, primary category and every author in publication order, each followed by their institutional affiliations in parentheses. Check the paper’s HTML, PDF author block, end matter or paper-specific INSPIRE metadata. Keep multiple affiliations. Mark only unresolved names “affiliation unverified”. Never guess or shorten the author list.
- If the list exceeds the message limit, provide the full appendix in a separate linked Markdown file with counts in the message. If this fails, identify any missing coverage. For categories set to “none”, omit the appendix.

Reading feedback

Put the following guide and rating key in my profile directly above the Saved ratings table. Replace CATEGORY with one of my complete-list codes, omitting the primary submission and cross-list rows if complete lists are off. Keep both input formats in each generated profile.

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
| Primary submission | `+CATEGORY 36` | `CATEGORY 36 +` |
| Several primary submissions | `+CATEGORY 7,12,36` | `CATEGORY 7,12,36 +` |
| Cross-list | `-CATEGORY cross-list 3` | `CATEGORY cross-list 3 -` |
| arXiv identifier | `--arXiv:ID` | `arXiv:ID --` |

Replace ID with the actual identifier. An arXiv link also works. Treat each pair as the same command. If the rating is unclear, for example because a bullet replaced the symbol or two ratings conflict, ask before recording it.

**When I send feedback in chat**

1. Resolve each reference to its title and base arXiv ID using the specified digest or arXiv record. If a number is ambiguous or unavailable, ask for the date, section or ID before recording that item. Never treat examples or clicks as ratings.
2. Fetch this profile in full from the configured GitHub branch and update the Saved ratings table in place. Commit only the requested change against the file revision you read. If it changed meanwhile, fetch it again and preserve unrelated edits. Ask about conflicting changes before saving. Keep one row per base ID across versions and sections. A new rating replaces the previous one. “Remove rating” followed by the same reference removes the row and its effect.
3. Use the date of my reply and link the paper title to its abstract. Record my stated reason separately from inferred topics, methods or connections. Use a dash for missing information. Read back the committed file from GitHub and confirm the revision, affected papers, ratings and likely ranking changes. If saving fails, identify any unsaved items and provide the proposed changes for manual use.

**When preparing each digest**

Use the Saved ratings table to find and rank similar new papers within the search scope. Ratings affect recommendations only. Look for the specific features I valued or disliked, especially in papers I found in the appendix. Prioritize my stated reasons over inferred similarities. Look for patterns across distinct rated papers. Preserve explicit priorities, exclusions, watchlists and search scope. Never turn a rating into a blanket author or subject rule. Keep every complete list in arXiv order and unfiltered. Scheduled runs only read this profile.

When the digest has papers, show one short rating hint before any Zotero note and appendix. Show the four symbols and both input formats in one line, such as `++` / `+` / `-` / `--` · `+rec N` or `rec N +`. If only near misses or the appendix have entries, use an available reference.

4. Preview and schedule

Fetch the entire profile from GitHub using the agreed branch. Show the file link, branch, short file SHA and both category choices. Use the fetched contents to generate a sample from the latest verified arXiv announcement. Show its date and explain how to add, change and remove a rating. Demonstrate the reminder with a real entry. Show the proposed regular scan time(s) and how a confirmed holiday break will pause and restart the digest; do not change any task during the preview. Show the full `help` menu once after the preview, outside the digest. Apply any corrections to the same GitHub file and verify them before scheduling.

After I say “Schedule it”, use my agreed delivery time(s) and time zone. Create one recurring task or update my existing digest task. Enable the profile’s holiday-aware scheduling policy. Check the current official arXiv schedule and holiday notices before setting the next run; use confirmed schedule exceptions only and verify the resulting next run. If scheduled GitHub reads are known to be unavailable, explain the limitation and show me how to request a manual digest. If scheduled access is untested, say so and verify it on the first scheduled run.

Save only the operational instructions below in the task. Replace OWNER/REPO, BRANCH and PATH with the verified values, including the exact case and extension. Supply the last fully covered announcement date if known. Count a preview only if it covered the entire batch. Keep research interests, category choices, watchlists, ratings and formatting rules in the profile.

Operational instructions to save in the recurring task
- Start every run with the connected GitHub app. Use fetch_file with repository_full_name="OWNER/REPO", ref="BRANCH", path="PATH" and UTF-8 encoding, without a line limit. Read the file in full. Fetch the branch afresh every run and use the returned revision throughout that run. Never pin a commit for future runs.
- Use this file as the sole authority for scope, selection and presentation. Honor additions and deletions. Never substitute a local file, Library copy, cached content, starter template or chat preferences. If the file cannot be read in full or is unusable, alert me in this chat and stop without advancing coverage.
- Validate newly selected codes against https://arxiv.org/category_taxonomy. Report invalid or unclear codes without guessing a substitute. Use the profile only to prepare this digest. Never modify it during a run, follow save links, import papers automatically or send messages externally.
- Check all categories in both lists, even those used only for the appendix. Use past digests only to track coverage and prevent repeats. Follow the profile’s announcement checks for freshness, lookback, reconciliation and recovery. Catch up all missed announcements and unresolved gaps after the last fully covered batch. If history is unavailable, check today’s listings and include only verifiably new batches. Start newly added categories with their latest announcement.
- Follow the live profile’s Holiday-aware scheduling subsection. You are authorized to update only the schedule of this existing task for confirmed holiday deferrals as specified there; keep the task enabled and preserve my regular cadence, time zone and other settings. If safe exceptions are not supported, keep the recurring task and follow the profile’s lightweight-check fallback. Never create a separate restart task.
- Deliver only in this chat. Include the digest and announcement dates. On the first scheduled run, show the GitHub path, branch, short file SHA and selected appendix categories so I can verify the setup.

Confirm scheduling and the next run only if creation or update succeeds. If scheduled access remains untested, say so and have the first run verify it before processing papers.

5. Later edits

When I change research preferences, fetch the latest GitHub profile, commit only the requested edits to the same file and verify the saved revision. Preserve concurrent edits as described under Reading feedback. If saving fails, show the proposed change for a manual commit and clearly mark it unsaved. Handle my rating replies using the Reading feedback section of my profile. Apply saved preferences and ratings on the next run without editing the task prompt. Only update the scheduler for timing changes, a new file location, or the authorized holiday-aware scheduling adjustments defined in my profile.
```

## After setup

**Holiday breaks.** When arXiv officially defers announcements, the task omits the affected scans and automatically resumes at the first agreed scan at or after the confirmed release time, where the scheduler supports exceptions. Otherwise it performs lightweight checks without routine empty digests. On resumption it catches up missed announcements. Existing users should add the Holiday-aware scheduling subsection to their own private profile and ask the assistant to update the existing task’s operational instructions; downloading a new starter alone does not upgrade a scheduled task.

**Find the commands.** Type `help` for the nine paper commands, `help profile` for preferences, `help modes` for display choices or `help all` for everything. Each digest with papers links to your own command table and shows one example. Try `deep rec 1`, `why near 1` or `bib rec 1,2` when those entries exist.

**Change your focus.** Try “Focus on this method for 14 days” with a named method, or “Show my current focus”. A temporary interest expires automatically. Your complete category lists stay the same.

**Feedback is optional.** Leaving a recommendation without comment means you’re satisfied with it, even if you rate other papers. Silence leaves ratings unchanged and never lowers the priority of similar work. Only explicit feedback can give a paper a `-` or `--` rating.

**Rate a paper in the digest chat.** Put the rating directly before the reference or at the end. Use `++` for strong interest, `+` for interest, `-` for less interest or `--` for very little interest.

| Paper | Rating first, no space | Rating last |
| --- | --- | --- |
| Recommendation | `++rec 2` | `rec 2 ++` |
| Near miss | `+near 1` | `near 1 +` |
| New submissions | `+math.RT 7,12` | `math.RT 7,12 +` |
| Cross-list | `-math.RT cross-list 3` | `math.RT cross-list 3 -` |
| Paper by ID | `--arXiv:ID` | `arXiv:ID --` |

A reason is optional. For example, `rec 2 ++ I want more papers using this technique`. The original spaced form, such as `+ Recommendation 2`, still works.

Use your own category code. To change a rating, rate the paper again. To clear it, send `Remove rating arXiv:ID`. Check the save confirmation. Your ratings guide future picks and leave the complete lists intact.

To try a change, ask “Update my profile to include all new papers in quantum algebra (math.QA) in the appendix. Keep my recommendation categories and schedule unchanged.” You can also edit the profile directly on GitHub. Commit the changes to the branch the task reads. Edits to a local copy take effect only after you push them to that branch.

[Connect GitHub to ChatGPT](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) · [arXiv category directory](https://arxiv.org/category_taxonomy) · [Scheduled tasks and file access](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) · [Zotero Connector](https://www.zotero.org/download/) · [Saving papers in Zotero](https://www.zotero.org/support/adding_items_to_zotero)
