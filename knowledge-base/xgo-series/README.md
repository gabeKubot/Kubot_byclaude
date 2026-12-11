# XGO series

Programmable robots that run **Luwu-OS** on a Raspberry Pi CM5 with an ESP32 motion controller, programmed in blocks, Python and ROS. They share one manual structure: quick start, using Luwu-OS, developing on it, hardware interfaces, downloads and maintenance.

| Robot | Type | At KUBOT |
|---|---|---|
| [XGO-lite3](lite3.md) | Quadruped, 3-DOF arm | Lite3 · AI Level 2 |
| [XGO-mini2S](mini2s.md) | Quadruped, 4-DOF arm | Mini2S · AI Level 3 |
| [XGO-mini2SW](mini2sw.md) | Four-wheel-legged | Not yet |
| [XGO-Rider2](rider2.md) | Two-wheel-legged, self-balancing | Rider2 · AI Level 3 |
| [XGO-Ranger](ranger.md) | Two-wheel-legged | Not yet |
| [XGO-Duck](duck.md) | Biped | Duck · Advanced lab |

## Compare the quadrupeds

| | lite3 | mini2S | mini2SW |
|---|---|---|---|
| Legs | 12 joints | 12 joints | 12 servos + 4 wheels |
| Arm | 3 DOF | 4 DOF | 4 DOF |
| Servo feedback | Potentiometer | Magnetic encoder | Magnetic encoder |
| Weight | 610 g | 915 g | about 1.2 kg |
| Compute | CM5, 2 GB | CM5, 4 GB | CM5, 4 GB |
| Battery | 2500 mAh, USB-C | 3800 mAh, DC 8.4 V | 3800 mAh, DC 8.4 V |

Source: [official comparison](https://wiki.xgorobot.com/xgo/compare). Rider2, Ranger and Duck are not in the official comparison.
