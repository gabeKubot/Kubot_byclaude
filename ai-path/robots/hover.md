---
description: "Elective · Ages 9–13 · Certification: Control Systems Pilot"
---

# Hover

<img src="../../.gitbook/assets/hover.webp" alt="Hover" width="260">

**Elective** · Ages 9–13 · Prerequisite: Puppy

| Fundamentals at KUBOT | Online at home | Certification |
|---|---|---|
| 3 h | 10 h (Vibe Lab track) | Exam at KUBOT |

Once a week, 60 min each · the robot goes home on day one.

## Sessions at KUBOT

1. Day one: onboarding, then self-balancing and voice driving
2. Feedback control: how the balance loop reacts
3. Prompt-to-Robot with Vibe Lab: an LLM persona with voice commands
4. Certification exam: voice-controlled course run

## Key concepts

* **Feedback control (PID)** (Sensors & control): sensors measure tilt, motors correct it hundreds of times a second.
* **LLM personas** (Generative AI): same model, different system prompt, different personality.

## Certification exam: Control Systems Pilot

* Keeps balance through a voice-driven course
* Explains what the balance loop measures and corrects
* Holds a chat with the LLM persona and changes one of its settings

Booked once the online lessons are done.

{% hint style="warning" %}
**Draft.** Exam criteria written by KUBOT; to review.
{% endhint %}


## Vibe Lab lessons · the online track

Describe it, pose it in 3D, prompt an AI, run it on the robot, then test and fix. Starter project: **Hover Instant Mood Face-Changer** in [Luwu Vibe Lab](https://wiki.xgorobot.com/vibe-lab/en/) (RIG-Hover). See [the Vibe Lab track](../vibe-lab.md).

1. **Meet Vibe Lab.** See the two-wheel balance and head pan in 3D, inspect the hardware panel, and run the Mood Face-Changer starter.
2. **Add a mood.** Prompt a new mood: its face, a head movement and a line of speech, triggered by a phrase.
3. **Design a persona.** Write the robot’s personality: how it talks, what it remembers, and what it must never say.
4. **Look at me.** Use the camera so the head turns toward a face or a colored card.
5. **Test and debug.** Tip it, talk over it, change the light. Read the generated code and fix what fails.
6. **My companion.** Spec and build your own companion behavior and record a demo for the certification exam.

**Hardware you can use:** MEMS mic with LLM voice dialogue, GC0308 camera, 1.09" round face LCD, 2 W speaker, Head pan and two wheels, 1 ms balance IMU.

## AI features: Built-in agent

* Talks with an AI voice persona
* Camera and a round face screen that shows moods
* Balances on two wheels and turns its head

**Next:** Lite3

## Official resources

* [Luwu XGO Wiki: Hover](https://wiki.xgorobot.com/kb/pet-hover): setup, daily use, development and FAQ (in Chinese).
