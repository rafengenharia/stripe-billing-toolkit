rafengenharia
stripe-billing-toolkit
Type / to search
Repository navigation
Code
Issues
Pull requests
Agents
Actions
Projects
Wiki
Security and quality
Insights
Settings
Files
17a82a9
t
T
.github
gate-evidence
tools
.gitignore
AGENTS.md
LICENSE
README.md
Breadcrumbs
stripe-billing-toolkit
/AGENTS.md
Latest commit
rafengenharia
Create AGENTS.md
5e31705
 · 
History
History
File metadata and controls
Preview
Code
Blame
35 lines (26 loc) · 1.73 KB
Raw
AGENTS.md - stripe-billing-toolkit

Read rafengenharia/dotnet-sdd-skills docs/sdd-flow.md first: it is the flow this repo follows, agreed with the owner on 2026-12-29. This file is the short version for this repo.

Before writing code
The task arrives with the applicable skill excerpt and its acceptance criteria. If it does not, ask for them; a task without them is not started.
Write the four pre-code items in gate-evidence/pre-code.md:
the data contract: what comes in, what goes out, which fields, which endpoint or port;
the states: loading, empty, error, full (for an API: the success, the empty result and every error the caller can provoke);
which test proves each rule, by name;
what done looks like, in one sentence a person could check.
While writing

Build and run the tests for the file you touched, in seconds, locally. Do not save them for the end.

Before a merge
build and the full test suite green, nothing disabled, no waiver;
the contract checked against what was actually built;
a smoke test of the main flow (the webhook receiving a signed event, the replay being refused, the subscription created against the Stripe test mode);
the skills pass for the commit in gate-evidence/skills-pass.md, with commit:, author:, skills-ref: and one row per applicable skill, each with a closed verdict and evidence that resolves to a real file or test;
tools/skills-gate.sh --base main prints PASS for that commit.
Never
a secret, a key or a live Stripe credential in the repository, in a test, in a log or in a PR;
a merge to main without the owner's approval while CI is off;
a green claim that only a local run supports, presented as if a pipeline had checked it.

## The eight working rules (owner, 2026-12-29)

1. Triple check only for new scope or high risk; a correction inside an approved scope goes straight in, with its test.
2. A task arrives complete: skill excerpt, data contract, one example, acceptance criteria, and the commands to run.
3. One blocking check command per repo - `bash tools/skills-gate.sh` plus this repo's test command. That is the CI while
   Actions is off; no other green counts.
4. A slice is up to 2 hours, 400 changed lines, 3 files; at most two slices in review per repo.
5. Every slice has a named reviewer; a small slice gets an answer within 30 minutes; the author never approves their own.
6. A defect that escapes: revert first, then block new slices in that repo until the cause is fixed and a test proves it.
7. Every screen change carries an integration test against the real contract, not a mock of it.
8. Measure per slice: time spent, first-pass approval, escaped defects. A pace claim without them is a guess.
