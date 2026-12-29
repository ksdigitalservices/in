# KS Digital daily content manager

## Why two stages?

- **GitHub Actions** runs a real scheduled workflow at 07:15 Asia/Kolkata each day. It reads latest main, tests the generator, picks one researched `ready` entry in `queue/`, checks the review date and renders a standalone responsive guide, updates `guides.html`, `sitemap.xml` and `published.json`, then validates and commits only those four files on a new `daily-content/<slug>` branch. It also attempts to open a PR and produces a run summary. If Actions is not allowed to create pull requests, the branch is preserved so the reviewer can open it. No API key is required.
- **Independent connected reviewer** (existing daily ChatGPT task, configured separately) researches official sources, replenishes the reviewed queue, checks the candidate and Actions result, merges only routine verified scoped changes into main using the authorized connection, and checks the existing GitHub Pages deployment. This avoids a GitHub limitation: pushes made using the default Actions GITHUB_TOKEN do not trigger branch-based Pages builds. Do NOT switch the Pages publishing source or introduce a long-lived token as a workaround without explicit authorization.
- The initial queue contains 4 distinct evergreen articles checked against official sources on 29 Dec 2026. They expire for review on 18 Jan 2027; expired items are skipped. Fresh facts (release dates, fee, eligibility) need fresh review, not automated inference.

## Configuration / safe operation

- Change the UTC cron (01:45 UTC = 07:15 IST) and IANA TZ value in `.github/workflows/daily-content.yml` via reviewed PR. Match the reviewer schedule so it follows the workflow.
- GitHub Actions > Daily content candidate > Run workflow > dry_run=true previews and validates without committing. Main-branch pushes that change the generator, template, tests or workflow also run validation only, never publish.
- If a candidate already exists, the workflow will not duplicate its commit or force-push. If a ready entry isn't available, it reports a no-op.
- Daily runner failures show the GitHub job status and step output. If Actions cannot write branches or create PRs, retain the failure and resolve permissions through GitHub settings; do not bypass branch protection.
- GitHub Actions schedules are best effort and can be delayed (GitHub may disable inactive public-repository schedules).
- Existing deployment is branch-based; the authorized reviewer must merge a candidate and then verify Pages run and URL. Do not claim a successful deployment before checking.
- All files for this system are under .github/ except the generated static guide, guides index and sitemap. No external API secrets or paid AI service are configured. The reviewer supplies research and original draft content. Source URLs are checked when practical but reachability never proves a claim is accurate.
- Revert a merged PR to roll back a publication. Disable the individual workflow in Actions to stop generation; pause the reviewer task separately. Never force push.

## Content planning

The queue is the ready/draft backlog and published.json is the registry (updated only with verified guide publication). Name each queue file after the slug and set state to ready only after reviewing sources. Required fields are illustrated in the four seed entries: slug, category, priority, title, h1, description, lead, search_intent, sections, Telugu summary, sources, related links, reviewed_on, review_by. The script doesn't scrape the web, generate unverifiable factual claims, or automatically add a new topic without review.

Future research backlog (not ready to publish without checks):
- TTD senior citizen darshan category and official eligibility instructions
- TTD electronic dip: registration, selection and payment distinctions
- TTD travel confirmation details and safe contingency planning
- Student hall ticket printing and document upload preparation
- PAN correction vs new application and official provider links
- Safe document scanning and PDF size troubleshooting
- Udyam registration: official site, documents and eligibility, once current official sources are reviewed
- Relevant new TTD quota announcements only once officially confirmed; update a matching existing guide rather than duplicating a topic.

Technical and SEO backlog is tracked in audit-2026-12-29.md. Researcher may take one bounded maintenance improvement at a time in a separate reviewed PR. Major redesign, sitemap deletions, redirects, booking systems, secret changes, deployment setting changes and workflow replacements need user review.

## Local validation

```sh
python3 -B -m unittest discover -s .github/content-manager -p 'test_*.py' -v
# Perform generation only in a disposable checkout or temporary copy:
python3 -B .github/content-manager/publish.py --report /tmp/daily-report.json
git diff --check
```

Tests cover multiple unique outputs, no-op, expiration, existing file preservation, official source allowlist, missing related path and marker errors. The initial four queue entries also passed a dry generation against the actual guides and sitemap and repository inventory, with no site changes in the working test snapshot.

References: [schedule syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule), [GITHUB_TOKEN limitations](https://docs.github.com/en/actions/concepts/security/github_token), [Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies).
