# Working agreements for Claude sessions

## Checks

- **Full test runs only for real code changes** (owner, 2 December 2026: "we shouldnt run long expernsive checks or validation on minor changes"): a minor change (an image, a colour, a size, a word, docs) is checked with a preview screenshot and pushed, running at most the one quick check it could break. Full tests and checks are for changes to code, rules or systems, or anything risky.
