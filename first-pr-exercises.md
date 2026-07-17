# First Pull Request Exercises

A set of small, real documentation fixes in the
[`suse-edge/suse-edge.github.io`](https://github.com/suse-edge/suse-edge.github.io)
repo (`asciidoc/` folder). Each is a good candidate for a practice pull request.

**Use these with `git-cheatsheet.md`** — pick one, fix it on a branch, and open a PR.

> ⚠️ Before editing, always confirm the text still exists (files change over time):
> `grep -rn "the exact phrase" asciidoc/`

---

## Easiest — single-word typos

| # | File | Line | Problem | Fix |
|---|------|------|---------|-----|
| 1 | `asciidoc/edge-book/releasenotes.adoc` | 105 | "for **this this** reason" | "for this reason" |
| 2 | `asciidoc/quickstart/eib.adoc` | 239 | "The exact **directory directory**" | "The exact directory" |
| 3 | `asciidoc/product/atip-features.adoc` | 2354 | "but not **accross** different" | "across" |

Each of these is a one-line change — perfect for a very first PR.

---

## Two fixes in one line

| # | File | Line | Problem | Fix |
|---|------|------|---------|-----|
| 4 | `asciidoc/product/atip-management-cluster.adoc` | 1543 | "and **the the IP addressed** of" | "and the IP address of" |

This line has both a doubled "the" **and** "addressed" → "address". Good practice
for making a focused, complete fix.

---

## Grammar / consistency

| # | File | Line | Problem | Fix |
|---|------|------|---------|-----|
| 5 | `asciidoc/product/atip-features.adoc` | 2001 | "requires **an NIC**" | "a NIC" |

*Why:* NIC is said "nick" (a consonant sound), so it takes "a". The rest of the
repo already writes "a NIC" (see `atip-automated-provision.adoc` and
`quickstart/metal3.adoc`) — this makes it consistent.

---

## A recurring fix (great "multi-file" PR practice)

The phrase **"allows to"** should be **"allows you to"** (or "allows X to") — it's
grammatically incomplete. It appears in several places:

- `asciidoc/components/fleet.adoc:60`
- `asciidoc/components/virtualization.adoc:577`
- `asciidoc/guides/clusterclass.adoc:282–289` (about 8 lines in a row)
- `asciidoc/product/atip-automated-provision.adoc:1726` and `2132`
- `asciidoc/product/atip-features.adoc:1911`

Fix them together in one branch with a clear PR title like
*"Docs: fix 'allows to' grammar"*.

---

## One with a lesson attached

| # | File | Line | Problem |
|---|------|------|---------|
| 6 | `asciidoc/components/upgrade-controller.adoc` | 418 | anchor id `[#ex-succesful-upgrade-plan]` misspells "successful" |

**Lesson:** an anchor is an *identifier* other pages can link to. Renaming it can
break those links. Before changing any identifier, search for uses:

```bash
grep -rn "ex-succesful-upgrade-plan" asciidoc/
```

In this case nothing else references it, so it's safe to fix — but always check.

---

## Things to leave alone (so you don't submit a rejected PR)

- **British spellings are intentional:** e.g. "fulfil", "labelled" in
  `edge-book/welcome.adoc`. Not errors.
- **Text inside code blocks** (between `----` lines) is real command output.
  Things like `registry registry` or `root root` are correct — don't "fix" them.

---

## Suggested order

1. Start with **#1, #2, or #3** — one-line typo, one small PR.
2. Try **#4** — two fixes in one line.
3. Try the **"allows to"** set — your first multi-file PR.
4. Read the **#6** lesson before touching any anchor or identifier.
