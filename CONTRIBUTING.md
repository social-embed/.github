# Contributing across `social-embed`

Open an issue or comment on an existing issue before preparing a pull request,
and wait for a maintainer invitation on an agreed scope. Generated code and
tests can share the same mistake, so passing CI alone does not show that a
change fits the architecture.

Read the target repository's root `REVIEW.md` and `AGENTS.md` alongside:

- [AI and contribution policy](https://github.com/social-embed/.github/blob/HEAD/AI_POLICY.md)
- [Shared writing, CommonMark, and comment rules](https://github.com/social-embed/.github/blob/HEAD/WRITING.md)

## Organization-wide expectations

1. **Fix the owning layer**: Trace the defect or feature to the package or
   module in `social-embed` that owns the rule (`@social-embed/lib` owns URL
   parsing, scheme/host validation, provider matching, embed URL construction,
   and default dimension metadata; `@social-embed/wc` owns `<o-embed>` custom
   element lifecycle, attribute reflection, and Shadow DOM presentation without
   provider-specific `switch` tables or duplicated regexes). Do not suppress
   errors with `@ts-ignore` or `oxlint-disable`.
2. **Prove regression bite and real-browser layout**: For bug fixes and
   behavioral changes, make a test fail on `<base>` (or on `<pre_fix_head>`
   when fixing a defect introduced earlier in an open pull request), verify it
   passes with the fix, and verify that restoring modified non-test production
   files (and removing newly added production files while keeping co-located
   `*.test.ts` files intact) breaks the test again. Verify dimension, aspect
   ratio, and Shadow DOM CSS changes in a real browser (`playwright`).
3. **Track upstream workarounds**: List any temporary workaround for an unfixed
   upstream defect in `.github/workarounds.toml` with its `id` cited in source,
   a pinned upstream issue URL, and a lockfile removal predicate
   (`<pypi|cargo|npm>:<package>>=<version>`).
4. **Run gates and disclose tool use**: Run the repository's lint, type-check,
   unit, browser, and workaround gates across supported browsers and Node.js
   versions, and state which AI or code-generation tools you used and what you
   verified yourself.

## Posture

Each repository's `REVIEW.md` opens with a posture. It tells a reviewer how to
treat a compatibility shim, meaning code kept only so an older caller keeps
working:

- `experimental`: the public interface can still change between releases.
  Repair a wrong boundary at its owner and update callers in the same change. A
  shim is residue unless a named consumer needs it and its removal condition is
  recorded.
- `stable`: users depend on the released interface. A breaking change ships
  with a shim or a deprecation path, a changelog entry and migration notes. A
  shim stays until its removal condition is met.
- `private`: the repository has no outside consumers. Change every caller in
  the same pull request and keep no shim.
