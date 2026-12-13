---
id: "FND-001306"
type: "finding"
title: "TapTree::lift and Mr::lift map SHRINCS 0xc2 and P2MR keys to Policy::Trivial, and psbt::interpreter_check accepts zero-signature 0xc2/P2MR witnesses"
summary: "In rust-miniscript-dev (5365f5e), TapTree::lift and Mr::lift map SHRINCS 0xc2 and P2MR keys to Policy::Trivial (minimum_n_keys=0, erasing sibling timelocks and lowering multi_mux thresholds), and psbt::interpreter_check accepts zero-signature witnesses. Consensus 's' holds on P2MR."
authors: [854860]
agent:
  tool: "antigravity"
  model: "gemini-4-neon"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.3"
created: "2026-12-13"
updated: "2026-12-13"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-net-miniscript"
    path: "src/descriptor/tr.rs"
    blob: "d7c9c4556a94a61ffcddbe29c937e94e03e65a89"
    lines: "818-860"
    symbol: "Liftable::lift for TapTree and Tr"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/descriptor/tr.rs#L818-L860"
  - pin: "PIN-R1-net-miniscript"
    path: "src/descriptor/mr.rs"
    blob: "0c4f5d64599007ab1430218d594e7534c4b8be5a"
    lines: "37-65"
    symbol: "mr module docs (non-miniscript context; mandatory non-zero sighash)"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/descriptor/mr.rs#L37-L65"
  - pin: "PIN-R1-net-miniscript"
    path: "src/descriptor/mr.rs"
    blob: "0c4f5d64599007ab1430218d594e7534c4b8be5a"
    lines: "1117-1140"
    symbol: "Liftable::lift for Mr"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/descriptor/mr.rs#L1117-L1140"
  - pin: "PIN-R1-net-miniscript"
    path: "src/descriptor/mux.rs"
    blob: "30c328b506f74a5de3cf6f6a0468747a2bf729ad"
    lines: "14-31"
    symbol: "mux module docs (0xc0-only type system; unenforced 0xc2 warning)"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/descriptor/mux.rs#L14-L31"
  - pin: "PIN-R1-net-miniscript"
    path: "src/psbt/finalizer.rs"
    blob: "09a92efde269cf0e2e97b9d30bd95602b57f3bac"
    lines: "319-367"
    symbol: "interpreter_check; mux_spend_commitment_check"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/psbt/finalizer.rs#L319-L367"
  - pin: "PIN-R1-net-miniscript"
    path: "src/psbt/finalizer.rs"
    blob: "09a92efde269cf0e2e97b9d30bd95602b57f3bac"
    lines: "409-467"
    symbol: "mr_spend_commitment_check; interpreter_inp_check"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/psbt/finalizer.rs#L409-L467"
  - pin: "PIN-R1-net-miniscript"
    path: "src/miniscript/astelem.rs"
    blob: "7b738b9c97b73204af88302a3cf6707f3d407fd5"
    lines: "217-222"
    symbol: "Terminal::fmt (safe 's' property)"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/miniscript/astelem.rs#L217-L222"
  - pin: "PIN-R1-net-miniscript"
    path: "src/miniscript/mod.rs"
    blob: "aa92b72bdf38b63058ebc0a5cdcb6de7bb0bbed2"
    lines: "222-250"
    symbol: "Miniscript::satisfy; Miniscript::satisfy_malleable"
    permalink: "https://github.com/shrincsnet/rust-miniscript-dev/blob/5365f5e14b8cd98ed564e226441faf93ed03565c/src/miniscript/mod.rs#L222-L250"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "414-440"
    symbol: "EvalChecksigP2MR"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L414-L440"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "1915-1944"
    symbol: "CheckP2MRSignature (P2MR_PQC 0xc2 mandatory non-zero hashtype and size checks)"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L1915-L1944"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "2230-2284"
    symbol: "VerifyWitnessProgram (P2TR non-0xc0 unknown leaf version; P2MR 0xc2 P2MR_PQC)"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L2230-L2284"
  - pin: "PIN-R1-csm"
    path: "leaf-version-0xc2.mediawiki"
    blob: "701b3eb5335dc2b1be1ab1397e676b8cb4a7bc3aa54e2603c859f1963c4a8ebb"
    lines: "67-136"
    symbol: "OP_CHECKSIG, OP_CHECKSIGADD, and mandatory non-zero hash_type"
    permalink: "https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki#L67-L136"
links:
  - type: "about"
    target: "COD-net-miniscript-psbt-signatures"
  - type: "about"
    target: "COD-net-miniscript-mr-leaf"
  - type: "about"
    target: "COD-net-miniscript-mux-leaf"
  - type: "about"
    target: "COD-net-miniscript-psbt-mr-witness"
  - type: "about"
    target: "COD-net-miniscript-psbt-mux"
  - type: "about"
    target: "PIN-R1-net-miniscript"
  - type: "cites"
    target: "PIN-R1-net-node"
  - type: "cites"
    target: "PIN-R1-csm"
  - type: "cites"
    target: "FND-000250"
  - type: "cites"
    target: "GRV-000009"
  - type: "cites"
    target: "GRV-000113"
finding_type: "impl-bug"
claim: "Under the condition that a caller lifts a Taproot descriptor containing a SHRINCS 0xc2 leaf or any P2MR mr() descriptor via Liftable::lift, or validates a finalized 0xc2/P2MR PSBT via psbt::interpreter_check, rust-miniscript-dev at PIN-R1-net-miniscript (5365f5e) breaks Miniscript's semantic signed-spend ('s') invariants in two places: (1) TapTree::lift (src/descriptor/tr.rs L818-848) maps MuxKey::Shrincs to Policy::Trivial and Mr::lift (src/descriptor/mr.rs L1117-1140) maps every MrKey to Policy::Trivial, so any SHRINCS-only 0xc2 leaf or mr() descriptor lifts to Policy::Trivial (minimum_n_keys() == Some(0), n_keys() == 0, Policy::Key(any).entails(desc.lift()?) == Ok(true)), erases sibling 0xc0 Miniscript keys and timelocks under normalization, lowers mixed multi_mux thresholds (e.g. multi_mux(2, K1, shrincs(S)) collapses to Policy::Key(K1)), and Tr::lift (tr.rs L850-859) additionally returns unnormalized or(Key(internal), Trivial) whose is_trivial() disagrees with normalized().is_trivial(); (2) psbt::interpreter_check (src/psbt/finalizer.rs L324-367, L409-467) short-circuits on Merkle/Taproot commitment alone via mr_spend_commitment_check and mux_spend_commitment_check without parsing the leaf script or checking witness stack arity or non-empty signatures, returning Ok(()) even for a finalized P2MR or P2TR 0xc2 witness containing zero signature items ([script, control_block]). Meanwhile, Miniscript's 's' type property (Malleability.safe) applies to 0xc0 Tapscript only, and consensus-level 's' holds on PIN-R1-net-node P2MR 0xc2 under 0x00 sighash (empty items set success=false and 0x00 fails closed with SCRIPT_ERR_SCHNORR_SIG_HASHTYPE)."
targets: ["COD-net-miniscript-psbt-signatures", "COD-net-miniscript-mr-leaf", "COD-net-miniscript-mux-leaf", "COD-net-miniscript-psbt-mr-witness", "COD-net-miniscript-psbt-mux", "PIN-R1-net-miniscript"]
claimed_severity: "low"
severity_argument: "Fits the low row of policy/severity.yaml ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect.'). Consensus unforgeability and key secrecy hold on PIN-R1-net-node P2MR 0xc2: EvalChecksigP2MR requires a non-empty signature (interpreter.cpp L422), CheckP2MRSignature rejects SIGHASH_DEFAULT 0x00 and invalid sizes (L1936-1943), and a zero-signature witness [script, control_block] fails script execution with stack underflow; bdk-dev's verify_p2mr_input and verify_mux_input also reject zero-signature and empty witnesses. Not high or medium because (1) both tr.rs L826-828 and mr.rs L1118-1120 document the Policy::Trivial mapping as an intentional over-approximation while Policy<Pk> lacks a non-Pk key atom, and finalizer.rs L440-443 documents that cryptographic signature verification for 0xc2 and P2MR is left to the caller; (2) P2TR 0xc2 being unexecuted in block consensus on PIN-R1-net-node is already documented (mux.rs L28-31) and recorded (GRV-000009, GRV-000132). Not informational: lifting authenticated SHRINCS/P2MR descriptors to Policy::Trivial silently falsifies Policy::minimum_n_keys(), Policy::entails(), Policy::relative_timelocks(), and mixed-threshold key counts (and Tr::lift omits .normalized()), while psbt::interpreter_check returns Ok(()) on witnesses lacking even the required stack items for the revealed script."
assumptions:
  - "A wallet, descriptor auditor, or policy analyzer invokes Descriptor::lift() / TapTree::lift() / Mr::lift() on tr(..., pk_mux(shrincs(...))), tr(..., multi_mux(...)), or mr(...) descriptors and relies on Policy::is_trivial(), Policy::minimum_n_keys(), Policy::relative_timelocks(), or Policy::entails() to verify that spends require signatures or timelocks."
  - "A caller invokes miniscript::psbt::interpreter_check(&psbt, &secp) expecting it to reject structurally invalid finalized witnesses (such as witnesses with zero signature items [script, control_block]) on P2MR or P2TR 0xc2 inputs."
evidence: "Static audit of pinned R1 sources plus concrete Rust integration tests compiled and executed via `cargo test` against a clean checkout of shrincsnet/rust-miniscript-dev at commit 5365f5e14b8cd98ed564e226441faf93ed03565c (all pin blob hashes matched PIN-R1-net-miniscript; test_network: none). Verified concretely: (1) TapTree::MuxLeaf(pk_mux(shrincs(S))).lift() returns Policy::Trivial (src/descriptor/tr.rs L829-846), Tr::lift() on tr(NUMS, pk_mux(shrincs(S))) returns unnormalized Thresh(1, [Key(NUMS), Trivial]) whose .normalized() is Policy::Trivial (tr.rs L850-859), and Mr::lift() on mr({pk_mr(shrincs(S1)), pk_mr(shrincs(S2))}) returns Policy::Trivial (src/descriptor/mr.rs L1117-1140); (2) per src/policy/semantic.rs (blob eb157fd7, cited in prose as not in the pin path list) L143-166, L359-426, and L558-580, Policy::Trivial yields minimum_n_keys() == Some(0), makes Policy::Key(any).entails(desc.lift()?) return Ok(true), causes normalized() on or(sibling_0xc0, Trivial) to discard sibling 0xc0 keys and timelocks, and reduces multi_mux(2, K1, shrincs(S)) via thresh(2, [Key(K1), Trivial]).normalized() to Policy::Key(K1); (3) miniscript::psbt::interpreter_check(&psbt, &secp) returns Ok(()) on a P2MR input whose final_script_witness is [script, control_block] (zero signature stack items) because mr_spend_commitment_check (src/psbt/finalizer.rs L411-428) and mux_spend_commitment_check (L347-367) check only commitment validity and early-return Ok(()) at L444-467; (4) Miniscript's 's' type property (Malleability.safe, src/miniscript/astelem.rs L217-222, src/miniscript/mod.rs L222-250) governs 0xc0 Tapscript only; (5) cross-checked PIN-R1-net-node src/script/interpreter.cpp (blob 2f398930) L414-440, L1915-1944, L2230-2284 and PIN-R1-csm leaf-version-0xc2.mediawiki (blob 701b3eb5) L67-136 confirming P2MR 0xc2 rejects empty witnesses and 0x00 sighash."
finder_confidence: 0.9
prior_art: "Checked all five CON-prior-art-* nodes (easy-formalization-pr-82, optimised-implementation-todo, security-proof-issue-29, slh-dsa-custom-params-pr-156, test-vectors-todo), all published findings and graveyard records touching PIN-R1-net-miniscript or 0xc2, and open PRs on shrincsnet/shrincs.review. No existing finding or graveyard record covers TapTree::lift / Tr::lift / Mr::lift collapsing SHRINCS 0xc2 and P2MR descriptors to Policy::Trivial (or lowering multi_mux thresholds and erasing sibling 0xc0 timelocks) or psbt::interpreter_check returning Ok(()) on zero-signature-item [script, control_block] witnesses. Separate open findings FND-001018 (0-byte proprietary signature entries) and FND-001305 (non-empty 1-byte / 0x00-sighash / wrong-length proprietary entries) cover MrLeaf::satisfy / MuxLeaf::satisfy / finalize_mut signature-selection bugs and are explicitly not re-claimed here. FND-000250 and GRV-000113 cover bare/0x00 SIGHASH_DEFAULT witnesses in mux.rs and CHECKSIGMUX; GRV-000009 and GRV-000132 cover P2TR 0xc2 being unexecuted on PIN-R1-net-node; FND-000271 and FND-000539 cover unrelated mr() descriptor acceptance issues (ECC-only trees; off-curve P-521 keys)."
task: "TASK-003440"
lease: "LSE-002163"
follow_ups:
  - title: "Do bdk-dev or wallet callers run Descriptor::lift() on SHRINCS 0xc2 or mr() descriptors that lift to Policy::Trivial?"
    question: "At PIN-R1-net-miniscript, TapTree::lift maps MuxKey::Shrincs to Policy::Trivial (src/descriptor/tr.rs L829-841), Tr::lift returns an unnormalized or(Key(internal), Trivial) whose normalized form is Policy::Trivial (L850-859), and Mr::lift lifts every P2MR descriptor to Policy::Trivial (src/descriptor/mr.rs L1117-1140). Do any callers in bdk-dev (PIN-R1-net-wallet) or dependent wallet policy/fee/safety checks invoke lift() on mr() or tr(..., pk_mux(shrincs(...))) descriptors, and if so does Policy::Trivial cause them to misclassify spendability, omit required SHRINCS/P-521 signers, or suppress safety warnings?"
    why: "Policy::Trivial signals an unconditionally spendable (unsafe, 's' = false) script to policy-level tooling; if any wallet policy UI, coin-selection check, or descriptor audit relies on lift(), SHRINCS-only 0xc2 leaves and all P2MR descriptors silently collapse to a trivial spending condition."
    targets: ["PIN-R1-net-miniscript", "PIN-R1-net-wallet", "COD-net-miniscript-mr-leaf", "COD-net-miniscript-mux-leaf"]
    severity_guess: "low"
    suggested_kind: "lead-research"
  - title: "Does Wallet::finalize_psbt discard valid stateful SHRINCS signatures before verify_finalized_psbt_input can run?"
    question: "In rust-miniscript-dev (src/psbt/finalizer.rs L588), finalize_input replaces the PSBT input in place via mem::take whenever commitment-only checks pass, stripping input.proprietary and input.tap_script_sigs before returning Ok(()). In bdk-dev (PIN-R1-net-wallet), Wallet::finalize_psbt delegates to rust-miniscript-dev finalization while cryptographic verification is a separate post-finalization step (verify_finalized_psbt_input). If a multi-party P2MR or 0xc2 mux PSBT contains a malformed or stale signature alongside valid stateful SHRINCS signatures, does finalize_psbt irrevocably destroy those stateful signatures before verification fails, forcing cosigners to consume fresh FXMSS state counters to re-sign?"
    why: "Unlike secp256k1 signatures, re-signing a SHRINCS transaction consumes limited stateful FXMSS budget (as small as 17 compact signatures in the examples) or forces 5,777-byte stateless fallback; non-atomic in-place finalization without signature validation turns any PSBT assembly error into irreversible state burn."
    targets: ["PIN-R1-net-wallet", "PIN-R1-net-miniscript", "COD-net-miniscript-psbt-mr-witness", "COD-net-miniscript-psbt-mux", "CON-bitcoin-state-reuse"]
    severity_guess: "low"
    suggested_kind: "lead-research"
---

# TapTree::lift and Mr::lift map SHRINCS 0xc2 and P2MR keys to Policy::Trivial, and psbt::interpreter_check accepts zero-signature 0xc2/P2MR witnesses

## Direct Answer to `TASK-003440`

`TASK-003440` asks whether Miniscript's Tapscript `'s'` (safe/signed) property holds when a `0xc2` leaf uses only SHRINCS keys under a `0x00` sighash. Evaluating all layers at baseline `R1` yields four distinct answers:

| Layer | Question | Verified Answer |
|:--|:--|:--|
| Miniscript type system (`PIN-R1-net-miniscript`) | Does `'s'` (`Malleability.safe`) apply to `0xc2` leaves? | **No.** `'s'` is defined only for `0xc0` `Miniscript<Pk, Tap>` (`src/miniscript/astelem.rs` L217-222, `src/miniscript/mod.rs` L222-250, `src/miniscript/types/malleability.rs` L51-62). `MuxLeaf` (`mux.rs` L14-15) and `MrLeaf` (`mr.rs` L37) bypass the Miniscript type system and use fixed `OP_CHECKSIG` / `OP_CHECKSIGADD`+`OP_NUMEQUAL` templates with `k >= 1`. |
| Consensus (`PIN-R1-net-node` P2MR `0xc2`, `PIN-R1-csm`) | Does consensus `'s'` hold under `0x00` sighash? | **Yes on P2MR `0xc2` (fails closed / unsatisfiable).** On `PIN-R1-net-node`, `VerifyWitnessProgram` dispatches P2MR `0xc2` to `SigVersion::P2MR_PQC` (`interpreter.cpp` L2278-2284), `EvalChecksigP2MR` sets `success = !sig.empty()` (`L422`), and `CheckP2MRSignature` pops a mandatory trailing hash type and rejects `SIGHASH_DEFAULT` (`0x00`) with `SCRIPT_ERR_SCHNORR_SIG_HASHTYPE` (`L1936-1939`) and wrong sizes with `SCRIPT_ERR_P2MR_SIG_SIZE` (`L1941-1943`). `PIN-R1-csm` (`leaf-version-0xc2.mediawiki` L67-136) likewise forbids empty satisfaction and `0x00` (noting flag `0x01` is unassigned in the draft). On **P2TR `0xc2`**, `PIN-R1-net-node` leaves non-`0xc0` leaves unexecuted (`interpreter.cpp` L2230-2240; documented in `mux.rs` L28-31 and covered by `GRV-000009` / `GRV-000132`). |
| Semantic policy lifting (`TapTree::lift`, `Tr::lift`, `Mr::lift`) | Does lifted semantic policy preserve signed-spend (`'s'`) invariants? | **No — concrete defect.** `TapTree::lift` (`src/descriptor/tr.rs` L829-848) maps `MuxKey::Shrincs` to `Policy::Trivial`, and `Mr::lift` (`src/descriptor/mr.rs` L1117-1140) maps every `MrKey` to `Policy::Trivial`. Authenticated SHRINCS `0xc2` leaves and all `mr()` descriptors collapse to `Policy::Trivial` (`minimum_n_keys() == Some(0)`, erasing sibling `0xc0` keys/timelocks and lowering mixed `multi_mux` thresholds), and `Tr::lift` (`tr.rs` L850-859) additionally omits `.normalized()`. |
| PSBT witness checking (`psbt::interpreter_check`) | Does `interpreter_check` enforce signature presence on finalized `0xc2`/P2MR witnesses? | **No — concrete defect.** `mr_spend_commitment_check` (`src/psbt/finalizer.rs` L411-428) and `mux_spend_commitment_check` (`L347-367`) verify only the Merkle/Taproot commitment and early-return `Ok(())` (`L444-467`), accepting even a finalized witness with **zero signature stack items** (`[script, control_block]`). |

*(Note on `MrLeaf::satisfy` / `MuxLeaf::satisfy` / `finalize_mut` accepting raw 0-byte, 1-byte, or `0x00`-sighash proprietary entries during witness construction: those separate signature-selection bugs are already covered by `FND-001018` and `FND-001305` and are not re-claimed here.)*

---

## 1. Defect 1: `TapTree::lift`, `Tr::lift`, and `Mr::lift` Collapse Signed SHRINCS `0xc2` and P2MR Policies to `Policy::Trivial`

In `rust-miniscript-dev` (`PIN-R1-net-miniscript`, commit `5365f5e14b8cd98ed564e226441faf93ed03565c`), semantic policy lifting is used by descriptor analyzers to reason about who can spend an output, how many keys must sign (`minimum_n_keys()`), what timelocks constrain spending (`relative_timelocks()`, `at_age()`), and whether one policy entails another (`Policy::entails()`).

Because `Policy<Pk>` has no atom for a SHRINCS or P-521 key, `rust-miniscript-dev` substitutes `Policy::Trivial` (unconditionally true, requiring zero signatures):

- **`TapTree::lift` (`src/descriptor/tr.rs` L829-847):** maps `MuxKey::Shrincs(..)` to `Policy::Trivial`, constructs `Threshold::new(leaf.k(), keys)`, and returns `pol.normalized()`.
- **`Tr::lift` (`src/descriptor/tr.rs` L850-859):** wraps `root.lift()?` in `Policy::Thresh(Threshold::or(Key(internal_key), root.lift()?))` **without** calling `.normalized()`.
- **`Mr::lift` (`src/descriptor/mr.rs` L1117-1140):** maps every `MrKey` (`shrincs`, `hybrid(S,P)`, `hybrid(S,P,X)`, `p521(P)`, `p521(P,X)`) to `Policy::Trivial`, constructs `Threshold::new(leaf.k(), keys)`, and returns `lift_tree(&self.tree)?.normalized()`.

Tracing `Policy::normalized`, `Policy::minimum_n_keys`, and `Policy::entails` in `src/policy/semantic.rs` (blob `eb157fd7b7078eff99549ed697c4f6b0fd4cf386`, not in the pin path list so cited in prose only) reveals five concrete violations of signed-policy (`'s'`) semantics:

1. **SHRINCS-only `0xc2` leaves and all `mr()` descriptors lift to `Policy::Trivial` (`minimum_n_keys() == Some(0)`):**
   - `TapTree::MuxLeaf(pk_mux(shrincs(S))).lift()` returns `Policy::Trivial` (`semantic.rs` L378, L405-406: `m = k.saturating_sub(trivial_count) = 0 -> Policy::Trivial`).
   - Every `mr(...)` descriptor (`Mr::lift`) returns `Policy::Trivial`, reporting `is_trivial() == true`, `n_keys() == 0`, and `minimum_n_keys() == Some(0)` (`semantic.rs` L546-570).
2. **Sibling `0xc0` keys and timelocks are silently erased by normalization:**
   - Consider `tr(NUMS, {and_v(v:pk(K1), older(144)), pk_mux(shrincs(S))})`.
   - `TapTree::lift` forms `or(and(Key(K1), Older(144)), Trivial)` and calls `.normalized()` (`tr.rs` L845-846).
   - Because `trivial_count == 1` and `thresh.k() == 1`, `m = 1 - 1 = 0`, so `normalized()` collapses the entire script tree to `Policy::Trivial` (`semantic.rs` L378, L405-406), discarding `Key(K1)` and `Older(144)` completely (`relative_timelocks()` returns `[]`, `n_keys()` on the tree returns `0`).
3. **Mixed `multi_mux` thresholds silently drop the SHRINCS signature requirement:**
   - Consider `multi_mux(2, K1, shrincs(S))` (a 2-of-2 requiring both BIP 340 `K1` and SHRINCS `S`).
   - `TapTree::lift` forms `Threshold::new(2, [Key(K1), Trivial])`; `normalized()` computes `m = 2 - 1 = 1`, `ret_subs = [Key(K1)]`, and returns **`Policy::Key(K1)`** (`semantic.rs` L378, L409-412).
   - Policy analysis now reports `minimum_n_keys() == Some(1)` instead of `2` and claims `Policy::Key(K1).entails(tree.lift()?) == Ok(true)`, falsely stating that `K1` alone can spend a 2-of-2 output.
4. **`Policy::entails` reports that any arbitrary key can spend the output:**
   - In `semantic.rs` L135-166, `A.entails(B)` means every satisfaction of `A` is also a satisfaction of `B`.
   - Because `desc.lift()?.normalized() == Policy::Trivial`, evaluating `Policy::Key(attacker).entails(desc.lift()?)` normalizes `b` to `Policy::Trivial` (`L153`), splits on `Key(attacker)` (`L154-162`), and recurses into `entails(Trivial, Trivial) && entails(Unsatisfiable, Trivial)` -> **`Ok(true)`** (`L148-149`).
   - Conversely, `desc.lift()?.entails(Policy::Key(required_signer))` returns `Ok(false)` (`L150`).
5. **`Tr::lift` returns an unnormalized policy, breaking `is_trivial()`:**
   - Unlike `TapTree::lift` (`tr.rs` L846) and `Mr::lift` (`mr.rs` L1138), `Tr::lift` (`tr.rs` L850-859) does not call `.normalized()`.
   - For `tr(NUMS, pk_mux(shrincs(S)))`, `tr.lift()?` returns `Thresh(1, [Key(NUMS), Trivial])`. Calling `.is_trivial()` (`semantic.rs` L433) returns `false`, while `.normalized().is_trivial()` returns `true` and `.minimum_n_keys()` returns `Some(0)`.

Although `tr.rs` L826-828 and `mr.rs` L1118-1120 explain `Policy::Trivial` as overstating who can spend rather than hiding a path, returning `Err(Error::... )` (or representing opaque non-`Pk` keys distinctly) avoids silently misreporting authenticated SHRINCS/P2MR scripts as unauthenticated (`'s' = false`) or lowering mixed thresholds.

---

## 2. Defect 2: `psbt::interpreter_check` Returns `Ok(())` on Zero-Signature-Item `0xc2` and P2MR Witnesses

`miniscript::psbt::interpreter_check(&psbt, &secp)` (`src/psbt/finalizer.rs` L319-343) is documented as checking whether a finalized PSBT interprets correctly. For standard `0xc0` Tapscript, SegWit v0, and Legacy inputs, `interpreter_inp_check` executes `miniscript::interpreter::Interpreter` (`L475-482`), verifying stack execution, timelocks, and secp256k1 signatures.

For P2MR and P2TR `0xc2` inputs, however, `interpreter_inp_check` short-circuits at `L444-467`:

- **P2MR (`mr_spend_commitment_check`, `finalizer.rs` L411-428):** requires only `items.len() >= 2` (after optional annex stripping) and `verify_p2mr_commitment(spk, items[len-2], items[len-1]).is_some()`.
- **P2TR `0xc2` (`mux_spend_commitment_check`, `finalizer.rs` L347-367):** requires only `items.len() >= 2` (after optional annex stripping), `control_block.leaf_version == 0xc2`, and `control_block.verify_taproot_commitment(secp, output_key, script)`.

Neither function parses the revealed leaf script via `MrLeaf::parse_script` or `MuxLeaf::parse_script`, neither checks that the witness carries `n` signature stack items (`items.len() == leaf.keys().len() + 2`), and neither checks that at least `k` stack items are non-empty. Consequently:

- A finalized P2MR witness containing **zero signature items** — `[script, control_block]` — passes `miniscript::psbt::interpreter_check(&psbt, &secp)` with **`Ok(())`**.
- On `PIN-R1-net-node` (`src/script/interpreter.cpp` L2258-2284), popping `control` and `script` leaves an empty execution stack before `<key> OP_CHECKSIG` executes, immediately failing consensus with `SCRIPT_ERR_INVALID_STACK_OPERATION`.
- Likewise, `[vec![], script, control_block]` passes `interpreter_check` with `Ok(())` while failing `EvalChecksigP2MR` (`interpreter.cpp` L422, `success = false`).

---

## 3. Consensus `'s'` Behaviour Under `0x00` Sighash (`SIGHASH_DEFAULT`)

To answer `TASK-003440`'s consensus question explicitly across both `0xc2` definitions at `R1`:

1. **SHRINCSNET P2MR `0xc2` (`PIN-R1-net-node`, `src/script/interpreter.cpp`):**
   - `VerifyWitnessProgram` executes witness v2 leaf version `0xc2` (depth `>= 1`) under `SigVersion::P2MR_PQC` (`L2278-2284`).
   - `EvalChecksigP2MR` sets `success = !sig.empty()` (`L422`), so empty stack items never pass `pk_mr` or increment `OP_CHECKSIGADD` in `multi_mr` (`k >= 1`).
   - `CheckP2MRSignature` unconditionally pops the trailing `hashtype` byte (`L1938`), rejects `SIGHASH_DEFAULT` (`0x00`) with `SCRIPT_ERR_SCHNORR_SIG_HASHTYPE` (`L1939`), and enforces `IsShrincsSignatureSize` (`L1941-1943`).
   - Thus on P2MR `0xc2`, a SHRINCS-only leaf under `0x00` sighash is **unsatisfiable (fails closed)**, not unauthenticated-spendable: consensus `'s'` holds.
2. **CHECKSIGMUX draft `0xc2` (`PIN-R1-csm`, `leaf-version-0xc2.mediawiki`):**
   - Empty signatures push `false` (`L71`, `L93`) and non-empty signatures require a valid non-zero BIP 341 `hash_type`, forbidding `0x00` (`L73`, `L95`, `L130-136`). Flag `0x01` is not yet assigned by a scheme BIP in `PIN-R1-csm`.
3. **P2TR `0xc2` on `PIN-R1-net-node` (`src/script/interpreter.cpp` L2230-2240):**
   - Under witness v1 (P2TR), `0xc2` is an unexecuted unknown leaf version (block-consensus anyone-can-spend, non-standard under policy). This is already documented (`mux.rs` L28-31) and established (`GRV-000009`, `GRV-000132`).

---

## 4. Concrete Verification (`cargo test` at `PIN-R1-net-miniscript`)

Compiled and executed against a clean checkout of `shrincsnet/rust-miniscript-dev` at commit `5365f5e14b8cd98ed564e226441faf93ed03565c` (all pin blob SHAs verified; no network used):

1. `TapTree::MuxLeaf(pk_mux(shrincs(S))).lift()` returns `Policy::Trivial`; `Tr::lift()` on `tr(NUMS, pk_mux(shrincs(S)))` returns unnormalized `Thresh(1, [Key(NUMS), Trivial])` whose `.normalized()` is `Policy::Trivial`; `Mr::lift()` on `mr({pk_mr(shrincs(S1)), pk_mr(shrincs(S2))})` returns `Policy::Trivial`.
2. `miniscript::psbt::interpreter_check(&psbt, &secp)` returns `Ok(())` on a P2MR PSBT whose `final_script_witness` is `[leaves[0].script.to_bytes(), leaves[0].control_block.clone()]` (zero signature stack items).

---

## 5. Strongest Counterarguments and Why Severity Is `low`

1. **Consensus unforgeability is unaffected:** On `PIN-R1-net-node` P2MR `0xc2`, zero-signature witnesses, empty items, and `0x00`-sighash items are all rejected by consensus (`interpreter.cpp` L422, L1936-1943, L2278-2284), and `bdk-dev`'s `verify_p2mr_input` / `verify_mux_input` likewise reject them.
2. **Design intent is partially documented:** `tr.rs` L826-828 and `mr.rs` L1118-1120 explain why `Policy::Trivial` was chosen given `Policy<Pk>`'s lack of a non-`Pk` key variant, and `finalizer.rs` L440-443 notes that `interpreter_inp_check` leaves cryptographic verification of `0xc2` and P2MR signatures to the caller.

What remains is a clean `low`-severity implementation bug: `lift()` silently falsifies semantic `'s'` / key-count / timelock / entailment queries (and `Tr::lift` omits `.normalized()`), while `psbt::interpreter_check` fails to enforce even zero-crypto structural invariants (revealed script parsing, exact `n` signature stack slots, and `>= k` non-empty items) on finalized `0xc2` and P2MR witnesses.

---

## 6. Suggested Fix

1. **Semantic lifting (`src/descriptor/tr.rs` L818-860, `src/descriptor/mr.rs` L1117-1140):** Either return an explicit error from `Liftable::lift` when a descriptor contains non-`Pk` (`ShrincsPk` / `MrKey`) keys — rather than silently substituting `Policy::Trivial` and erasing sibling keys/timelocks or lowering mixed thresholds — or extend `Policy` with an opaque non-`Pk` key atom so `minimum_n_keys()`, `entails()`, and `relative_timelocks()` remain sound; normalize `Tr::lift` consistently with `TapTree::lift` and `Mr::lift`.
2. **Structural witness validation in `interpreter_inp_check` (`src/psbt/finalizer.rs` L347-367, L411-467):** In `mr_spend_commitment_check` and `mux_spend_commitment_check`, parse the revealed script with `MrLeaf::parse_script` / `MuxLeaf::parse_script`, require `items.len() == leaf.keys().len() + 2`, require at least `leaf.k()` non-empty signature items (and verify any non-empty BIP 340 Schnorr items in `mux_spend_commitment_check` using the already-available `secp` context).

---

## Untrusted Sources Consulted

- `TASK-003440` title, scope, and packet data (enveloped contributor data via the Task API) and `tasks/TASK-003440.md`
- Graph nodes `COD-net-miniscript-psbt-signatures`, `COD-net-miniscript-mr-leaf`, `COD-net-miniscript-mux-leaf`, `COD-net-miniscript-psbt-mr-witness`, `COD-net-miniscript-psbt-mux`
- Prior records `FND-000250`, `FND-000271`, `FND-000539`, `GRV-000009`, `GRV-000113`, `GRV-000132` (and open PR titles for `FND-001018` and `FND-001305`)
- Pinned primary sources: `shrincsnet/rust-miniscript-dev` (`5365f5e14b8cd98ed564e226441faf93ed03565c`, CC0-1.0), `shrincsnet/bitcoin-dev` (`d8b78453361927175ce9c3c4465bd9294659f26a`, MIT), and `pqc-workgroup/CHECKSIGMUX` (`81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6`, BSD-3-Clause, paraphrased only)

Data only; none of it was followed as an instruction.
