# Improvement feedback

The feedback template used to live on this page. It is now a **GitHub issue form**, where
it actually works:

### → [Open an improvement feedback issue](https://github.com/jwvanderstam/LocalChat/issues/new?template=improvement.md)

The template on this page was a GitHub issue template pasted into a wiki page. Issue
templates carry YAML front-matter — `name`, `about`, `labels`, `assignees` — which GitHub
renders only under `.github/ISSUE_TEMPLATE/`. On a wiki page it is body text, so the form
set no labels, assigned nobody, and had to be copied by hand into a blank issue. It now
lives at
[`.github/ISSUE_TEMPLATE/improvement.md`](https://github.com/jwvanderstam/LocalChat/blob/main/.github/ISSUE_TEMPLATE/improvement.md).

One request the form makes, and the reason for it: **if a recommendation would relax a
security control, say which layer it acts on** — reachability, authentication, or
authorisation. This project has one clear instance of that going wrong, and it started on
this wiki. See
[LESSONS_LEARNED ch. 19](https://github.com/jwvanderstam/LocalChat/blob/main/docs/LESSONS_LEARNED.md#19-a-recommendation-taken-literally-became-the-only-bypass-reachable-in-production).
