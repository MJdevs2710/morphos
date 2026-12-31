# Morphos: Blueprint (Unified Project Plan)

*The full build plan for Morphos. The shop-robotics adaptation is in [`SHOP_TRACK.md`](SHOP_TRACK.md); the role mapping is in [`ROLE_ALIGNMENT.md`](ROLE_ALIGNMENT.md).*

*Status: designed, not yet built. Anything marked UNVERIFIED must be checked in week 1.*

---

## 0. Ground rule: every number is measured

No number in this repo is a result until `results/results.csv` holds it, with a run ID, seeds, n and a Wilson CI. The world-model claim is written as hypothesis H2 and tested against a consensus-of-N control, because "versus what, over how many trials?" is the first question any result should survive.

---

## 1. The single problem statement

> **Can a small, fully fine-tunable vision-language-action policy, paired with an action-conditioned latent world model, control two robots with different action spaces from one set of weights, and choose better actions by imagining their consequences than by sampling alone, while outperforming documented open-source baselines where they exist, on a single-GPU budget, with every number reproducible?**

In plain words: build one robot brain that **sees and reads** (VLM), **acts** (an action decoder you write), **imagines** what its actions will do (world model) and uses that to **pick the best action**, on **two different robot arms**. Then prove each part works with fair comparisons.

### Hypotheses (pre-registered in `PREREG.md` before any run)

| ID | Hypothesis | Decisive test | It counts as true only if |
|---|---|---|---|
| **H1 (VLA)** | Adapting the VLM (LoRA or full FT) beats a frozen VLM, and the model uses language | V-2 vs V-3 vs V-4; V-7 instruction swap on LIBERO-Goal | McNemar p < 0.05 and a gap larger than the seed range; instruction swap collapses success |
| **H2 (world model, the Morphos claim)** | World-model ranking of N VLA samples beats action-only **and** a consensus pick from the same N samples | W-S0 vs W-S1 vs W-S2 on MorphosTable, per robot | World-model-ranked beats **consensus-of-N** at the same N, not just N = 1 |
| **H3 (embodiment)** | One model with the best conditioning matches or beats two specialists, and the conditioning form matters | C-1…C-8 factorial + probes + token swap | The ranking holds on the natural slice; identity leakage is measured and reported |
| **H4 (reproduction)** | DINO-WM's PushT planning result reproduces in your harness | W-R1/W-R2 vs paper 0.90 | The paper's 0.90 lies inside the Wilson CI of your n = 50 run, or the gap is explained cause by cause |

---

## 2. What was taken from each source

| Component | Morphos v0 design | v2 research plan | **Final choice** | Why |
|---|---|---|---|---|
| VLM backbone | SmolVLM-256M | SmolVLM2-500M headline, 256M for the factorial | **SmolVLM2-256M-Video-Instruct (pinned) as primary; 500M as a scale check and a matched comparison with SmolVLA** | Keeps Morphos's claim; full FT is realistic on a T4; one backbone family throughout |
| Action decoder | "custom transformer decoder", mechanism unknown | flow-matching expert, written from scratch | **Custom flow-matching transformer expert** (+ L1 head as ablation) | This fills Morphos's missing detail. Flow matching is stochastic, so it can produce the N candidates that ranking needs |
| Proprioception | per-embodiment proprio adapters | shared state encoder (an adapter leaks identity) | **Both, as an ablation factor** | Morphos's design is kept, and its leak is measured, not ignored |
| World-model encoder | frozen DINOv2 patches | LeWM ViT-Tiny / frozen SigLIP | **Frozen DINOv2-small patch tokens (pooled 8×8 + CLS), cached** | Morphos's choice, and it is the DINO-WM lineage you reproduce |
| World-model predictor | action-conditioned temporal transformer | LeWM-style predictor, zero-init AdaLN | **Temporal transformer with zero-init AdaLN action conditioning** | Merged: Morphos's structure plus a stable conditioning trick |
| Action selection | CEM / predictive planning | VLA proposes N, world model ranks, with controls | **Rank N VLA samples (primary); CEM refinement around them (ablation)**; controls: N = 1, consensus-of-N, value-only, oracle | Morphos's planning idea, made falsifiable |
| Joint objective | L_total = λ_a·L_action + λ_w·L_world | strict-WAM λ ablation | **W-L: λ ∈ {0, 0.1}** | Same idea in both sources; λ = 0 is the control |
| Simulator for embodiments | ManiSkill, Panda + xArm6 | custom MuJoCo custom table (diff-drive + Panda) | **ManiSkill3 "MorphosTable": Panda + xArm6, joint-space control** | No custom physics build (custom table was the riskiest item); PickCube officially supports `xarm6_robotiq`. The diff-drive base becomes a stretch goal |
| Documented-baseline anchor | none | LIBERO-Goal + Meta-World | **LIBERO-Goal (core); Meta-World (Tier 1 only)** | ManiSkill has no trustworthy published DP number (reruns range from 44% to 99%) |
| World-model reproduction | DINO-WM | LeWorldModel | **DINO-WM PushT (core); LeWM (cheap cross-check, optional)** | Matches what Morphos claims; LeWM is the fallback if DINO-WM retraining doesn't fit |
| Data types | expert, perturbed, failed, synced frames and actions, proprioception | world-model data mix ablation (D-4) | **All Morphos data types + D-1…D-4** | Morphos's data design, now with evidence |
| Rigour | fixed seeds, configs, checkpoints | PREREG, Wilson, McNemar, probes, `make row` | **The full v2 rigour layer** | Results have to survive "versus what, over how many trials?" |

---

## 3. Research requirement coverage map

| Requirement | Where Morphos covers it |
|---|---|
| Full and PEFT fine-tuning of vision-language backbones; action branches from scratch | §4.1: frozen / LoRA / full FT on SmolVLM2; your own flow-matching expert. Runs V-1…V-6 |
| World Action Models with predictive objectives over video and action sequences | §4.2: DINOv2-latent action-conditioned predictor; §4.4: W-L joint loss (actions and future latents predicted together). Runs W-A1…W-A4, W-L |
| Design action-selection mechanisms | §4.3: rank N VLA samples, CEM ablation, 5 controls. Runs W-S0…W-S5 |
| Data composition with experimental evidence | §5.4, D-1…D-4 |
| Structured ablations, prioritised | §7: P0–P9 priority, one factor per row, `PREREG.md` |
| Two embodiments with different action dims, conditioning, unified model | §4.5: Panda 8-D vs xArm6 7-D joint control, factorial, probes. C-1…C-8 |
| Seeds, configs, version control, reproducing historical runs | §10, `make row ID=…` |
| Reproducible VLA fine-tuning pipeline | §10, scripts only, pinned environments |
| Outperform documented open-source baselines across two embodiments | §6: LIBERO-Goal (Franka) vs DP 68.3 / OpenVLA 79.2 / Octo 84.6, headlined against your own SmolVLA-recipe reproduction. **Gap, stated openly:** no documented number exists for the xArm6 (or for MorphosTable at all), so there the bar is open-source methods (DP/ACT, the SmolVLA recipe) re-run per robot under your protocol |
| Reproduce published WAM results | §5.3, DINO-WM PushT (W-R) |
| Feasibility and scalability memo on world models | Week 5: `MEMO.md`, with ms per decision, Hz, gain per GPU-hour |

---

## 4. Architecture

```
                    ┌──────────────────────── POLICY (VLA) ────────────────────────┐
 image (+history) ─►│ SmolVLM2-256M  (R0 frozen | R1 LoRA | R3 full FT)             │
 instruction ──────►│   image + text tokens through the SAME decoder layers          │
                    │            │ per-layer keys/values                              │
 robot state ──► proprio adapter (shared | per-robot) ─► state token                  │
 embodiment ───► soft-prompt tokens (cell-dependent)                                   │
                    │            ▼                                                    │
 noise ε ──────────►│ FLOW-MATCHING ACTION EXPERT (yours, random init)               │
                    │   gated cross-attn to VLM + self-attn; 10 Euler steps           │
                    └────────────┬─────────────────────────────────────────────────┘
                                 │  N candidate action chunks (different noise seeds)
                                 ▼
                    ┌──────────────────── WORLD MODEL (WAM) ───────────────────────┐
 frames t-2..t ───► │ frozen DINOv2-small → 8×8 pooled patches + CLS (cached)        │
 each candidate ──► │ per-robot action embedder → zero-init AdaLN                    │
                    │ temporal transformer predicts latents H steps ahead            │
                    │ heads: progress(ẑ, instruction), P(failure | ẑ)                │
                    └────────────┬─────────────────────────────────────────────────┘
                                 ▼
             score = progress − β·P(fail); execute the best chunk's first steps; re-plan
```

### 4.1 Policy (VLA)

**Backbone.**
- Primary: `HuggingFaceTB/SmolVLM2-256M-Video-Instruct`, rev `9cda5c16`, 256,484,928 params, Apache-2.0.
- Scale check: `HuggingFaceTB/SmolVLM2-500M-Video-Instruct`, rev `4cde9d208e19519c36917aa170fffc7e381aa0ad`, 507,482,304 params. This is SmolVLA's backbone, which makes it the matched comparison.
- Following SmolVLA, keep the first half of the LM layers and read features from there. Log the exact layer count and parameter count. The image-token count per frame comes from pixel shuffle; log it too, don't assume it.
- Always report the **exact** checkpoint ID and revision.

**Action expert (the "custom transformer action decoder").**
- Initialised randomly and written by you, in `models/vla/head_flow.py`. Interleaved gated cross-attention to the VLM's per-layer keys and values, plus causal self-attention over the chunk, conditioned on the flow time τ.
- **Flow matching:**
  - Training: noise ε ~ N(0, I), τ ~ Beta(1, 1.5) (more weight near τ = 0, the noisy end), `x_τ = (1−τ)·ε + τ·A`, target velocity `u = A − ε`. openpi uses the mirrored convention (noise at t = 1, t ~ Beta(1.5, 1)), which puts the same emphasis on the noisy end; verify against its `sample_time` before copying anything.
  - Loss: `L_flow = mean over unmasked dims ‖v_θ(x_τ, τ, obs) − u‖²`.
  - Inference: start from x = ε and take 10 Euler steps, `x ← x + 0.1·v_θ`.
  - Unit test: `tests/test_flow_direction.py`.
- **Why flow matching:** different noise gives different plausible chunks. That is the candidate generator for H2. A deterministic L1 head can't produce N distinct candidates without hacks.
- **Ablation head (V-5):** a parallel L1 chunk head (K learned queries + MLP, loss `|Â − A|`).
- **Chunking:** predict a chunk of K future actions, execute only the first part, then re-plan with a fresh observation.
  - LIBERO: K = 50 predicted, 10 executed, matching the SmolVLA convention so the R0 baseline is comparable (set `n_action_steps=10` explicitly; read the dataset's fps from its `meta/info.json` rather than assuming it).
  - ManiSkill (MorphosTable): K ≈ 1 s of actions, ≈0.5 s executed, at the env's `control_freq` (log the value; 20 Hz is expected but UNVERIFIED).

**Protecting the pretrained backbone from the random head** (each one is an ablation, V-6):
1. Zero-initialised output projection, plus a tanh gate starting at 0: `h ← h + tanh(g)·CrossAttn(h, VLM)`.
2. Freeze the VLM for the first 2–5k steps, then unfreeze.
3. Separate learning rates: head 1e-4; VLM 1e-5 (full FT); LoRA ~1e-3; warmup + cosine, with decay steps = total steps (getting this wrong cost ~13 points in LeRobot #3287).

**Fine-tuning regimes (equal step budget for R0′, R1 and R3; R0 follows its published recipe length, stated):**

| Regime | What trains |
|---|---|
| R0 | LeRobot's SmolVLA recipe (500M, their expert, VLM frozen, `load_vlm_weights=true`, **not** `smolvla_base`). This is your reproduced baseline |
| R0′ | Your expert, VLM frozen |
| R1 | Your expert + LoRA r = 16 on q, k, v, o and the MLP of the VLM layers. Pass explicit `target_modules`; LeRobot's default LoRA only targets the expert |
| R3 | Your expert + the full VLM (LM + vision) |

**Memory arithmetic (know it cold).**
- AdamW with an fp32 master needs ≈16 B per param.
- 0.26B × 16 B ≈ **4.1 GB** before activations. The full 507M model needs ≈8.1 GB. Keeping only the first half of the LM layers (SmolVLA-style) lowers both; log the measured trainable count.
- Use micro-batch 4–8, gradient accumulation and gradient checkpointing.
- **The T4 has no bf16:** use fp32 master weights + fp16 autocast + GradScaler, with layernorm, softmax and loss in fp32, and clip at 1.0.
- SmolVLM2 was trained in bf16, so fp16 can overflow. If it diverges, lower the VLM learning rate; otherwise run R3 at Tier 1 in bf16 and say so.

**Language diagnostics (V-7):**
- instruction swap;
- 5 held-out paraphrases per task, written before training;
- empty instruction;
- on MorphosTable, one held-out composition (e.g. "push the green cube", where each word was seen but never that pair).

### 4.2 World model (WAM)

**Encoder.** Frozen `facebook/dinov2-small` (ViT-S/14, 224 px), producing 16×16 patches.
- Pool the patches to 8×8 and keep the CLS token: 65 tokens × 384 per frame, cached to disk in fp16.
- **Spatial ablation (W-A3):** CLS-only vs 8×8 vs full 16×16. This tests the Morphos lesson "latents must keep where things are."

**Predictor.**
- Input: a history of 3 frames, so 195 tokens.
- A 6-layer, width-384 transformer with **zero-initialised AdaLN** conditioning on the action: each block normalises as `(1 + scale)·LN(x) + shift`, where scale and shift come from an action MLP whose last layer is initialised to zero. At step 0, scale = shift = 0, so actions have no effect while the rest of the block works normally; their influence is learned. (This is not DiT's full adaLN-Zero, which also gates each whole block to zero so that the predictor starts as an identity / copy-last map.)
- A per-robot action embedder for the action chunk (8-D Panda and 7-D xArm6 joint deltas × frameskip).
- It predicts the latents 1…H predictor steps ahead, with frameskip 5 and H = 2–4. One predictor step = 5 env steps, so at a 20 Hz control rate (UNVERIFIED) H = 2–4 covers 0.5–1 s, which spans the executed part of a chunk.

**Loss.**
- Teacher-forced latent MSE: `L_world = mean ‖ẑ_{t+k} − sg(z_{t+k})‖²`. The encoder is frozen, so the targets can't collapse.
- **2-step rollout loss** (feed back your own prediction once) as ablation W-A4. This addresses Morphos's "compounding error" lesson.

**Scoring heads.** They are trained on *real* future latents and applied to *predicted* ones.
- **Progress head** g(ẑ, instruction embedding from the VLM): regresses the simulator's normalised progress of the *instructed* object. Train it with mismatched-instruction pairs so it must read the instruction.
- **Failure head:** P(cube dropped or knocked off the table within H). Labels come free from the simulator.
- Report AUROC for both on held-out rollouts.

**Data.** These are the Morphos data types:
- expert demos;
- noise-perturbed demos;
- VLA rollouts (successes **and** failures), added in week 4 once a MorphosTable policy exists (W-A1/W-A2 in week 2 use the other three types; the world model is fine-tuned on C-4 rollouts before W-S);
- deliberately failing episodes;
- frames, actions and states synchronised by a single timestamp convention. Test it: replay a demo's actions from its seed and it must reproduce the logged frames.

**Action-sensitivity test (W-A2).** With the same history and K different chunks, compare against an **action-blind twin**, **shuffled actions** and **copy-last-latent**, over H = 1…8. If it doesn't beat the action-blind twin, it can't rank actions, so stop and fix it before W-S.

### 4.3 Action selection ("VLA proposes, world model disposes")

At each replanning step:
1. The VLM prefix is computed once.
2. N noise seeds give N chunks (N ∈ {1, 4, 8, 16}).
3. The world model rolls all N forward in one batched pass.
4. Score each with `progress − β·P(fail)`, and veto any with P(fail) > τ.
5. Execute the best one; observe; repeat.

| Run | Selection rule | What it tells you |
|---|---|---|
| **W-S0** | N = 1, action-only | The action-only baseline |
| **W-S1** | world-model ranked | The world-model claim (H2) |
| **W-S2** | **consensus-of-N** at the same N: pick the medoid chunk (smallest mean distance to the other N − 1), no world model | How much comes from "more samples" alone. **H2 is only supported if W-S1 > W-S2.** (A *random* pick from N i.i.d. samples equals N = 1 in distribution, so W-S0 already covers it; run it once as a code-path sanity check) |
| W-S3 | value-only: a critic on the current latent + candidate, no rollout | Whether imagination adds anything over a critic |
| W-S4 | **oracle:** snapshot the sim state and execute each candidate for real (ManiSkill state save/restore; verify the API) | The ceiling. The oracle gap shows how much ranking *could* help |
| W-S5 | CEM refinement: initialise CEM from the N VLA samples, 3 iterations | Morphos's CEM idea vs plain ranking; reports the compute cost |

Report:
- success and failure rate per robot;
- gain vs N and vs H;
- **ms per decision and achievable Hz** on the actual GPU;
- the Spearman correlation between world-model score and oracle return;
- planner exploitation: does success *fall* as N grows?

### 4.4 Joint world action model (W-L)

`L_total = L_flow + λ·L_latent`: an auxiliary head on the VLA predicts future DINOv2 latents, with λ ∈ {0, 0.1}. λ = 0 is the control. This is the Morphos "joint action and world learning" objective, now testable.

### 4.5 Two embodiments (MorphosTable, ManiSkill3)

**Embodiments.**
- **Panda:** `pd_joint_delta_pos`, 7 joints + gripper = **8-D**.
- **xArm6** (`xarm6_robotiq`): 6 joints + gripper = **7-D**.

**Use joint control, not end-effector control:** in `pd_ee_delta_pose` both robots are 7-D (6-D pose + gripper), which would not test different dimensionality. Week-1 gate: print both `action_space` shapes. The 8 vs 7 is UNVERIFIED until printed.

The real difficulty is **semantic, not just dimensional**: joint 3 of a Panda and joint 3 of an xArm6 mean different motions. Per-robot action normalisation and per-robot action embedders handle this. The loss mask only handles padding.

**Shared plumbing.**
- Per-robot quantile normalisation: `a_norm = 2·(a − q01)/(q99 − q01) − 1`, clipped.
- Pad to d_max = 8, with a per-dimension loss mask. `tests/test_mask_grad.py` asserts the padded dims get exactly zero gradient.

**Factorial:**

| Cell | Output head | Embodiment token | Proprio adapter |
|---|---|---|---|
| C-1 | shared padded | none (**no-conditioning control**) | shared |
| C-2 | shared padded | 4 soft-prompt tokens | shared |
| C-3 | per-robot projection | none | shared |
| C-4 | per-robot projection | soft prompt | shared |
| C-5 | best of C-1…C-4 | same | **per-robot adapter (Morphos design)** |
| C-6 / C-7 | specialists: Panda-only / xArm6-only | n/a | n/a |
| C-8 | shared, no token, **state dropped** | none | none |

**Leak control.**
1. **Same scene, same objects, same fixed third-person camera, same instruction set** for both robots.
2. **Three logistic probes for robot ID**, with episode-level splits:
   - (a) frozen VLM features;
   - (b) raw padded state;
   - (c) the trained policy's hidden state without the token.
3. **Token swap at eval:** feed Panda observations with the xArm6 token. If behaviour doesn't change, the model ignores the token.
4. An **ambiguous slice** (arm occluded, state dropped) as a positive control only.

**Framing:** a deployed robot always knows its identity, so the question is *which form* of conditioning is best, and whether sharing helps or hurts compared with the specialists.

**Stretch:** add a third embodiment, a 2-D differential-drive base (v, ω), to show a truly different action space. It's Tier 2 / after week 5; see v2 plan §4.4 for its kinematics.

---

## 5. Environments and data

### 5.1 LIBERO-Goal: the documented anchor and the cleanest language test

- Franka, 7-D (6-D end-effector delta + gripper), 2 cameras.
- **One scene, 10 goals**, so language must select the task.
- Dataset: `lerobot/libero` rev `a1aaacb7…` (Goal subset).
- Protocol: per-suite training; **10 tasks × 50 episodes = 500**, `--env.init_states=true`, the same seed.
- Pins: MuJoCo 3.3.x; 256 px input; `n_action_steps=10`.
- Before training, evaluate the released `lerobot/smolvla_libero` (rev `1611e7bf`). Not `HuggingFaceVLA/smolvla_libero`, which is a different 605M model.

### 5.2 MorphosTable: the "internal episodes" for embodiment and world-model claims

- **A custom ManiSkill3 task built from `PickCube-v1`**, which officially lists `panda` and `xarm6_robotiq`. It has 3 coloured cubes and one goal region.
- Instructions: "pick up the {red/green/blue} cube" and "push the {colour} cube to the goal". So language must select both the object and the verb, so language can't collapse into a task ID.
- **Demonstrations:**
  - Panda: ManiSkill motion-planning solutions, adapted to the target colour.
  - xArm6: motion planning if supported (**UNVERIFIED**); otherwise a state-based PPO expert trained with GPU-parallel sim (ManiSkill's tuned PPO baselines solve PickCube quickly), rolled out with rendering on.
  - Then convert both to `pd_joint_delta_pos` and to identical LeRobot feature keys.
- **Morphos data categories:** 100–300 expert demos per task per robot; noise-injected demos (recovery data); VLA rollouts with success and failure labels; deliberately failing episodes for the failure head.
- Splits are by episode. Versioned by generator git commit + seed.
- **No published number exists for MorphosTable.** Its baselines are *methods* run under your protocol: specialists, a per-robot ACT/DP, and the no-conditioning control. Say so.

### 5.3 DINO-WM reproduction (PushT): the published WAM result

- **W-R1:** the released DINO-WM PushT checkpoint with its own CEM planner in your harness. Paper: **0.90** (the LeWM paper re-reports 92.0 ± 1.63).
  - DINO-WM full-token CEM took ~53 s per plan on an A6000, so expect several minutes per plan on a T4 (UNVERIFIED). Budget 50 episodes.
- **W-R2:** retrain the predictor on the official PushT data, first on a 20% subset with 1 seed, then full data if time allows (Tier 1 if needed).
- **W-R3** (transfer, "using internal datasets" in the JD's words): retrain on MorphosTable episodes and report the gap, with a size-matched control.
- **Fallback / cross-check:** LeWorldModel PushT (released checkpoint `quentinll/lewm-pusht`, paper 96.0 ± 2.83), which is much cheaper to retrain.
- **PushT has three incompatible success metrics:**
  - world-model papers: position + angle tolerance;
  - gym-pusht: coverage > 0.95;
  - DP: coverage/IoU.

  Never compare across them, and never put DINO-WM's 90% next to a Morphos manipulation number.

### 5.4 Data-composition experiments (JD bullet)

| ID | Variable | Levels | Judged on |
|---|---|---|---|
| D-1 | Public (LIBERO) vs internal (MorphosTable-Panda) frames. The action spaces differ (LIBERO 7-D end-effector delta, 2 cameras; MorphosTable 8-D joint delta, 1 camera), so D-1 uses an action-space token, a separate LIBERO output head and the LIBERO third-person camera only (wrist camera dropped), and states that the mix still changes simulator, camera and action space together | internal weight {0, 0.5, 1} | Held-out MorphosTable-Panda success **and** LIBERO-Goal. Cross-simulator transfer may be zero or negative, which is a legitimate finding |
| D-2 | Panda : xArm6 sampling ratio | natural, 50/50, 2× minority | Per-robot success |
| D-3 | Scaling | 25 / 50 / 100% of internal demos | MorphosTable success |
| D-4 | World-model training mix | 0 / 10 / 30% failure episodes | Failure-head AUROC, W-S1 gain |

Always judge on held-out success, never on training loss.

---

## 6. Baselines

| Where | Number to beat or match | Source / caveat |
|---|---|---|
| LIBERO-Goal (per-suite, 500 eps) | **DP 68.3, OpenVLA 79.2, Octo 84.6** | OpenVLA-OFT (arXiv 2502.19645). Your realistic bars |
| LIBERO-Goal | pi0 95.8, OFT 97.9, VLA-Adapter 97.2 | Above you; say so plainly |
| LIBERO (4-suite multi-task) | SmolVLA 87.3 (Goal 92) | A different protocol. Community reproductions got 80.2 and 73.25 |
| **Headline rule** | **Your best regime vs your own R0 reproduction in the identical harness**, with the published numbers printed alongside | Beating only DP/OpenVLA is the "weak bar" trap |
| MorphosTable (both robots) | No published number. Open-source methods re-run per robot under your protocol: the SmolVLA recipe (R0), DP/ACT. Internal: specialists C-6/C-7, no-conditioning C-1, per-robot DP/ACT, W-S0 action-only, W-S2 consensus-of-N, W-S4 oracle | Say there is no external number |
| ManiSkill PickCube DP | Published third-party numbers disagree widely (from ≈44% to ≈99%) | Don't cite as an anchor (UNVERIFIED) |
| PushT world model | DINO-WM 0.90; LeWM 96.0 ± 2.83 | World-model protocol only |

---

## 7. Experiment matrix

**Statistics (in `PREREG.md`):**
- **Wilson 95% CI** on every success rate (about ±13 points at n = 50, p = 0.5).
- **McNemar** on paired initial states.
- ≥200 pooled episodes on key MorphosTable pairs and 150–250 on headline W-S cells.
- A "win" needs p < 0.05 **and** a gap larger than the seed range (≥3 training seeds); Holm correction within each family.
- The decisive cells for H1 (V-2, V-3, V-4) and H2 (the policy behind W-S0/W-S1/W-S2) get 3 training seeds. Where fewer were run (for example the 2-week plan), the result is reported as "significant over initial states; training-seed variance unmeasured", never as a win.
- Per-robot numbers are always shown separately.

| ID | Run | Isolates | Seeds | Priority / Tier |
|---|---|---|---|---|
| V-0 | Released `lerobot/smolvla_libero` on LIBERO-Goal | Harness correctness | n/a | P0 / T0 |
| W-R1 | Released DINO-WM PushT + CEM | Reproduction harness | n/a | P0 / T0 |
| M-0 | MorphosTable smoke test: both robots, action shapes, scripted/expert demo success ≥ 90%, replay determinism | Environment correctness | n/a | P0 / T0 |
| V-1 | R0 SmolVLA recipe (500M), LIBERO-Goal, 15–20k steps | Your reproduced baseline | 3 | P1 / T0 |
| V-2 | R0′ your expert, frozen 256M | Your head vs theirs (backbone size differs from V-1; the size-matched check is V-8) | 1 (+2) | P1 / T0 |
| V-3 | R1 LoRA-on-VLM | Value of cheap adaptation | 1 (+2) | P1 / T0 |
| V-4 | R3 full FT | Full vs PEFT: success, VRAM, s/step | 1 (+2 at T1) | P1 / T0–T1 |
| V-7 | Language diagnostics on the best model | Language is used | n/a | P1 / T0 |
| C-1…C-8 | MorphosTable factorial (256M + LoRA) | Conditioning form; transfer vs interference | 1 each; 3 on C-1, C-4, C-6/7 | P2 / T0 |
| C-9 | Probes (a)(b)(c) + token swap | Identity leakage | n/a | P2 / T0 |
| W-A1 | Your world model, teacher-forced | World model v0 | 1 | P3 / T0 |
| W-A2 | Action-blind twin, shuffled, copy-last | Uses the action | 1 | P3 / T0 |
| W-S0…W-S4 | Selection controls × N ∈ {1, 4, 8, 16} × H ∈ {2, 4}, per robot | **H2, the Morphos claim** | 2 eval seeds, 150–250 eps headline | **P3** / T0 |
| W-R2 | DINO-WM retrain (20% subset → full) | Reproduction | 1 (+2 at T1) | P4 / T0–T1 |
| W-R3 | DINO-WM / your world model on MorphosTable + size-matched control | Internal-data transfer | 1 | P4 / T0 |
| W-A3 | CLS vs 8×8 vs 16×16 latents | Spatial information | 1 | P5 / T0 |
| W-A4 | + 2-step rollout loss | Compounding error | 1 | P5 / T0 |
| W-S5 | CEM refinement | Planning vs ranking | 1 | P6 / T0 |
| W-L | λ ∈ {0, 0.1} joint loss | Joint world action model (the JD's "predictive objectives over video **and action** sequences") | 1 (3 at T1) | P3 / T0 |
| V-5 | L1 head | Head type | 1 | P7 / T0 |
| V-6 | −gate / −freeze / single LR | Stabilisation | 1 | P8 / if budget |
| D-1…D-4 | §5.4 | Data composition | 1 | P7 / T0 |
| V-8 | 500M: **R0′ at 500M** (your expert, frozen VLM) on LIBERO-Goal; then, if budget allows, the winning regime + winning C-cell + W-S1 | R0′-500M vs V-1 is the head-vs-head comparison with the backbone matched. Until it runs, V-2 vs V-1 is reported as confounded by backbone size | 1 | P2 (R0′-500M) / P9 (rest), T0–T1 |
| V-10 | Leave-one-out of the final recipe | Which component mattered | 1 | end |

---

## 8. Compute plan

**Platform gate (day 1).**
- ManiSkill3 GPU simulation needs **Linux + NVIDIA + Vulkan**. The project documents that it runs on **Colab free tier**; Kaggle is **UNVERIFIED**.
- LIBERO and DINO-WM use MuJoCo with EGL rendering, which on Kaggle is also UNVERIFIED.
- Test all three on day 1. If ManiSkill rendering fails on Kaggle, generate MorphosTable data and run its evaluation on Colab, and train on Kaggle from saved datasets.

**Tier 0 (Kaggle 2×T4 ~30 GPU-h/week + Colab):**

| Block | Est. T4-h |
|---|---|
| Setup, profiling, V-0, W-R1, M-0 | 15–25 |
| V-1 (3 seeds) + V-2, V-3, V-4 + 2 extra seeds of the best regime | 35–65 |
| LIBERO evals (~8 checkpoints + V-7) | 15–30 |
| MorphosTable demo generation (motion planning / PPO, rendering) | 5–15 |
| C-1…C-9 factorial (≈11 runs on 256M + evals) | 20–40 |
| World model W-A1…W-A4 (cached DINOv2 features) | 6–15 |
| W-S0…W-S5 closed-loop selection evals | 15–30 |
| W-R2/W-R3 DINO-WM retrain + transfer | 15–40 (UNVERIFIED) |
| W-L, V-5, D-1…D-4 | 15–30 |
| **Total** | **≈140–290 T4-h, so 5–9 Kaggle weeks** |

**To fit ~150 h (5 weeks):**
- drop V-6; shrink V-8 to R0′ at 500M only (it removes the V-1 vs V-2 backbone confound, so it is not cut);
- D-1/D-2 at 2 levels;
- W-R2 on the 20% subset only (or switch the retrain to LeWM);
- cap V-2, V-3 and V-4 at the same 10k steps (so full vs PEFT stays step-matched);
- 2 seeds where V-1's spread is small (say so).

**Tier 1 (+20–40 rented GPU-h, ~$30–120):** V-4 in bf16 with 3 seeds; full W-R2 with 3 seeds; V-8 at 500M; W-L with 3 seeds.

All checkpoints save model + optimizer + scheduler + RNG + dataloader state, so runs survive Kaggle session limits.

---

## 9. Roadmap

### 9.1 Five weeks

**Week 1: harnesses.**
- Work:
  - `uv` environments (LeRobot; DINO-WM; ManiSkill), with EGL/Vulkan tests;
  - V-0, W-R1;
  - MorphosTable v0 (3 cubes, both robots, joint control);
  - print action spaces; demo generation for Panda;
  - xArm6 expert route decided (motion planning or PPO);
  - R3 memory profile and 200 fp16 steps;
  - `PREREG.md`.
- **Gate:**
  - V-0 in the expected range (≈75–92 on Goal; UNVERIFIED: the community 80.2 / 73.25 may be 4-suite averages rather than Goal-only, so check the LeRobot issues and fix the band in `PREREG.md`);
  - W-R1: the paper's 0.90 inside the Wilson CI of the n = 50 run, or the gap explained;
  - action shapes 8 vs 7 confirmed;
  - demos ≥ 90% success with deterministic replay;
  - R3 fits, or is moved to Tier 1 (written down).
- **Explain:** every pinned ID; 16 B/param; why no bf16 on a T4 and what GradScaler does; joint vs end-effector control and why it matters for "different dimensionality"; the PushT metrics.

**Week 2: policy results.**
- Work: V-1 (seed 0), V-2, V-3; V-7 instruction swap; MorphosTable demos for both robots; DINOv2 feature cache; W-A1 + W-A2.
- **Gate:** the instruction swap is significant; the world model beats the action-blind twin and copy-last at H = 1…4.
- **Explain:** flow matching; the gate and zero-init; LoRA's W + BA; teacher forcing; why an action-blind world model can't rank.

**Week 3: regimes and embodiments.**
- Work: V-4; C-1…C-8 (seed 0); V-1 seeds 1–2; W-R2 on the subset.
- **Gate:** the R0/R0′/R1/R3 table is complete (success, VRAM, s/step, trainable params); the mask-gradient test passes; all C-cells are trained.
- **Explain:** padding vs semantic mismatch between joint spaces; why a per-robot adapter leaks identity; soft prompts; quantile normalisation.

**Week 4: the Morphos claim.**
- Work: collect rollouts of the best C-cell and fine-tune the world model on them; W-S0…W-S4 at N ∈ {1, 4, 8, 16} per robot; C-9 probes + token swap; extra seeds on key cells; W-R3; W-L.
- **Gate:** the W-S table with CIs. The **W-S1 vs W-S2** result is stated as is, even if it's null (explain it with the oracle gap); probe accuracies are reported.
- **Explain:** why consensus-of-N is the decisive control (and why a random pick from N is just N = 1); the oracle gap; McNemar; planner exploitation; ms per decision.

**Week 5: data, ablations, write-up.**
- Work: D-1…D-4; W-A3/W-A4/W-S5; V-10 leave-one-out; `MEMO.md` (world-model feasibility: cost, Hz, gain per GPU-hour, recommendation); `LIMITATIONS.md`; `make row` re-run; the auto-generated README.
- **Gate:** every number traces to a run ID; a historical row reproduces within seed noise; a design review against §13.

### 9.2 Two weeks (minimum defensible Morphos)

| Days | Work | Gate |
|---|---|---|
| 1–3 | Environments; V-0; W-R1; MorphosTable v0 (Panda first, then xArm6); action shapes | Harnesses in range; shapes printed |
| 4–7 | V-2 + V-3 on LIBERO-Goal (1 seed, 10k steps) + V-7; joint Panda + xArm6 policy on MorphosTable (C-1 and C-2) | Instruction swap significant; R0′/R1 table |
| 8–11 | DINOv2 cache; W-A1/W-A2; **W-S0 vs W-S1 vs W-S2 vs W-S4** at N = 8, per robot; probe (c) + token swap | World model beats action-blind; selection table with CIs |
| 12–14 | Write-up from CSV; limitations; the "queued" list | Every number traceable |

Status line then: "The reproduction retrain, full FT, the full factorial and the data sweeps are queued; here is what's measured."

---

## 10. Repo layout and rules

```
morphos/
  configs/rows/<ROW_ID>.yaml      # one file = one table row (Hydra)
  envs/morphostable/              # ManiSkill task (3 cubes, instructions), panda + xarm6 configs, demo gen
  data/                           # LeRobot conversion, manifests (dataset revision + sha256), DINOv2 cache
  models/vla/                     # backbone.py (pinned load, fp16 patch), head_flow.py, head_l1.py, conditioning.py, proprio.py
  models/wm/                      # predictor.py (AdaLN), heads.py (progress, failure)
  select/                         # ranker.py, controls.py (consensus-of-N, random pick, value-only), oracle.py (sim state snapshot), cem.py
  repro/dinowm/                   # wrapper around the DINO-WM repo (read its licence; don't copy code)
  train/ eval/                    # train.py; eval_closed_loop.py (fixed init states)
  analysis/                       # stats.py (Wilson, McNemar, Holm), probes.py, make_tables.py
  tests/                          # test_mask_grad, test_flow_direction, test_replay_determinism,
                                  # test_episode_split_no_overlap, test_resume_bitexact, test_action_shapes
  results/results.csv             # written ONLY by eval scripts
  PREREG.md  MEMO.md  LIMITATIONS.md  Makefile  env-*.lock
```

**Rules.**
1. **Every reported number is measured.** `results.csv` is written only by eval scripts, and README tables are generated from it. Estimates are labelled EST.
2. **Every run logs:** git commit (refuse to launch with a dirty tree), resolved config, training seed, the eval initial-state list, dataset revision + sha256, checkpoint repo + revision, library versions, GPU, peak VRAM, samples/s, wall-clock.
3. **Seeds:** training {0, 1, 2}. A fixed bank of eval initial states shared by every condition (paired). Seed Python, NumPy, torch, CUDA and workers.
4. **`make row ID=…`** re-runs a historical row and checks it lands within the seed spread.
5. **`PREREG.md`** is written before running; deviations are logged with dates.

---

## 11. Risks and fallbacks

| Risk | Early warning | Fallback |
|---|---|---|
| ManiSkill Vulkan rendering fails on Kaggle | Day-1 test | Generate data and run MorphosTable eval on Colab; train on Kaggle |
| xArm6 not supported by the motion planner, or `xarm6_robotiq` missing for the push task | Week-1 demo generation | State-based PPO expert → rendered demos; pick-only tasks for xArm6 |
| Panda and xArm6 action dims come out equal | `test_action_shapes` | You are in end-effector control; switch to joint-delta control |
| fp16 full FT diverges | NaN in the profile | Lower the LR, fp32 norms; else R3 at Tier 1 in bf16, stated |
| R0 reproduction well below the paper | V-0/V-1 | Claim wins only against your own harness; list the causes (#3287 scheduler, `n_action_steps`, 256 px, MuJoCo version) |
| DINO-WM retrain doesn't fit | W-R2 cost estimate | 20% subset; or LeWM retrain as the reproduction, stated |
| World model ignores the action | W-A2 ≈ action-blind | More diverse action data (rollouts, perturbations); 2-step loss |
| **W-S1 does not beat W-S2** (H2 fails) | Week 4 | Report it with the oracle gap. An explained null is a result |
| Identity leaks anyway (probe (c) ≈ 100%) | C-9 | Report it; reframe the finding as the conditioning form and transfer vs interference |
| Unified model worse than specialists | C-cells < C-6/C-7 | An interference finding; test the D-2 ratio and per-robot heads |
| Scripted demos too clean | ≈100% everywhere | Noise injection; state as a limitation |
| Behind schedule | §8 table | Apply the cut list; ship the 2-week version |

---

## 12. What was dropped or changed, and why

| Dropped / changed | Source | Why |
|---|---|---|
| A per-robot proprio adapter as the default | Morphos | A per-robot input stem tells the model which robot it is. Kept as cell C-5, measured |
| End-effector control for both arms | implicit | Both would be 7-D, so not "different dimensionality" |
| Custom MuJoCo custom table with a diff-drive base | v2 plan | The riskiest build. ManiSkill gives both arms; the base is a stretch goal |
| Meta-World as a core anchor | v2 plan | Scope. Tier 1 only |
| LeWM as the main reproduction | v2 plan | Morphos names DINO-WM. LeWM is kept as the cheap fallback |
| Separate frozen vision + text encoders | early prototype | Not a joint VLM |
| Comparing only against N = 1 | Morphos | Without a consensus-of-N control, a gain may be just "more samples" |
| OpenVLA / pi0 / GR00T backbones | both | 22–40 GB+ for LoRA; full FT is impossible at Tier 0–1 |

---

## 13. Design defence: checkpoint, mechanism, "what if"

1. **"Which backbone exactly?"**
   `SmolVLM2-256M-Video-Instruct`, rev `9cda5c16`, 256M params, with the first half of the LM layers kept *[measured count]*. It's a joint VLM: image and text tokens share the decoder. The 500M model is my scale check and matches SmolVLA's backbone.

2. **"What is your action decoder?"**
   A randomly initialised flow-matching transformer, my own design written from scratch. It cross-attends to the VLM's per-layer keys and values through zero-initialised tanh gates and outputs action chunks: on LIBERO 50 predicted and 10 executed (SmolVLA's convention), on MorphosTable ≈1 s predicted and ≈0.5 s executed. It's flow-based so I can sample N different candidates for the world model to rank.

3. **"Can full FT fit a T4?"**
   ~16 B per param, so ~4.1 GB for 0.26B plus activations. I use micro-batching, gradient accumulation, checkpointing, and fp16 + GradScaler with an fp32 master, because the T4 has no bf16. *[Measured peak VRAM.]*

4. **"How do you know language is used?"**
   LIBERO-Goal has one scene and 10 goals, so the instruction is the only cue. Swapping instructions drops success by *[measured]*, significant under McNemar. Plus held-out paraphrases, an empty instruction, and a held-out composition on MorphosTable.

5. **"Your two robots: how do the action spaces differ?"**
   Panda joint-delta is 8-D and xArm6 is 7-D *[printed]*. Beyond the dimension count, joint i means a different motion on each arm, so I normalise per robot with quantiles, embed actions per robot, pad to 8 and mask the loss. I chose joint control deliberately: in end-effector control both are 7-D.

6. **"How do you know identity isn't leaking?"**
   Same scene, camera and instructions for both arms. I report three probes for robot ID (frozen VLM features, padded state, the policy's hidden state without the token), plus a token swap and a state-dropped control. *[Accuracies.]* Since the arms look different, I expect probe (a) to be high, so my claim is about *which form* of conditioning works and whether sharing helps against the specialists.

7. **"What does your world model predict?"**
   Future frozen DINOv2-small latents (8×8 pooled patches + CLS) 2–4 predictor steps ahead (each step = 5 env steps, roughly 0.5–1 s in total), conditioned on the candidate chunk through zero-initialised AdaLN, trained with teacher-forced latent MSE. Frozen targets can't collapse. My gate is that it beats an action-blind twin, shuffled actions and copy-last at H = 1…4: *[measured plot]*.

8. **"Does world-model ranking beat sampling? Over how many trials, versus what?"**
   *[n per robot, seeds, Wilson CIs.]* Against a single sample, and against a consensus pick from the same N samples, which is the control that matters, because it uses more samples without any world model: W-S1 vs W-S2 = *[measured]*. The oracle shows the ceiling at *[measured]*.

9. **"What if the world model doesn't help?"**
   The oracle gap tells me why:
   - a small gap means the policy is already near its ceiling;
   - a large gap means the model or the score is wrong;
   - success falling as N grows means the planner is exploiting model errors, which an ensemble-disagreement penalty would address.

10. **"Why rank samples instead of CEM?"**
    CEM over raw actions starts from noise and is slow: DINO-WM takes ~53 s per plan on an A6000. Ranking VLA samples keeps the search near plausible actions. CEM refinement is ablation W-S5: *[measured cost vs gain]*.

11. **"Did your DINO-WM reproduction match?"**
    Released checkpoint: *[measured]* vs the paper's 0.90. My retrain on a 20% subset: *[measured]*. On my own episodes: *[measured]*, with a size-matched control to separate data size from domain shift.

12. **"What if the unified model is worse than the two specialists?"**
    That's interference, a real result. C-6/C-7 are the specialists that detect it; then I check the sampling ratio (D-2) and per-robot output heads.

13. **"Is your joint loss a World Action Model?"**
    The λ variant predicts actions and future latents together. λ = 0 is the control: *[measured]*. The ranking system is a WAM in the survey's sense: a forecast used to choose actions.

14. **"Your SmolVLA reproduction is below 87.3. Why?"**
    Different protocol (per-suite at 15–20k steps vs 4-suite at 100k), the scheduler-decay bug (#3287, ~13 points), `n_action_steps` and resolution. Community runs got 80.2 and 73.25. I compare against my own harness.

15. **"How does this map to a deployed robot?"**
    Different embodiments with different action spaces in one model is the common case in a real fleet. A world-model veto before execution is a check-before-actuate design. The memo gives ms per decision and Hz *[measured]*.

---

## 14. Deliverables checklist

- [ ] Public repo `morphos/` with every number from `results.csv`
- [ ] `PREREG.md` (dated before the first run), `LIMITATIONS.md`, `MEMO.md`
- [ ] Results tables: regimes (V), language (V-7), conditioning (C + probes), world model (W-A), **selection (W-S, the Morphos claim)**, reproduction (W-R), data (D)
- [ ] Rollout videos: success and failure per robot, W-S0 vs W-S1 on the same initial state
- [ ] One-page project summary with measured numbers only

---

## 15. Sources

**New for this merge (ManiSkill)**
- ManiSkill3 PickCube source (`SUPPORTED_ROBOTS` includes `panda`, `xarm6_robotiq`): https://maniskill.readthedocs.io/en/latest/_modules/mani_skill/envs/tasks/tabletop/pick_cube.html
- ManiSkill3 paper (BC/DP/ACT baselines on PickCube, PushCube, StackCube, PegInsertionSide): https://arxiv.org/html/2410.00425v1
- ManiSkill README (Colab free tier; GPU sim needs Linux + NVIDIA; Vulkan setup): https://github.com/haosulab/ManiSkill
- ManiSkill quickstart: https://maniskill.readthedocs.io/en/latest/user_guide/getting_started/quickstart.html
- ManiSkill on-policy RL (PPO) results: https://wandb.ai/stonet2000/ManiSkill/reports/On-Policy-RL-Results--VmlldzoxMDQzNDMzOA
- Third-party DP reruns on ManiSkill (disagreeing numbers; do not anchor): https://arxiv.org/pdf/2603.14977 , https://arxiv.org/pdf/2510.27114

**Carried over from the v2 research plan**
- SmolVLA, arXiv 2506.01844 · SmolVLM2-256M / 500M model cards · `lerobot/smolvla_libero` · LeRobot repo, docs and issues #3287, #3264, #5185
- `lerobot/libero` dataset · LIBERO (arXiv 2306.03310)
- OpenVLA-OFT (arXiv 2502.19645) · VLA-Adapter (2509.09372) · pi0 (2410.24164) · Knowledge Insulation (2505.23705) · X-VLA (2510.10274)
- DINO-WM (arXiv 2411.04983, https://github.com/gaoyuezhou/dino_wm) · LeWorldModel (2603.19312, https://github.com/lucas-maes/le-wm, `quentinll/lewm-pusht`)
- V-JEPA 2 (2506.09985) · WorldVLA (2506.21539) · WAM survey (2606.20781) · JEPA-WMs (2512.24497) · V-GPS (2410.13816) · RoboMonkey (2506.17811)
- DINOv2: https://huggingface.co/facebook/dinov2-small
- LIBERO-PRO (2510.03827) · LIBERO-Plus (2510.13626)
