# Organization `.github` review rules

Posture: `stable` (changes here affect community health defaults and shared
prose standards across the [social-embed](https://github.com/social-embed)
organization).

Review the complete change against `<base>`, including untracked files. Report
all findings in one pass and do not edit files unless asked. Automated review
tools read `REVIEW.md` from `<base>`, keep total Markdown links across
`REVIEW.md` and `@`-included files at `64` or fewer, and skip symbolic links.

## What to check on changes to `social-embed/.github`

1. **Interoperability over package-local mechanics**: Verify rules here govern
   observable contracts, embed terminology, prose quality, AI disclosure, and
   cross-repository hygiene rather than prescribing repository-local directory
   layouts (`social-embed/social-embed` declares its own `@social-embed/lib`,
   `@social-embed/wc`, and `packages/site` ownership map in local `REVIEW.md`).
2. **Absolute URLs in inherited templates**: Verify `CONTRIBUTING.md` and
   `PULL_REQUEST_TEMPLATE.md` use full
   `https://github.com/social-embed/.github/blob/HEAD/...` links so child
   repositories never render broken relative links.
3. **Shared policy parity**: Keep shared policy sections aligned with
   [libtmux/.github](https://github.com/libtmux/.github) where both
   organizations enforce the same rule, adapting only organization URLs and web
   embed domain scope.
4. **Changing the map**: Do not `BLOCK` against `<base>:REVIEW.md` or
   `<base>:AGENTS.md` when a pull request migrates a shared rule cleanly to a
   single owner, updates references in the same diff, and states the old and
   new owner in the pull request body.

## Decision

Before blocking on placement, state the strongest case that the change is a
valid organization default or single-PR ownership transfer, and explain why
that case fails. Emit `BLOCK` or `NO FINDINGS` (plus optional non-blocking
`NOTE` items) without finding count or severity quotas. Every `BLOCK` must cite
the file and violated rule or failing input, and state a concrete command, URL
check, or source observation that would prove the finding wrong.
