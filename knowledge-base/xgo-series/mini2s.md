---
description: "Quadruped (four legs), with a 4-DOF arm for mobile grasping"
---

# XGO-mini2S

<img src="../.gitbook/assets/mini2s.webp" alt="XGO-mini2S" width="240">

**Quadruped (four legs), with a 4-DOF arm for mobile grasping.** At KUBOT: **Mini2S · AI Level 3 · ages 12–15**.

## Key specifications

| | |
|---|---|
| Legs | 12 joints, steel-gear servos with magnetic encoders |
| Arm | 4 DOF |
| Weight | 915 g |
| Size | 270 × 150 × 180 mm |
| Compute | Raspberry Pi CM5, 4 GB |
| Controller | ESP32 |
| Programming | Python and ROS |
| Battery | 2S 18650, 3800 mAh, DC 8.4 V charger, about 2 h |
| Screen and camera | 2.0" color screen, 5 MP camera |

Specifications depend on model and hardware version.

## What the official docs cover

| Section | What it covers |
|---|---|
| Quick start | Power on and charging; first boot and network setup; driving it from the phone app. |
| Luwu-OS: using it | The operating system and interface, network connection, remote control with live video, AI chat, vision features, performances and group control, sensors and add-ons, block programming and AI-assisted programming. |
| Luwu-OS: developing | A six-step development path: environment setup, system architecture, app development, robot control with the xgolib library, MQTT messaging, and swapping AI models. |
| Hardware interfaces | Choosing a development approach, SDK and libraries, the AI module and its interfaces, serial protocol. |
| Downloads | Luwu Imager (system image), Luwu Tools (motion-controller firmware), the XGO app, schematics and 3D drawings. |
| Maintenance | System and firmware updates, model and version matching, troubleshooting by symptom, flashing problems. |
| Advanced | ROS 2 entry point; reinforcement-learning training and deployment; URDF/MJCF simulation models. |

## AI features (as documented)

AI chat, vision features, AI-assisted programming, swappable AI models, reinforcement learning. Voice, vision and programming features depend on the installed system image and add-ons.

## Go to the source

* [Official XGO-mini2S knowledge base](https://wiki.xgorobot.com/xgo/kb/zh-mini2s) (Chinese)
* [KUBOT Curricula 2027](https://app.gitbook.com/o/NWgM37cFaQ6H4SCvSQAk/s/O8df9te6JWMeRWxsNfB9/) for how KUBOT teaches it

{% hint style="info" %}
This page is a KUBOT summary in English. Steps, files and firmware live in the official knowledge base; always follow the version there.
{% endhint %}
