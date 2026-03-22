# punkrecords-next

Meta hub for **[punkrecords](https://punkrecords.info)**—bugs, feature tracking, announcements, and community conversation. **This repo keeps feedback and planning in one place** so the project stays approachable for a small team (including a solo maintainer). The live site is **[punkrecords.info](https://punkrecords.info)**.

| Resource | Purpose |
| -------- | ------- |
| [punkrecords.info](https://punkrecords.info) | The punkrecords website |
| [Issues](https://github.com/hugoprudente/punkrecords-next/issues) | Actionable bugs and scoped feature requests |
| [Discussions](https://github.com/hugoprudente/punkrecords-next/discussions) | Questions, early ideas, community chat |

---

## Where to post what

| You want to… | Use |
| ------------ | --- |
| Report broken behavior with steps to reproduce | [**Bug report**](https://github.com/hugoprudente/punkrecords-next/issues/new?template=bug_report.yml) |
| Propose a concrete feature worth tracking as work | [**Feature request**](https://github.com/hugoprudente/punkrecords-next/issues/new?template=feature_request.yml) |
| Brainstorm, “what if…”, or gather reactions before committing to an issue | [**Discussions → Ideas**](https://github.com/hugoprudente/punkrecords-next/discussions/categories/ideas) |
| Ask how something works or get unstuck using the site | [**Discussions → Q&A**](https://github.com/hugoprudente/punkrecords-next/discussions/categories/q-a) |
| Announce releases or milestones (maintainer) | **Discussions → General** or a dedicated Announcements category if you add one |

**Rule of thumb:** if it needs a checklist, assignee, and closure criteria → **issue**. If it needs conversation and votes → **discussion** first, then promote to an issue when it’s defined enough.

---

## Using Discussions effectively

1. **Turn Discussions on** (if not already): Repository **Settings → General → Features → Discussions**.
2. **Keep default categories** (General, Ideas, Q&A, Polls) or trim to what you’ll actually read—fewer categories is easier for one person.
3. **Category forms** in this repo live under [`.github/DISCUSSION_TEMPLATE/`](.github/DISCUSSION_TEMPLATE/). Each **filename must match the category slug** (e.g. `ideas.yml` ↔ slug `ideas`). If a form doesn’t appear, open **Settings → Discussions → Categories**, edit the category, and note the **slug** in the URL, then rename the YAML file to match.
4. **Promote discussions to issues** when an idea is agreed: GitHub can convert (or open a new issue and link back). Cross-link both ways.
5. **Pin** one discussion for “how to contribute / read me first” if newcomers arrive often.

---

## Labels (suggested)

Keep labels coarse so triage stays fast:

| Label | Use |
| ----- | --- |
| `bug` | Something broken (applied by bug template) |
| `enhancement` | Feature or improvement (applied by feature template) |
| `triage` | You haven’t confirmed yet (optional manual label) |
| `good first issue` | Safe for new contributors (optional) |
| `documentation` | README, copy, or meta-repo changes |

Add domain labels only when volume justifies it (e.g. `deck-builder`, `mobile`).

---

## For maintainers

See **[MAINTAINING.md](MAINTAINING.md)** for a lightweight solo workflow: triage rhythm, when to close vs convert, and automation ideas.

Community expectations and where to post are summarized in **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---

## Security

If you discover a security vulnerability, **do not** file a public issue. Add a **private security policy** on GitHub (**Settings → Security → Policy**) with a contact email or use **GitHub Security Advisories** for coordinated disclosure when you are ready.

---

## License

Add a `LICENSE` file here if this meta repo needs its own terms; otherwise point people to licensing information on **[punkrecords.info](https://punkrecords.info)** when you publish it there.
