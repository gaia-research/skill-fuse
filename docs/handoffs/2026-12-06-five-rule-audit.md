# Handoff: five-rule audit remediation (skill-fuse)

Audit issue: gaia-research/skill-fuse#9. Umbrella: gaia-research/gaia-skill-tree#2668.
Independent review: pending (separate reviewer, recorded by campaign lead).

## Findings addressed
- F1: `scripts/validate.sh` only grepped for `---`, `name:` and `description`, so the issue #7 defect (unquoted `Trigger phrases:` colon in the description) passed. It now parses the frontmatter.
- F2: no regression fixture or documented command. Added checked-in fixtures, `--self-test` mode and a README "Contributing" note.

## Implementation
- `scripts/validate.sh`: with python3 + PyYAML it runs `yaml.safe_load` on the frontmatter and requires non-empty string `name` and `description`; failures name the file line. Without PyYAML (or with `VALIDATE_NO_YAML=1`) it prints `parser: heuristic ...` and flags unquoted values containing `: ` or ` #` and double-quoted values with an unescaped inner quote. The previous missing-frontmatter and unclosed-frontmatter checks are unchanged. Behaviour is documented in the header comment.
- `scripts/fixtures/`: `bad-issue-7.md` (the pre-f1bc31c SKILL.md), `bad-unquoted-colon.md`, `bad-missing-name.md`, `bad-no-frontmatter.md`, `good-quoted-colon.md`. Files named `good-*` must pass, the rest must fail.
- `validate.sh --self-test` runs every fixture.
- `README.md`: documents the two commands to run before merging a `SKILL.md` change, and the optional PyYAML note. `reference/compose.md`: tells the composing agent to double-quote descriptions that contain a colon.
- `install.sh` copies the whole repo; `docs/` and `scripts/fixtures/` are inert markdown files there.

## Validation evidence
- Old script vs the #7 file: `bash <old validate.sh> scripts/fixtures/bad-issue-7.md` printed `OK`, exit 0 (defect reproduced).
- New script, same file, PyYAML: `FAIL: frontmatter is not valid YAML (file line 3): mapping values are not allowed here`, exit 1.
- New script, same file, `VALIDATE_NO_YAML=1`: `FAIL: frontmatter line 3: unquoted value contains ': ' ...`, exit 1.
- `bash scripts/validate.sh SKILL.md`: `OK`, exit 0, in both parser modes.
- `bash scripts/validate.sh --self-test`: all 5 fixtures behave as expected, in both parser modes, exit 0.

## Real usage
Ran the script directly against the real current `SKILL.md` and the real historical broken `SKILL.md` from `f1bc31c~1`, as above.

## Not addressed
None. Optional CI was not added (brief: only if trivial; the repo has no workflows).

## Limitations
- The heuristic fallback is weaker than a real parse (for example it does not understand multi-line scalars beyond skipping block-scalar indicators).
- Only the first `---`..`---` block is checked; the check does not run automatically.

## Owner decisions
- Whether PyYAML may become a hard dependency (currently optional, with a labelled fallback).
- Whether to add CI running `validate.sh SKILL.md` and `--self-test`.
