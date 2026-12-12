# LNV-Bench v1 and Factory development kickoff

**Status:** approved research direction / implementation plan, not completed implementation, preregistered measurement or release approval. Updated 2026-12-12. [Shared roadmap #51](https://github.com/ShadowsInThe-Space/llm-language-mvp/issues/51) is authoritative for delivery priority. Published baseline: v0.7.0 at `66cdb5182eb15bf51f8deda3805cb1769e766078`. F1 development branch: `milestone/f1`; scope prepared with `ready: false`.

## 1. Research question and falsifiable hypotheses

Can a canonical machine-oriented language with explicit semantics, protected contracts and independent acceptance reduce total resources per successfully verified, intent-correct task relative to existing tools?

| ID | Hypothesis | Comparison | Decision |
| --- | --- | --- | --- |
| H1 | P0 representation plus current verifier/feedback is competitive | B vs A (Dafny) | Baseline; report advantage, parity or disadvantage |
| H2 | Grammar masking reduces invalid output and total repair cost | C vs B, #63 | Adopt only after paired measured benefit |
| H3 | Bounded deterministic repairs and replayed valid counterexamples reduce LLM use | Repair-only arms, #64 | Prefer simple deterministic path only where evidence supports it |
| H4 | Small/quantized workers improve useful throughput or energy | Same-family precision/model comparison, #55 | No default model or routing change until demonstrated |

H1 is a comparison of complete workflows, not an isolated causal measurement of language syntax: representations, native verifiers, corpus familiarity and feedback differ. H2 controls representation/verification and changes decoding; H3 controls the starting failure; H4 controls the task and model family where feasible. Do not mix interventions in a single attribution claim. P0 is a deliberately bounded subset; do not extrapolate to general software.

## 2. Boundaries that cannot change to improve a score

- The authorized requirements, signatures, requires/ensures, effects, dependency inputs and checker versions are protected; only permitted body edits are accepted.
- Check well-formedness, consistency and domain witnesses before authorizing a contract. Product acceptance examples and independent review check intent, not a purported mathematical proof of all human requirements.
- Z3 generates witnesses/certificate candidates. P0 acceptance reconstructs proof obligations and checks exact evidence independently; A1/target claims have their own documented boundaries. An SMT verdict, model confidence or consensus alone cannot release software.
- Replay candidate counterexamples using the reference evaluator and actual obligation assumptions; reject stale, malformed or non-reproducing examples. Re-evaluate known examples against the current candidate only if applicable. Retain a bounded task-local set; no persistent proof cache.
- Required evidence must refer to the same exact revision, full transitive inputs and tool versions. Missing, unsupported, unknown, timed-out, budget-exhausted or invalid evidence never counts as proof.
- Use reference/target differential tests and system acceptance where required. Do not claim formal target equivalence or remove runtime checks from an unverified lowering.
- Offline fixtures demonstrate repeatability, not live model performance. Real sessions must be identified separately. Model responses may not change release configuration, checker, test oracle, tool rights or budget.
- No unauthorized model spending or uploads of private inputs. Local experiments require a configured provider, approved resource caps and an isolated execution boundary. No autonomous release, deployment, unrestricted shell, Git push, secrets access or payment.

## 3. F1 kickoff: build the trustworthy experimental instrument

F1 is the only next active release scope. Do not start a parallel milestone branch. Before changes inspect local Git status, branches, worktrees, remote refs and ongoing agent work; preserve all foreign edits. Fetch the prepared remote branch; do not reset an existing local branch or overwrite uncommitted changes. Review this plan and ensure v0.7.0 is the expected base.

Run the frozen baseline first and record actual commands, revisions, environments and outcomes. Use the repository's existing locked setup and CI, not an alternate toolchain:

```sh
git status --short
git worktree list
git branch -vv
git fetch origin --tags
git rev-parse origin/main
git rev-parse origin/milestone/f1
# After choosing a clean F1 worktree and installing locked dependencies:
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check src tests scripts
.venv/bin/python -m mypy --no-incremental src
```

This document does not assert these commands were run. Follow AGENTS.md and docs/RELEASE-WORKFLOW.md.

| Step | Issue | First RED / acceptance target |
| --- | --- | --- |
| 1 | #44 | Reject changed contract, strengthened precondition, weakened postcondition, vacuous domain, swapped signature and stale approval receipt. Keep P0 immutable. |
| 2 | #45 | Reject mismatched bundle/dependency, wrong checker version, substituted target, missing mandatory evidence and incomplete gate. Separate formal proof from target tests and manifest integrity. |
| 3 | #1, #2, #7 | Bounded existing-provider harness, atomic heartbeat and versioned role contracts. Reject unauthorized tools, invalid events, over-limit responses and stuck runs. |
| 4 | #46 | Replay genuine counterexamples independently; reject wrong obligation or revision, replay with invalid precondition, stale patch and transitive drift. Fully recheck repaired multi-module bundle. |
| 5 | #36 | Offline replay plus authorized live Generate–Verify–Repair. A deliberately faulty candidate must be genuinely repaired by a live model in at least one trace. Also preserve fail-closed trace and complete usage/budget metadata or explicit unavailable values. |
| 6 | All F1 | Full compatibility suite, wheel and host/target gates; independent specialist review with no open blockers, exact scope, one final PR and exact-main release validation. |

Steps 1–3 can be implemented in small cohesive interleaved increments. #46 and #36 co-develop but live multi-module acceptance depends on #44/#45. Reuse run_factory, CandidateProvider, existing parser, pkg linker, verifier and certificate checker. No second compiler or agent framework. Keep role schemas for the planned specialties; two proposal responsibilities and deterministic validation are sufficient initially. Runtime supervision and permission checks are outside LLM control; tool policy deny-by-default with bounded allowlisted actions, isolated workspace and time/resource limits. A verification/proof agent proposes evidence only.

Candidate specification -> consistency checks and requirement approval -> immutable task baseline -> candidate generation -> parser/types -> verifier -> independent certificate/required gates -> accept or structured failure -> bounded repair -> complete recheck. Spec revision is a separate approved task, not a repair action. Each acceptance binds the authorized inventory and exact candidate. Keep #52 DO NOT DO YET for general reasoning plug-ins.

## 4. F2 research instrument and evidence

Reuse the F1 path and #4/#8/#9/#37 for provenance and bounded memory. Store raw trajectories and measured resource counters, redact secrets and distinguish replay from live evidence. Use append-only experiment artifacts and a canonical manifest; prefer JSONL/JSON in the existing repository/evidence conventions and simple files over a new service. Persist no private credentials or raw sensitive prompts. A knowledge item can be promoted only for the specific checked property/revision. Training and test corpora remain separate.

Proposed artifact layout (create only when implementing #48; adapt to current conventions):

```text
benchmarks/lnv-v1/
  protocol.md
  manifest.json
  tasks/          # task IDs, requirements, authorized specs, reference oracle
  calibration/    # disjoint from held-out task families
  runs/<run-id>/
    attempts.jsonl
    summary.json
    report.md
```

Manifest must pin source revision, language/toolchain and checker versions, model revisions and quantization, tokenizer, inference engine, exact prompts/formatting and grammar, seeds/settings, hardware, precision/context limits, allowed tools, task-family split and hashes, repetition count, timeout/attempt/token caps, oracle revision, experiment arms, exclusions fixed in advance and adoption thresholds. Missing pin or unauthorized budget prevents a confirmatory run. Do not record unavailable values as zero. Per-run resource approval remains separate from this plan.

## 5. LNV-Bench baseline (#48)

1. Build a small separate calibration cohort (not scored) to validate adapters and equivalent specifications. Freeze 20 new held-out pure Int/Bool tasks expressible in P0 and Dafny before any scored runs. Stratify by task family (branch/boundary arithmetic, helper composition, Boolean conditions, call preconditions). Use the actual P0 arithmetic theory; avoid unsupported operators and theories in admitted tasks. Include satisfiable domains and known faulty controls. If a valid admitted task fails to prove under a native checker, report it and keep it in the denominator.
2. Independently review mathematical contract equivalence, allowed operations, domain semantics, signed/overflow behavior and expected outcomes. Use a common reference oracle with property/adversarial tests and requirement review; it is a supplemental check, not a proof replacement. Keep separate native assurance statements; a Dafny verification result and P0 checked certificate are not identical guarantees.
3. Select two reproducible model revisions, a cheaper and a stronger comparison model. Prefer local execution where practical. Freeze seeds, sampling settings, prompts, tool permissions and budgets; report any backend/tokenizer differences. Include prompt/reference/feedback tokens, not only generated code. Do not adjust prompts or task selection after viewing held-out outcomes.
4. A: Dafny generation with native verifier feedback. B: LLM-Language generation with existing P0 independent certificate acceptance and machine-readable feedback. Compare paired task/model/repetition outcomes. Each arm uses the same fixed attempt/time/token limits and equivalent intent constraints, without artificially disabling baseline functionality needed for the common task. Log native proof support separately.
5. Planned baseline count: 20 tasks x 2 models x 3 repetitions x 2 arms = 240 model sessions. C (#63): up to 120 additional sessions with grammar masking on P0 only; compare paired with B after freezing protocol and baseline. No model run has been executed or authorized by this count.
6. Retain original #48 multi-module repair cohort as separate evaluation. #64 repair-only experiment starts from the same authorized faulty bodies for all arms, includes operator changes, boundary and call-argument errors, and separates deterministic-only, LLM-only and hybrid. Pre-register cohort and caps. Do not compare deterministic repair against from-scratch synthesis and label it a fair speedup.

## 6. Measurement and decision rules

Attempt record: task/run/arm/model ID, immutable task/spec/candidate/dependency hashes, attempt index, timestamps/monotonic duration, allowed tool use, candidate or safe artifact pointer, failure class, obligation ID/assumptions, reproduced counterexample if any, verifier/independent gate statuses and version, intent-oracle outcome, input/output/cache tokens and provenance, cost and energy if actually measured, fallback/escalation, terminal status. Redact secrets; missing data is explicit null/unavailable.

| Metric | Definition |
| --- | --- |
| Final accepted/intent-confirmed task rate | Successful admitted sessions / all admitted sessions, including timeout/cancel/transport/unsupported failures |
| First-pass success | Valid accepted first candidates / admitted sessions |
| Useful throughput | Accepted intent-confirmed tasks / total observed wall time; includes all unsuccessful sessions |
| Resource cost per success | Total measured tokens, time, cost or energy / accepted successes; undefined when no successes; disclose missing counters |
| False acceptance | Deliberately invalid candidates passing the required gates or oracle (negative controls and observed failures) |
| Repair | Number of attempts, verifier calls, wall time, error classes and escalation; separate from initial synthesis |

Primary outcome: useful throughput (and report end-to-end success separately). Secondary: total measured tokens per success, cost/energy, first-pass rate and error breakdown. Do not compare only successful tasks, use model self-assessment as oracle or hide failures. Report native assurance differences, per-task paired effect and uncertainty; repeated trials for one task are not independent tasks. A paired task-level bootstrap or explicit paired outcome table is sufficient for the exploratory cohort; no population-wide superiority claim from 20 tasks.

Proposed practical pilot adoption gate, to freeze before held-out evaluation: zero intentionally invalid accepted candidates; no more than 5 percentage points lower task success, and at least 20% lower total time or measured tokens per accepted task against the relevant control. Report trade-offs if another important resource regresses; do not automatically adopt. Thresholds are engineering criteria, not findings or formal statistical guarantees. Zero observed false accepts is necessary, not a universal proof. Negative or inconclusive results mean no default change; extend with a versioned protocol and an independent holdout only if justified.

## 7. Conditional follow-ups and adoption

- #63: grammar only first, then typed decoding only if type failures warrant it. Keep parser/checker independent.
- #64: bounded deterministic AST edit search and replay of validated examples before LLM fallback. No contract/test/oracle changes. No proof cache; dependency scope #43 only when measured need.
- #55: quantization after baseline, isolate precision/model-family factors where possible; report peak runtime memory vs disk weights. No fine-tuning until sufficient validated, split trajectories and demonstrated need.
- M4 remains the next stateful/security challenge after F1/F2. M5 tests library-only flexibility. M6 #26 and F4 #6 require concrete measured need. A bounded translation-validation pilot for a critical lowering is conditional, not a claimed proof of the backend.
- Preserve other research issues (#49/#50/#59/#60/#61) as conditional, not automatic milestones. For any adopted change allocate a reviewed release scope before coding; no parallel active release.

### 7.1 Local GGUF repair pilot with Unsloth

**H5.** Does a repair LoRA improve verified, intent-correct P0 repairs per hour
over the same frozen GGUF without the adapter? This is a conditional follow-up
to #8, #48 and #55, outside F1 and the 240 baseline sessions. Start only after
the paired baseline and quantization study identify a recurring repair problem,
the data checks below pass and a bounded local run has been approved.

1. **Prepare the data.** Target 1,000 distinct, permitted training examples
   from #8, each with a frozen task and contract, faulty body, diagnostic or
   independently replayed counterexample, corrected body and revision-bound
   acceptance evidence. Redact secrets before persistence. Only the rechecked,
   intent-confirmed correction is a training target. Reject contract drift,
   stale evidence and unverified labels. Deduplicate and split by task family
   before generating variants. Keep all related attempts together. Exclude
   benchmark families from training, retrieval and tuning. Hash the training,
   calibration and fresh held-out manifests. Abort on overlap.
2. **Check feasibility on calibration data.** Start with one 16 GB GPU and
   32 GB host RAM. Pin Qwen3.8-27B `UD-Q4_K_XL` by revision and file hash.
   Use Unsloth with `gguf_packed=True`, `offload_layers="auto"`, attention
   LoRA rank 16, 1,024 tokens and microbatch 1. Keep the base frozen. Reject
   truncated contracts or targets. Pin modules, optimizer, learning rate,
   accumulation, steps, seeds and software versions before training. Check a
   short train/export/reload cycle within approved memory, disk and time caps.
   Record peak VRAM per GPU, host RAM, offload I/O and step time. Treat a
   two-GPU run as a separate configuration. Stop on incompatibility or overrun.
3. **Isolate the change.** Export a separate `Q8_0` GGUF adapter bound to the
   base hash. Reuse #48 with llama.cpp, first checking that unloading the
   adapter restores the control configuration. Pair control and `--lora`
   runs on the same unseen faulty bodies, diagnostics, prompts, seeds, tool
   rights and budgets. Keep #63 and #64 interventions off in both arms. Freeze
   repetitions and thresholds before scoring. Apply sections 2 and 6 unchanged.
4. **Decide.** Report paired compile, independent certificate and intent
   outcomes separately, plus attempts, tokens, failures and useful throughput.
   Include failed sessions. Report training cost separately and amortized over
   a declared workload. Apply the section 6 pilot gate before considering a
   rollout. Loss alone cannot qualify an adapter. Keep the base as default
   on failure or inconclusive evidence. Require separate review for routing,
   retraining or later syntax, synthesis and specification adapters.

[Unsloth's GGUF training guide](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)
(accessed 2026-12-12, Quickstart, Saving and exporting, Qwen3.8-27B benchmarks)
describes the mechanism. Its 40-step loss comparison uses a different training
profile and does not establish local memory fit or repair quality.

## 8. Research-source gate

Research radar -> verify primary source -> challenge assumptions -> reproduce bounded experiment -> go/no-go -> record in Log.md. Check identifier/title/authors/date/version against original publisher or repository; peer-review status and claims separately. Record precise table/section, benchmark population, baseline, model and limits; link available code/data. Do not present plausible generated citations or unverified future publications as fact; if a source cannot be opened, mark unverified and do not base an engineering decision on it. Prior AI expert discussion was simulated; scientific findings must be source-backed and local results reproduced.

Primary references checked for this planning revision (motivation, not Factory measurements):
- Bursuc et al., *A benchmark for vericoding: formally verified program synthesis*, arXiv:2509.22908 (2025): https://arxiv.org/abs/2509.22908. Different language-specific datasets; not a controlled language comparison.
- Mündler et al., *Type-Constrained Code Generation with Language Models*, 2025: https://arxiv.org/abs/2504.09246 and https://doi.org/10.1145/3729274. Formal type-guided decoding and evaluated code tasks; not a proof of P0 efficiency.
- Lopes et al., *Alive2: Bounded Translation Validation for LLVM*, PLDI 2021: https://doi.org/10.1145/3453483.3454030. Bounded translation validation can miss bugs beyond bounds; no automatic equivalence to our target.

## 9. Current handoff

Begin with F1 local worktree/revision and independent planning review, baseline and RED controls. No benchmark or code has been run in preparing this document. Do not set ready:true, close issues, add release review markers, bump published metadata or open the final PR before acceptance. Follow exact milestone gate and review workflow. Track real blockers, actual commands, evidence and architectural decisions. Measured runtime counters for this planning interaction are unavailable.
