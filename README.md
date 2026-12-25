# Personal arXiv Digest

**Personalized research reading, powered by your own research profile.**

A no-code starter kit for researchers who want a daily digest of new arXiv papers, not another general-purpose feed. Use it with an AI assistant that can retrieve live arXiv listings, read your GitHub profile, and run scheduled tasks. The guided setup is designed for ChatGPT.

**Version:** v2.1.0-beta.1 · Public beta (main includes the unreleased holiday scheduling update)

## Quick start

1. Download [arXiv-digest-starter.md](arXiv-digest-starter.md) (open the file and use GitHub's raw/download control). You can also download this repository as a ZIP; no installation or cloning is required.
2. Create **your own private repository** at [GitHub](https://github.com/new). Connect GitHub in [ChatGPT](https://chatgpt.com/) and authorize only the appropriate repository. See the [GitHub connection guide](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt).
3. Start a new chat with GitHub and web search available. Attach the starter Markdown file and say: **Follow the setup prompt in this file. Help me create my own arXiv digest.** Alternatively, paste the complete fenced setup prompt from the file into a fresh chat.
4. Provide research interests (an INSPIRE author page, arXiv links or a description), watchlist, separate recommendation and full-appendix category selections, preferred mode, language and time zone. Review the generated private Markdown profile and a preview. If the assistant cannot commit, save the profile manually in your private repository and let it verify the file.
5. Say **Schedule it** after the preview is satisfactory. Check the first scheduled digest actually fetched your own profile from the latest GitHub branch. A successful manual run does not prove scheduled access. See the [scheduled tasks guide](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).

**This repository is for the public starter only.** Do not commit your own profile, ratings, research notes, digest archives, PDFs, credentials or tokens here. Create a fresh private repository instead of making a public fork for personal data. Do not publish a private repository's commit history.

## What you get

- Personalized ranking informed by research questions, references, watchlists, companion papers and explicit feedback; up to three strong matches plus one clearly labeled adjacent pick per announcement.
- A separate, optional full arXiv category appendix, in listing order, with titles, authors, verified affiliations where available and arXiv links. Replacements and already-announced papers are excluded; gaps stay pending.
- A compact reading guide, technical summaries, near misses, possible follow-up calculations and direct PDF / Zotero Web links.
- Five modes: standard, quick, technical, exploration and travel. Modes change the presentation, not the category coverage.
- Explicit feedback, temporary focus, watchlist and profile-management commands. Silence never becomes a negative rating.
- A read-only scheduled digest that uses the latest version of your private GitHub profile, checks arXiv announcement freshness and recovers missed batches when history and listings permit.
- Holiday-aware scheduling: skips confirmed no-release scan times and resumes at the next agreed scan after arXiv reopens, when the scheduler supports verified exceptions. Otherwise it keeps lightweight checks and avoids routine empty digests.

## Example

The fictional reader's [machine-learning profile](examples/research-profile.md) chooses `cs.LG` and `cs.CL` independently for recommendations, with just `cs.LG` for the appendix. The [annotated sample digest](examples/sample-digest.md) shows the format using a real historical paper. It is not a full archived daily batch or evidence of live coverage.

Try these in your own digest chat (examples only):

| Command | Action |
| --- | --- |
| `deep rec 1` | Read a paper more technically |
| `summary cs.LG 7` | Summarize an appendix entry |
| `rec 1 ++` or `++rec 1` | Explicitly rate a recommended paper |
| `mode quick` | Change default reading mode |
| `Focus on exact attention for 14 days` | Add a time-limited research focus |
| `help all` | Show all paper, profile and mode commands |

## How it works

```text
Public starter prompt  →  Your private GitHub profile
                                  ↓ fresh read every run
                          arXiv new + recent listings
                                  ↓ screen / rank / reconcile
                             Digest in your chat
                                  ↓ explicit feedback only
                          Your private profile updated
```

The starter never needs access to another reader's profile. Your recurring task references the exact path and branch of your profile; preferences and feedback are not duplicated in the task prompt. The live profile also governs holiday handling; the existing recurring task stays enabled and only its schedule may be adjusted for confirmed deferrals. Existing readers should migrate the holiday subsection and update the operational task instructions rather than create a separate task. Zotero interactions are manual and opt-in: open a paper with Zotero Connector running or use Zotero Web and verify both metadata and attachment.

## Compatibility and limitations

ChatGPT is the reference integration. Availability of GitHub tools, scheduling, browsing and repository writing varies by plan, account, workspace and product surface. No external API keys or software are required for the guided ChatGPT workflow. Other assistants can use the Markdown research profile and selection instructions, but GitHub reads, writes, scheduling, coverage history and paper access require equivalent tools; no other model integration is claimed to be tested.

This is a prompt-based beta, not a standalone installed crawler, a hosted service, or a guarantee of complete delivery. arXiv releases can be delayed; check official dated listings. When old digest history is unavailable, the assistant must not guess which paper IDs have already been delivered. Actual holiday schedule exceptions require a scheduler that can safely edit and verify its own recurrence; the fallback is quiet scheduled checks, not a fully paused task. Affiliation verification and PDF inspection may be incomplete. See the [FAQ](FAQ.md) and [validation checklist](VALIDATION.md).

## Contributing

Report issues or propose improvements through the repository's Issues and pull requests. Include your platform, relevant category codes, announcement date and expected versus actual behavior. Use redacted or fictional profiles; never post private research notes, tokens or access links.

See [CHANGELOG](CHANGELOG.md). Released under the [MIT License](LICENSE).
