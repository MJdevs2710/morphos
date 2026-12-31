# Role alignment: Morphos for robot learning in a service shop

*How Morphos maps onto the [Mayter Robotics Intern role](../jd/MAYTER_ROBOTICS_INTERN.md). IDs refer to [`BLUEPRINT.md`](BLUEPRINT.md) (V-, C-, W-, D-) and [`SHOP_TRACK.md`](SHOP_TRACK.md) (S-).*

## The core idea

The role comes down to one loop: **take recorded robot data, train a policy on it, and prove it meets spec before it runs on its own.** Morphos is built around the same loop, with a world model added to check actions before the robot commits to them.

```
  teleop + egocentric video ──► training data ──► ACT / DP / VLA ──► check before acting ──► spec-gated autonomy
        (Shop Track §3)          (§3.2)            (§4, S-1)          (§5, W-S, S-5)          (§7, S-7)
```

## Requirement matrix

| Posting asks for | Where in Morphos |
|---|---|
| Pipeline from egocentric video and teleop recordings to training data | Shop Track §3: one clock for every stream, F/T windows, latency offsets, replay test, skill segmentation, LeRobot format, vehicle-level splits |
| Imitation learning: ACT / diffusion policies | S-1 baselines on the same demos and splits; per-robot ACT/DP baselines (Blueprint §6) |
| Fine-tune a VLA (OpenVLA, π0) | S-1 (π0 / OpenVLA-OFT with LoRA, SmolVLA); V-1…V-4 frozen / LoRA / full FT; action head written from scratch (Blueprint §4.1) |
| Real robot data: video, teleop logs, synchronized sensor streams | Shop Track §3.1; failed teleop attempts kept for the failure head |
| Run on real hardware | Shop Track §9: contact-rich stand-ins first, then real teleop data; low-cost LeRobot arm as the first real target |
| Separate wheel/tire and under-hood setups | Embodiment conditioning: one shared model vs specialists (C-1…C-9, S-4) |
| Contact-rich tasks with force-torque sensing | F/T adapter token (S-2); learned alignment vs certified force control (Shop Track §5) |
| A policy that reliably meets the manufacturer's spec | Wilson lower-bound gate, stratified by vehicle, shadow mode first (Shop Track §7); demos-to-autonomy curve (S-7) |
| *Nice to have:* learning from egocentric or human video | Shop Track §3.3: task structure, world-model pretraining, latent actions; S-3 |
| *Nice to have:* LLM agents for task planning | Shop Track §6: LLM picks skills from a fixed library, the planner enforces sequencing, teleop takeover; S-6 vs a state machine |
| *Nice to have:* open-source work in robot learning | This repository |

## What Morphos adds beyond the posting

| Morphos piece | Why it matters in a shop |
|---|---|
| Action-conditioned world model + failure head | Catch cross-threading or socket slip before damage, and hand over to teleop |
| Consensus-of-N control | Shows whether a gain comes from the model, or just from trying more often |
| Pre-registered statistics (Wilson, McNemar) | "Reliably" becomes a number decided before the trials |
| Perturbed and failed episodes as data | Teleop corrections and takeovers feed back as training data |
| Reproducibility rules (`make row`, seeds, configs) | Any reported number can be re-run and checked |
