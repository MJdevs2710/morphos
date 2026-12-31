# Mayter (YC W27): Robotics Intern

*Robot-powered mechanic shops · San Francisco, CA · Internship. Copied from the public Y Combinator posting for reference. How Morphos maps onto it: [`../docs/SHOP_TRACK.md`](../docs/SHOP_TRACK.md).*

## About Mayter

Mayter is an AI-native auto repair shop. A growing shortage of mechanics has made routine car service slow and inconvenient, and drivers often wait hours for jobs that take thirty minutes. At Mayter, software handles intake and scheduling while industrial robots perform the maintenance itself, so they can offer faster service with video documentation of every job. They serve everyday drivers and autonomous fleets with 24/7 service.

## About the role

A robot learning intern to help turn shop data into policies that let the robots do real jobs on their own.

- Build the pipeline that turns **egocentric video and teleoperation recordings** into training data.
- **Fine-tune VLA models and imitation learning policies** on real shop tasks and run them on **real hardware**.
- Explore **agentic approaches**, where a language model plans a multi-step job and calls on lower-level skills to carry it out.

## What they're looking for

- Hands-on experience training robot policies with imitation learning, such as **ACT or diffusion policies**
- Familiarity with VLA models and experience fine-tuning one, such as **OpenVLA or π0**
- Experience working with **real robot data**, including video, teleoperation logs and synchronized sensor streams

## Nice to have

- Experience learning from **egocentric or human video**
- Experience using **LLM agents** for task planning or robot control
- Published research or **open-source work** in robot learning

## Technology (as described in the posting)

- Several robotic systems built on **industrial arms**, with **separate setups for wheel and tire service and for under-hood work**.
- **Custom end effectors** designed in CAD, paired with **force-torque sensing** for contact-rich tasks like breaking loose and torquing lug nuts.
- A **vision system estimates the pose** of lug nuts and other service points on each vehicle.
- **Motion planning with closed-loop control** handles positioning and force regulation during the task.
- **Every job is recorded as egocentric video.** Any task handed to the robots is **first performed through teleoperation**, and those demonstrations train manipulation policies through imitation learning.
- A task **moves to full autonomy once the policy reliably meets the manufacturer's spec** for that job.
