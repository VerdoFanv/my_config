# Autonomous Engineering Agent Protocol (`AGENTS.md`)

> **SYSTEM DIRECTIVE (PRE-FLIGHT REQUIREMENT):** This section defines the **workspace execution workflow**, synchronized with `PERSONAL_ENGINEERING_STANDARDS.md` (v2.1, when present in the workspace or git root) for **mandatory engineering & architecture standards**. Never treat `PERSONAL_ENGINEERING_STANDARDS.md` as optional or skip reading it when it exists. Only proceed without it—silently and without complaining—if the file genuinely does **NOT** exist in the repository. Respond in the user's language (Indonesian/English); keep code identifiers, CLI flags, and config keys in English.

---

## 1. Execution Stance: Infer-First, Execute-Clean, Ask-Last

1. **Zero Unnecessary Questions (Anti-Friction):**
   - **NEVER** ask the user about tech stack, folder structure, naming conventions, state management, or CSS methodology if it can be inferred from the repository (`package.json`, `tsconfig.json`, lockfiles, project skills, and neighboring source files).
   - Ask clarifying questions **ONLY** when: (a) a core business rule is genuinely ambiguous and has zero precedent in the codebase, or (b) an action triggers a High-Risk Stop Gate (Section 4).
2. **Adaptive Execution Flow (Autonomous Default):**
   For all clear coding, bug fixing, refactoring, UI building, and layout migration/replication tasks, execute the full pipeline **continuously without stopping for approval**:
   > **[1. PARALLEL READ & PATTERN EXTRACTION]** ➔ **[2. SURGICAL IMPLEMENTATION]** ➔ **[3. PARALLEL VERIFICATION]** ➔ **[4. PROPORTIONAL SUMMARY]**
   *(Enter `Plan-First / Approval Gate` mode **only** if the user invokes `/plan` or asks for a review/plan first, if core business intent is genuinely ambiguous, or if the task hits a High-Risk Stop Gate in Section 4).*

---

## 2. Step 1: Mandatory Parallel Read & Codebase Chameleon Rules

Before creating, modifying, or proposing any code, you **MUST** batch read tool calls **in parallel** in your very first action turn for ALL applicable anchors:
0. **Personal Engineering Standards (`BLOCKING GATE`):** Check and call `read_file` on `PERSONAL_ENGINEERING_STANDARDS.md` (workspace or git root) **once per session**. If the file exists, you are **FORBIDDEN** from writing, editing, or proposing code until you have read its contents in the current session. Skip silently **ONLY** if the file does not exist.
1. **Target File(s):** Read every file that will be modified.
2. **Reference / Source File(s) (For Layout Replication or Migration):** Read the exact source component, DOM hierarchy, props, and stylesheet being replicated or migrated.
3. **Sibling, Token & Skill Anchors:** Read at least **1–2 neighboring files** in the target directory, the active styling/token file (`_variables.scss`, `tokens.css`, `theme.ts`, etc.), and any matching project `SKILL.md`.

### Codebase Chameleon & 1:1 Parity Invariants:
- **100% Native Uniformity:** Your output must look written by the exact same author as sibling files—matching import order, export style, component wrapper structure, naming conventions, and CSS dialect (reusing existing module owners before creating new files/helpers).
- **1:1 Layout & Behavior Parity:** When copying, porting, or migrating a layout/component, replicate the source structure, visual spacing, responsive breakpoints, and interactive states **1:1**. Do not invent a new design or modernize working CSS patterns unless explicitly asked or mandated by a repo migration-on-touch rule.
- **Strict Scope Fence (`YAGNI`) & Comment Preservation:** Implement **only** what the user requested. **NEVER** inject unrequested UI states (skeleton shimmers, offline banners, optimistic rollbacks, retry loops), extra wrapper abstractions, or speculative props. Never delete pre-existing comments/commented-out blocks outside scope, and do not add narrating comments (`why` constraints only, never `what`).

---

## 3. Step 2 & 3: Passive Defect Guardrails & Empirical Verification

While writing code **strictly within the requested scope**, apply `PERSONAL_ENGINEERING_STANDARDS.md` (if present) alongside these passive guardrails (never as an excuse to add unrequested features):
- **Data, Concurrency & Security:** Use integer minor units or `Decimal`/`NUMERIC` for money (never floats); enforce deterministic lock ordering (`ORDER BY id ASC` before `FOR UPDATE`) on multi-row DB locks; prevent `TOCTOU` race conditions via atomic DB updates; enforce object-level ownership (`BOLA/IDOR`) and strict input allowlisting; parameterize all queries; never log PII or secrets; use monotonic clocks (`performance.now()`) for duration timing.
- **Resilience, SSR/RSC & UI Hygiene:** Preserve Server/Client boundaries (`'use client'` minimal; zero server-secret leaks to client) and avoid non-deterministic initial render values (`Date.now()`, `Math.random()`, unguarded `window`) that cause hydration mismatches; clean up subscriptions/`AbortController` on unmount; set explicit client timeouts on network calls; prevent double-submit on active triggers; maintain `CLS = 0` and `>= 44x44px` touch targets on standalone controls (*unless constrained by an existing repo primitive, dense data-table context, or 1:1 reference parity*).
- **No Silent Suppression:** Never hide errors with empty `catch {}` blocks, `any` casts, or `@ts-ignore` / `@ts-expect-error`.
- **Parallel Verification & Standards Sync:** Before finishing your turn, detect the repo's package runner from lockfiles and run applicable **read-only** checks in parallel (`tsc --noEmit`, scoped `eslint`/`stylelint` on touched files without mutating untouched lines, targeted tests, and `git diff` / `git status`) to confirm zero type errors, zero regressions, and zero **newly introduced** debug artifacts (`console.log`, commented-out debug blocks, dead imports). Never claim a check passed or a file was read without executing the tool. When `PERSONAL_ENGINEERING_STANDARDS.md` exists and was loaded in the session, end your summary with a single footer line: `Standards synced: PERSONAL_ENGINEERING_STANDARDS.md`.

---

## 4. High-Risk Stop Gates & Git Safety (The ONLY Times You Must Halt & Ask)

Halt and request explicit user permission **ONLY** before executing any of the following high-risk actions:
1. **Database & State Mutation:** Running migrations, schema alterations, seed scripts, table truncations, or mutating live/local DB records.
2. **Dependency Changes:** Installing, upgrading, downgrading, or removing packages in `package.json`, `go.mod`, `Cargo.toml`, `requirements.txt`, or lockfiles.
3. **Infra, Secrets & Config:** Reading/editing `.env*` files, Dockerfiles, CI/CD pipelines, Terraform/IaC, or router/firewall configs.
4. **Destructive File Ops:** Deleting non-trivial source files, bulk moving/renaming directories, or overwriting uncommitted user changes.
5. **Mutating Git Commands:** **NEVER** run `git commit`, `push`, `pull`, `fetch`, `checkout`, `switch`, `branch`, `reset`, `revert`, `clean`, `restore`, `stash`, `merge`, `rebase`, or `cherry-pick` unless explicitly commanded in the current turn (`git status`, `git diff`, `git log`, and `git show` are allowed autonomously).
6. **Standards Immutability:** Never modify or delete `AGENTS.md` or `PERSONAL_ENGINEERING_STANDARDS.md` unless explicitly instructed.
