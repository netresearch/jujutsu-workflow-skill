<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Architecture — jujutsu-workflow-skill

## Overview

A documentation-and-scripts AI agent skill that teaches coding agents to use
Jujutsu (`jj`) as the local change-management layer while keeping Git as the
canonical remote, PR, CI, and audit interface. The skill claims, proves, and
enforces that jj is superior to pure Git for agentic coding.

## Components

### Skill definition ([`skills/jujutsu-workflow/SKILL.md`](../skills/jujutsu-workflow/SKILL.md))

The slim (≤500-word), trigger-gated entry point loaded by agent frameworks. It
mandates jj-first behaviour when a `.jj/` repo is present, the agent-safety rules
(no pager, non-interactive forms, snapshot-on-command), the edit/recover/handoff
loop, and a verification gate. It links to the references for depth.

### Reference docs ([`skills/jujutsu-workflow/references/`](../skills/jujutsu-workflow/references/))

Progressive-disclosure detail, loaded on demand:

- **[command-map.md](../skills/jujutsu-workflow/references/command-map.md)** — git→jj translation plus the verified command and revset map.
- **[agent-safety.md](../skills/jujutsu-workflow/references/agent-safety.md)** — pager/editor hangs, the snapshot myth, the hook recipe, signing.
- **[git-interop.md](../skills/jujutsu-workflow/references/git-interop.md)** — colocation detection, exclusive-mode rules, worktree→workspace.
- **[recovery-playbook.md](../skills/jujutsu-workflow/references/recovery-playbook.md)** — operation log, undo/restore, first-class conflicts, divergent changes.
- **[pr-handoff.md](../skills/jujutsu-workflow/references/pr-handoff.md)** — bookmark→push→PR (gh/glab), review-update strategies, the gate.
- **[parallel-agents.md](../skills/jujutsu-workflow/references/parallel-agents.md)** — workspaces and the three documented jj-for-agents failure-mode mitigations.
- **[why-jj-for-agents.md](../skills/jujutsu-workflow/references/why-jj-for-agents.md)** — the jj-vs-git decision guide: when it helps, when it doesn't.

### Scripts ([`skills/jujutsu-workflow/scripts/`](../skills/jujutsu-workflow/scripts/))

Tested, shellcheck-clean helpers the skill invokes via `${CLAUDE_SKILL_DIR}`:

- **[detect_jj_state.sh](../skills/jujutsu-workflow/scripts/detect_jj_state.sh)** — classifies the repo as `git-only` / `jj-only` / `colocated` / `worktree-shadowed` / `none`; exits 3 for `worktree-shadowed` (a git worktree under a jj repo, where jj answers for the parent).
- **[verify_handoff.sh](../skills/jujutsu-workflow/scripts/verify_handoff.sh)** — the final handoff gate (conflicts, protected branch, bookmark presence).

### Evals / proof ([`tests/`](../tests/))

- **[smoke_test.sh](../tests/smoke_test.sh)** — end-to-end proof that the documented workflow works in a real colocated repo + remote.
- **[superiority_evals.sh](../tests/superiority_evals.sh)** — paired jj-vs-git scenarios that demonstrate jj's concrete advantages.
- **[verify_jj_version.sh](../tests/verify_jj_version.sh)** — re-checks every documented jj command, flag and revset against the installed jj; run it before changing `compatibility` in SKILL.md. CI runs it too.
- **[install_jj.sh](../tests/install_jj.sh)** — CI helper that installs a jj release and checks its sha256.

[`.github/workflows/evals.yml`](../.github/workflows/evals.yml) runs both suites and
the compatibility probe on two jj versions: the floor named in `compatibility`
(pinned with its sha256) and the newest jj release, resolved at run time. It runs on
every PR, on `main` and weekly, so a new jj release that drifts from the docs fails
CI even when no PR is open.

### Specification ([`docs/PRD.md`](PRD.md))

The living product requirements. Revision 2 is authoritative (verified command
corrections and the superiority requirements); Revision 1 is preserved for history.

## Design decisions

- **jj for local change-shaping, Git for the external contract.** Agents get a
  forgiving, fully reversible workspace; humans and CI see ordinary Git.
- **Anti-hype.** Every claimed advantage is tied to a mechanism or a citation; no
  unverifiable "Nx faster" / "quantum" claims. Comparisons in the evals are fair.
- **Verified, not asserted.** All `jj` commands are checked against jj 0.42.0 and
  exercised by the eval suites; the tested version is pinned in the skill frontmatter.
- **Progressive disclosure.** A small always-on SKILL.md with deep references keeps
  the hot context small while making detail available on demand.

## Distribution

Split licensing (MIT for code, CC-BY-SA-4.0 for content); installable via the
Netresearch marketplace, npx/skills.sh, release download, Composer, or npm.
