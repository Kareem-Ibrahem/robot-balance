# Lab 3 · Balance control

I participated in hands-on PD tuning on an ELEGOO Tumbller with my lab group. I tried different gain settings, observed standing stability and response to light taps, and took part in recording trials for later analysis. The observations below are qualitative, not estimates of settling time.

## Observations from physical trials

| Gains | Observation |
|---|---|
| Kp = 30, Kd = 0.5 | Buzzing was reported; the robot fell after the first nudge in an early trial. |
| Kp = 35, Kd = 0.5 | The robot stood and recovered from one light nudge, but fell on the second. |

Buzzing at rest and rocking after a push describe different behavior. The former can be discussed separately from peak tilt, settling time, and whether the robot recovered. The push force was not measured, so these two observations are not a controlled comparison of push tolerance. Raw group logs are not included.

## What I looked for

- **Before a push:** did the robot stand, wobble, buzz, or fall on its own?
- **After a push:** did it recover, keep rocking, or fall?
- **For repeatability:** compare files only after checking the gains in the log headers and flagging trials affected by wheel problems.
