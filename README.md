# Morphos

**One small robot policy that sees, reads, imagines and acts, across different robot setups.**

Morphos pairs a fine-tuned vision-language-action (VLA) policy with an action-conditioned world model. The policy proposes several candidate action chunks, the world model imagines what each one does, and a failure check vetoes the risky ones before the robot moves. One set of weights drives robots with different action spaces.

The **Shop Track** applies the same design to robot-run auto service. Teleop demos and egocentric job video become skill datasets. Policies (ACT, Diffusion Policy, VLA fine-tunes) learn the contact-rich parts. An LLM plans the job and calls those skills. A task goes autonomous only when its spec-pass rate clears a pre-registered statistical gate.

> **Status: design stage.** The architecture, experiments and evaluation protocol are written down; the build is starting. **No number in this repo is a result yet.** Results will appear only once an eval script writes them to `results/results.csv`, with seeds, n and confidence intervals.

---

## Architecture

```
 image (+history) ─┐
 instruction ──────┼─► SmolVLM2-256M (frozen | LoRA | full FT) ─► FLOW-MATCHING ACTION EXPERT ─► N candidate chunks
 robot state ──────┤        (one joint vision-language model)        (written from scratch)              │
 force-torque ─────┘                                                                                     ▼
                                                   frozen DINOv2 latents ─► ACTION-CONDITIONED WORLD MODEL
                                                                            (temporal transformer, AdaLN)
                                                                                     │
                                                         score = progress − β·P(failure), veto if P(failure) high
                                                                                     ▼
                                                          execute best chunk's first steps → observe → replan
```

| Part | Choice | Why |
|---|---|---|
| Backbone | SmolVLM2-256M (500M as a scale check) | Small enough to fully fine-tune on one GPU |
| Action head | Flow-matching transformer expert, gated cross-attention, 10 Euler steps | Stochastic, so it can propose N different candidates |
| World model | Frozen DINOv2-small, 8×8 pooled patches + CLS, 3-frame history, 6-layer predictor | Frozen targets can't collapse; features keep *where* things are |
| Selection | Rank N samples by progress − β·P(fail), against consensus-of-N and oracle controls | Separates "imagination helps" from "more samples help" |
| Embodiments | Panda (8-D) + xArm6 (7-D) joint control in ManiSkill3; shop: wheel/tire vs under-hood cells | Different action dimensionality and meaning in one model |

## Documents

| File | What's in it |
|---|---|
| [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md) | The full build plan: hypotheses, architecture, every experiment ID, compute, roadmap, risks |
| [`docs/SHOP_TRACK.md`](docs/SHOP_TRACK.md) | Morphos for a robot service shop: data pipeline, policies, force control split, LLM skill planning, autonomy gate |
| [`docs/ROLE_ALIGNMENT.md`](docs/ROLE_ALIGNMENT.md) | Each requirement of the robot-learning role mapped to where Morphos covers it |
| [`jd/`](jd/) | The role description the Shop Track is built against |

## Roadmap

**Core (simulation)**
- [ ] Harnesses: LeRobot SmolVLA eval on LIBERO-Goal (V-0), DINO-WM PushT checkpoint (W-R1), ManiSkill two-robot task (M-0)
- [ ] `PREREG.md`: hypotheses and statistics fixed before the first run
- [ ] VLA regimes on LIBERO-Goal: frozen / LoRA / full FT + instruction-swap test (V-1…V-7)
- [ ] One model, two robots: conditioning factorial + identity-leak probes (C-1…C-9)
- [ ] World model + action selection vs consensus-of-N and oracle (W-A, W-S)
- [ ] DINO-WM reproduction and transfer (W-R2, W-R3)

**Shop track**
- [ ] Sync + segmentation pipeline on public teleop datasets (one clock, F/T windows, replay test)
- [ ] ACT vs Diffusion Policy vs VLA fine-tune on contact-rich stand-in tasks (S-1), with and without F/T (S-2)
- [ ] Egocentric-video pretraining for the world model (S-3)
- [ ] LLM job planner over a skill library vs a state machine (S-6)
- [ ] Demos-to-autonomy curve with a Wilson lower-bound gate (S-7)

## Principles

1. **Every number is measured.** Tables are generated from `results.csv`; estimates are labelled.
2. **Every claim has a control.** Ranking vs consensus-of-N; unified model vs specialists; world model vs action-blind twin.
3. **Every run is reproducible.** Git commit, config, seeds, dataset revision and checkpoint are logged; `make row ID=…` re-runs any table row.

## License

MIT
