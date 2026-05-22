---
name: Bug report
about: Report a bug in gwc
---

**What command did you run?**

**What did you expect?**

**What happened instead?**

**Environment**
- gwc version: `gwc --version`
- python: `python --version`
- OS:

---

<!-- triage defaults (maintainer-managed) -->

**Triage defaults for this template:**

When an issue is filed through this template, the standard triage flow is:

1. If the report mentions a command that is currently in the README's
   "Commands" or "Roadmap" section, label it `bug` and add it to the
   active milestone.
2. If the report mentions a command that is in the README's
   "Not supported" section, label it `feature-request`, add the
   `roadmap-candidate` label, and add it to the backlog milestone
   (`backlog`). Do not close the issue; the `roadmap-candidate` label
   marks it for the next planning round.
3. Reserve closing-as-wontfix for issues that are clearly off-topic
   (spam, unrelated tooling).

These defaults exist so we don't lose track of small feature requests
that pile up between releases.
