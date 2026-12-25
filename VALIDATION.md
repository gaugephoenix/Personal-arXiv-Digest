# Public beta validation

This checklist is for evaluating the starter without using another researcher's private profile. Do not schedule a real task as part of a static check.

## Example dry run: machine learning

Inputs: fictional reader; efficient exact attention; `cs.LG` and `cs.CL` for recommendations; `cs.LG` only for complete lists; standard mode; English; Europe/Amsterdam; no watched authors or saved ratings.

| Check | Result in example dry run |
| --- | --- |
| Independent scopes | The example profile records two recommendation categories and one appendix category. |
| Selection | The real historical FlashAttention-2 paper was checked against its abstract and PDF; it directly matches the reference paper and core interests. The example is not a complete historical batch. |
| Metadata | Paper title, author, base ID, primary category and both paper-specific affiliations were checked against its arXiv record and v1 title page. |
| Command syntax | `+rec 1` and `rec 1 +` resolve to the same entry in the example; both illustrate explicit feedback, without a write. |
| Profile privacy | The example profile is fictional, has no saved ratings, and links only external public research papers. |
| Coverage | Example is explicitly partial; no historical announcement date or completion is inferred from submission time. |

Sources: [arXiv category taxonomy](https://arxiv.org/category_taxonomy), [FlashAttention-2 abstract](https://arxiv.org/abs/2307.08691), [v1 PDF](https://arxiv.org/pdf/2307.08691v1), [FlashAttention abstract](https://arxiv.org/abs/2205.14135).

## Live onboarding acceptance tests (not yet run for a new independent account)

- [ ] Create a fresh private user repository and confirm the app has access to it.
- [ ] Attach the starter; confirm that setup asks for both scopes, time zone and actual interests without using examples as preferences.
- [ ] Generate and read back the complete profile on the specified branch; verify its SHA.
- [ ] Produce a preview from a current verified batch, with counts, deduplication, a complete selected appendix and verified affiliations or explicit uncertainty labels.
- [ ] Confirm the first scheduled run reads the latest revision of the private profile, using an authorized test account. Do not create a task until the reader asks.
- [ ] Rate a real entry, verify one row is saved, change it, remove it, and verify silence is not a downgrade. Test edit conflicts without overwriting unrelated changes.
- [ ] Test a stale listing or unavailable history; verify coverage remains pending, no duplicate recommendations, and no fabricated results.
- [ ] Test an additional classification and a provider with equivalent GitHub, web and scheduling tools before claiming cross-provider support.
- [ ] Holiday scheduling: test a verified deferral with a known restart; confirm the last normal scan is kept, only affected occurrences are skipped, the regular cadence and time zone survive, the existing task remains enabled, and its next occurrence matches the first agreed scan at or after resumption.
- [ ] Test an uncertain holiday notice, an unexpected delay and unsupported schedule exceptions; confirm no permanent pause, no false completion, a lightweight fallback and clear alerts for material gaps.
- [ ] Test recovery after a holiday with an older unresolved gap, and a holiday spanning a local date boundary or daylight-saving change; verify deduplicated catch-up and correct time-zone conversion.

### Holiday timing reference case (static, not a live scheduling test)

The [2026 end-of-year notice](https://blog.arxiv.org/2026/11/25/holiday-announcement-schedule/) sets the deferred release for 28 December 2026 at 20:00 US Eastern time. For a fictional reader in Europe/Amsterdam, that is 29 December at 02:00 CET; a regular 14:00 local scan should resume on 29 December after the previously expected batch has been checked. The test should not assume the US holiday date equals the reader's local date. The new self-rescheduling behavior still requires live acceptance testing.

For a beta issue report, record actual and expected behavior and redacted source links; never post private profiles or tokens.
