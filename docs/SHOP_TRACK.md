# Morphos Shop Track: from teleop and egocentric video to spec-gated autonomy

*The core Morphos plan ([`BLUEPRINT.md`](BLUEPRINT.md)) is about one policy that sees, reads, imagines and acts across two robots. This document re-targets it at a robot-run auto service shop, using the setup described in the [Mayter posting](../jd/MAYTER_ROBOTICS_INTERN.md). Anything about the shop's internals that the posting doesn't state is marked **ASSUMED**.*

*Status: design. Nothing here is measured yet. The same ground rule applies: a number exists only once an eval script writes it.*

---

## 1. The loop this track is built around

```
 SHOP FLOOR                                  LEARNING                                    SHOP FLOOR
 ──────────                                  ────────                                    ──────────
 every job ──► egocentric video ─────┐
                                     ├─► sync + segment ─► skill datasets ─► policies ──► shadow mode
 new task  ──► teleop demo ──────────┘     (one clock)      (LeRobot fmt)   ACT / DP /       │
              (arm state, cams,                                             VLA fine-tune     ▼
               force-torque, commands)                                           │     spec-gated autonomy
                                                                                 │     (manufacturer spec)
 job ticket ─► LLM job planner ─► skill calls ─► world-model / failure check ─► execute ─► F/T spec check
                                                        │                                     │
                                                        └──── veto / low confidence ──► teleop takeover
                                                                                    (= new demo, flywheel)
```

**The point:** teleop is both the safety net and the data source. Every takeover becomes a labelled correction, so the system gets better exactly where it was failing (DAgger-style).

---

## 2. What changes from core Morphos

| | Core Morphos (simulation) | Shop track |
|---|---|---|
| Embodiments | Panda (8-D) + xArm6 (7-D) | **Two shop cells: wheel/tire and under-hood.** Different end effectors and workspaces. Same question: one conditioned model, or specialists? |
| Observations | camera + joint state + instruction | + **6-D force-torque wrench**, + wrist camera, + vision pose estimate of the service point |
| Success | binary sim success | **manufacturer spec**: final torque within tolerance, no cross-threading, correct sequence |
| Data | scripted / motion-planned demos | **teleop demos** + **egocentric video of every job** (no robot actions) |
| Action selection | world model ranks N candidate chunks | same, plus a **failure head that predicts contact faults** (cross-threading, socket slip) before they happen |
| Task structure | one instruction → one chunk policy | **LLM plans the job → calls skills** (locate, engage, break loose, run down, torque) |
| Controller | PD joint control | **learned policy for alignment and engagement; certified closed-loop force control for torquing** |

The last row is the key design decision, explained in §5.

---

## 3. Stage 1′: the data pipeline (teleop + egocentric video → training data)

### 3.1 Synchronized streams

```
 stream            typical rate        what goes into training
 ───────────────   ─────────────────   ───────────────────────────────────────────
 cameras           ~30 Hz              frames, at the control rate
 joint state       100s of Hz          resampled to the control rate
 force-torque      100s of Hz – kHz    a WINDOW per control step (mean, peak, last)
 teleop commands   device rate         the action label, aligned to the frame it caused
 egocentric video  ~30 Hz              no actions → used separately (§3.3)
```

Rules:
- **One clock.** Every stream is timestamped against the same clock before anything else. Never align by frame index.
- **Don't naively downsample force-torque.** A contact spike shorter than one control step disappears. Summarize each step's window (mean, peak, last value) instead.
- **Measure latency offsets.** Cross-correlate the force spike at contact with the visual contact moment. A constant lag between camera and F/T shows up as a shifted peak, and is corrected once per rig.
- **Action–observation convention:** the action at step t is aligned to the observation it was chosen from, so that o_t + a_t → o_{t+1}. Test it: replay a demo's actions and check the logged states are reproduced (`test_replay_determinism`).

### 3.2 From long recordings to skill datasets

```
 one job recording (e.g. a wheel service), ~minutes long
 ├─ approach wheel        ├─ engage socket ─┤ break loose ├─ spin off ─┤ ... ├─ torque to spec ─┤
                          ▲                 ▲             ▲
              segment boundaries from: tool on/off, F/T thresholds, teleop events, operator tags
```

- Segment each recording into **skills**, each with a start and end condition. One policy per skill (or one skill-conditioned policy) is far easier to train and verify than one policy per job.
- Store as **LeRobot datasets** (parquet + video), with per-episode metadata: vehicle make/model, wheel/lug pattern, spec torque, operator, outcome.
- **Split by vehicle model and by episode, never by frame.** Hold out whole vehicle models to measure generalization to cars the policy has never seen.
- **Keep failed teleop attempts.** They're bad imitation targets but the best training data for the failure head.

### 3.3 Egocentric video: data without actions

Every job is filmed, but egocentric video has no robot actions, and the camera is on a person rather than the robot. Four uses, from safest to most researchy:

| Use | How | Risk |
|---|---|---|
| **Task structure** | Segment jobs into steps and orders → the skill graph the planner uses (§6) | Low |
| **World-model pretraining** | Predict future DINOv2 latents from past latents, action-free; then fine-tune with actions on robot data | Low–medium: the viewpoint gap |
| **Latent actions** | Learn "latent actions" from frame pairs (LAPA-style), pretrain the policy on them, then map latent → real actions with a small amount of robot data | Medium |
| **Hand → robot retargeting** | Estimate hand pose, map to the end effector | High: the embodiment gap is large for industrial end effectors |

Experiment S-3 (§8) measures whether video pretraining helps when robot demos are scarce, which is exactly when it should.

---

## 4. Stage 2′: policies to compare

Train every candidate on the **same demos, same splits, same eval states**:

| Policy | Why include it |
|---|---|
| **ACT** | The strong, cheap imitation baseline: transformer + action chunking. Often enough for a single skill |
| **Diffusion Policy** | Handles multi-modal demos (two valid ways to approach a nut) without averaging them |
| **VLA fine-tune: SmolVLA** | Small enough to fine-tune and iterate on one GPU |
| **VLA fine-tune: π0 / OpenVLA-OFT (LoRA)** | Larger pretrained priors. Does pretraining help on few shop demos? |
| **Morphos policy** | SmolVLM2 + the flow-matching action expert + world-model ranking (the core design) |

**Force-torque as input.** The wrench goes in through its own small adapter, exactly like the per-robot proprio adapter in core Morphos: an MLP from 6 numbers (or a short window of them) to one token. Ablation S-2 removes it. Contact phases like socket engagement should depend on it heavily, and free-space motion shouldn't.

**What a VLA adds over ACT here.** One model across many skills and vehicles, instruction-conditioned ("loosen the lugs on the rear left wheel"), plus pretrained visual features that may generalize better to unseen cars. Whether that beats per-skill ACT on few demos is an open question, and S-1 answers it.

---

## 5. Where learning ends and control begins (contact-rich tasks)

```
 approach ──► align ──► engage socket ──► break loose ──► spin off / run down ──► TORQUE TO SPEC
 └──────────── LEARNED POLICY ───────────────────┘       └──── CERTIFIED FORCE CONTROL ─────┘
   varies by car, rim, nut wear, lighting                   same physics every time; must hit spec
   vision + F/T needed; demos capture this                  a controller is verifiable; a policy isn't
```

- **Learn the parts that vary:** alignment, socket seating, recovering from a missed engagement. These depend on the car and are hard to hand-engineer.
- **Keep the controller for the part that must meet spec:** torque application is a known control problem, and a certified closed-loop controller with F/T feedback is verifiable. A policy should hand off to it rather than replace it. (The posting describes motion planning + closed-loop control already in place; this track adds learning around it, not instead of it.)
- **The F/T signal is the verifier.** The final torque reading checks every job against the spec automatically, and is logged with the job video.

**Cross-threading, as a world-model problem.** A cross-threaded nut shows a recognizable force signature (torque rising too early for the number of turns). A world model that predicts the next wrench window along with the visual latents lets the failure head flag it within the first turns, before damage. This is the shop version of Morphos's "veto before actuation."

---

## 6. Stage 5′: agentic job execution (LLM plans, skills act)

```
 job ticket: "tire rotation, 2023 sedan, 5-lug, spec 140 N·m"   (ASSUMED example)
        │
        ▼
 LLM JOB PLANNER ── reads ticket + vehicle data + skill library (pre/post-conditions)
        │  emits a structured plan, e.g.:
        ▼
 for wheel in [FL, FR, RL, RR]:
     locate_lug_nuts(wheel)                 # vision pose estimate
     for nut in star_pattern(wheel):        # ORDER enforced by the planner, not the policy
         engage_socket(nut)                 # learned policy (F/T in the loop)
         break_loose(nut)                   # learned policy + force control
         spin_off(nut)
     ...
     for nut in star_pattern(wheel):
         run_down(nut); torque_to_spec(nut, 140)   # force controller; F/T verifies
        │
        ▼
 EXECUTOR ── checks each skill's post-condition (vision / F/T) ──► next skill
        │ failure → retry once → replan → teleop takeover (logged as a new demo)
        ▼
 JOB REPORT ── video clip per skill + torque readings per nut, attached automatically
```

Design rules:
- **The LLM never outputs motor commands.** It picks skills and arguments from a fixed library. Every call is checked against the skill's pre-conditions before running.
- **Sequencing constraints live in the planner** (star pattern, wheel order). A policy shouldn't have to learn something a rule states exactly.
- **Every skill call is a video segment.** The "video documentation of every job" falls out of the executor for free, with each clip tagged by skill and result.
- **Baseline:** a hand-written state machine for the same job. The LLM planner has to match it on routine jobs and beat it on variations (a missing wheel lock key, an extra nut, a job with an add-on request).

---

## 7. Spec-gated autonomy, made statistical

"A task moves to full autonomy once the policy reliably meets the manufacturer's spec." **"Reliably" should be a number**, decided before the trials (the same pre-registration rule as core Morphos):

- Gate on the **lower bound** of a 95% Wilson interval of the spec-pass rate, not the raw rate.
- Example target: lower bound ≥ 99%. That needs **381 consecutive passes** with zero failures, **563 trials** with one failure, and **726** with two. 50 out of 50 only proves ≥ 92.9%.
- **Stratify by vehicle model.** Overall averages hide the one car the policy can't do.
- **Shadow mode first:** the policy proposes and the operator executes or approves. These comparisons count toward the gate without risk to the car.

This turns "is it ready?" into a pre-registered test anyone can check.

---

## 8. Experiments (shop track)

| ID | Question | Compare | Measured by |
|---|---|---|---|
| **S-1** | Which policy family wins on few shop demos? | ACT vs DP vs SmolVLA vs π0/OpenVLA-OFT LoRA vs Morphos | Spec-pass rate (Wilson CI), success per skill, latency |
| **S-2** | Does force-torque input matter? | with vs without the F/T token | Engagement success; cross-thread rate |
| **S-3** | Does egocentric video help? | world model: no pretrain vs video pretrain, at 25 / 50 / 100% robot demos | Latent prediction error, failure-head AUROC, downstream success |
| **S-4** | One model for both cells? | specialists vs a shared model + cell conditioning (core C-1…C-5) | Per-cell success; transfer vs interference |
| **S-5** | Can faults be caught early? | failure head with vs without predicted wrench | AUROC; lead time (turns before failure) |
| **S-6** | Does LLM planning help? | state machine vs LLM planner, routine and varied jobs | Valid-plan rate, job completion, recoveries, takeovers per job |
| **S-7** | **Demos-to-autonomy curve** | 10 / 25 / 50 / 100 demos per skill | Spec-pass lower bound vs demo count |

S-7 is the number a shop actually plans around: how many teleop demos a new task costs before it can run on its own.

---

## 9. Building it before shop data exists

Honest starting point: no access to shop hardware or shop data. The plan uses stand-ins with the same structure, so the pipeline and evaluation are ready the day real data arrives.

| Shop skill | Stand-in (verify task IDs in week 1) | Shared property |
|---|---|---|
| Engage socket / insert bolt | ManiSkill3 `PegInsertionSide-v1` | Tight-tolerance insertion; needs contact feedback |
| Seat a connector | ManiSkill3 `PlugCharger-v1` | Precise alignment, then contact |
| Turn a cap or fastener | ManiSkill3 `TurnFaucet-v1` | Rotational manipulation |
| Language-conditioned multi-task | LIBERO-Goal | One scene, many goals; documented baselines |
| Real data handling | LeRobot community teleop datasets; optionally a low-cost LeRobot arm (SO-101) for a real nut-on-bolt task | Real teleop logs, video, synchronization issues |

What transfers directly to a real shop: the sync and segmentation code, the dataset format, the policy training and evaluation harness, the statistics for the autonomy gate, and the planner–skill interface.

---

## 10. Open questions for the shop team

1. What does a teleop demo contain: which cameras, F/T placement, control rate, and the teleop device?
2. Is the spec check the controller's final torque reading, or a separate verification step?
3. Which skills are learned today, and which are motion planning + force control?
4. How many demos does a new task currently take before it meets spec?
5. How is egocentric video stored and labelled today: per job, per step, or raw?

---

## References

- ACT / ALOHA: Zhao et al., *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*, arXiv 2304.13705
- Diffusion Policy: Chi et al., arXiv 2303.04137
- OpenVLA: arXiv 2406.09246 · OpenVLA-OFT: arXiv 2502.19645 · π0: arXiv 2410.24164 · SmolVLA: arXiv 2506.01844
- LAPA (latent action pretraining from videos): arXiv 2410.11758
- DINO-WM: arXiv 2411.04983 · DINOv2: https://huggingface.co/facebook/dinov2-small
- DART (noise injection for recovery data): Laskey et al., arXiv 1703.09327 · DAgger: Ross et al., AISTATS 2011
- ManiSkill3: arXiv 2410.00425 · LeRobot: https://github.com/huggingface/lerobot
