---
description: "Elective · Ages 9–13 · Certification: Automation Technician"
---

# Arm

<img src="../../.gitbook/assets/arm.webp" alt="Arm" width="260">

**Elective** · Ages 9–13 · Prerequisite: Puppy

| Fundamentals at KUBOT | Online at home | Certification |
|---|---|---|
| 3 h | 10 h (Vibe Lab track) | Exam at KUBOT |

Once a week, 60 min each · the robot goes home on day one.

## Sessions at KUBOT

1. Day one: onboarding, then teach mode: record and replay
2. Multimodal AI: the camera describes what it sees
3. Prompt-to-Robot with Vibe Lab: voice commands and pick-and-place
4. Certification exam: pick-and-place demo

## Key concepts

* **Learning from demonstration** (Machine learning): how factory cobots are trained: show it once, it repeats.
* **Kinematics** (Mechatronics): joint angles decide where the gripper lands.
* **Multimodal AI** (Generative AI): one model that handles images and language together.

## Certification exam: Automation Technician

* Records and replays a three-step motion in teach mode
* Asks the camera what it sees and acts on the answer
* Completes a voice-commanded pick-and-place of three objects

Booked once the online lessons are done.

{% hint style="warning" %}
**Draft.** Exam criteria written by KUBOT; to review.
{% endhint %}


## Vibe Lab lessons · the online track

Describe it, pose it in 3D, prompt an AI, run it on the robot, then test and fix. Starter project: **Secret Base Passphrase Gatekeeper** in [Luwu Vibe Lab](https://wiki.xgorobot.com/vibe-lab/en/) (RIG-Arm). See [the Vibe Lab track](../vibe-lab.md).

1. **Meet Vibe Lab.** Pose the five joints in the 3D sandbox, inspect the hardware panel, and run the Passphrase Gatekeeper starter.
2. **Write a precise prompt.** Remix the gatekeeper: a new passphrase, new reactions on the screen, a new nod. Inputs, outputs and conditions, said exactly.
3. **Teach and replay.** Guide the arm by hand to record a motion, then describe it as a numbered sequence the AI can turn into code.
4. **See and act.** Use the head camera: when a colored object appears, the arm points at it and says what it sees.
5. **Test and debug.** Try the wrong passphrase, an empty table, a noisy room. Read the generated code, find the failing branch and fix the prompt.
6. **My desk assistant.** Write a one-page spec for your own assistant behavior, build it, and record a demo for the certification exam.

**Hardware you can use:** MEMS mic with cloud LLM voice, Head camera, Top touch pad, 1.09" round LCD, 2 W base speaker, 5-axis arm with hand-guided teaching.

## AI features: Built-in agent

* Answers spoken questions through a cloud AI model
* Head camera reacts to what it sees
* Learns moves when you guide it by hand

**Next:** Lite3

## Official resources

* [Luwu XGO Wiki: Arm](https://wiki.xgorobot.com/kb/pet-arm): setup, daily use, development and FAQ (in Chinese).
