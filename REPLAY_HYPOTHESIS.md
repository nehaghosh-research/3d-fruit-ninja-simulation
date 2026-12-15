# Why the replay worked on Colab but not on Windows

This note separates what was measured from what is only a hypothesis.

## What happened

The notebook first plans a torque trajectory, then replays it without looking at the fruit.

| Run | System | Python | NumPy | MuJoCo | Score |
|---|---|---|---|---|---|
| Saved notebook outputs, before the fix | Google Colab (Linux) | 3.12 | 2.0.2 | 3.4.0 | 60 (6 of 6) |
| Same code, before the fix | Windows 11 | 3.13 | 2.5.5 | 3.4.0 | 20 (2 of 6) |
| After the fix | Windows 11 | 3.13 | 2.5.5 | 3.4.0 | 60 (6 of 6) |

The Windows runs executed the notebook's code cells from a script, skipping the `!pip` cell and the Linux-only `MUJOCO_GL = 'egl'` cell.

## The bug (measured on Windows)

The planner and the replay timed the fruit launches differently:

- The planner uses `step * dt` and launched at steps 0, 1250, 2500, 3750, 5000 and 6250.
- The replay used the accumulated `data.time` and, through floating-point rounding, launched at steps 0, 1251, 2502, 3753, 5003 and 6253.

The arm left its planned path at about 3.67 s, as it reached the second fruit, and missed the last four. The replay cell now launches by step count, so both passes use the same steps. Lead times, controller gains and the planning pass are unchanged.

## Hypothesis: why Colab still hit everything (not tested)

1. Colab's replay probably launched late too, because the rounding in `data.time` follows the same floating-point standard on both systems.
2. A late fruit is touched slightly differently, and the replay cannot correct its course.
3. Differences in NumPy, the operating system and compiled libraries can change the last decimal places of the calculations that produce the torques.
4. On Colab, the disturbance was probably small enough, or fell in a direction, that the arm still passed within 0.15 m of each fruit. On Windows it did not.

The saved Colab hit times differ from the Windows ones (the second fruit at 3.6 s and 3.7 s), which is consistent with the two systems computing slightly different motions. The saved outputs could also come from an earlier version of the code or an older Colab setup.

## How to test it

Run the notebook from before the fix on Colab, with `print(step)` added inside the replay's launch `if` block.

- Late launch steps and a score of 60 would support the hypothesis, without showing which library or platform difference matters.
- Launches at exactly 0, 1250, 2500 and so on would rule out point 1.
- A score of 20 would mean something on Colab has changed since the outputs were saved.

The fixed notebook has not been run on Colab. Its saved outputs are still from the Colab run made before the fix.
