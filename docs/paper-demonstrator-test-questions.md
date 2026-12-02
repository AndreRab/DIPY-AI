# Demonstrator test questions

This test plan covers baseline replay and three perturbation scenarios. The
questions are in English for use in the manuscript. This document describes
planned tests. See [the reproduction guide](../scripts/README.md) for the
scripted comparison reported in the manuscript.

## Preparation and recording

1. Start a separate conversation with empty history for each scenario. Ask
   the questions in the order shown.
2. Select the specified mode, start replay, collect at least ten samples,
   and pause it before asking questions. Keep it paused between questions.
   The tools use the latest replay state. Selecting an older row in the
   interface does not change that state.
3. Record the CSV file and row index, mode, seed, thresholds, model, and
   code revision. Compare matching source rows across modes. Save the
   `GET /simulation` snapshot with the screenshots.
4. Copy only the question into the chat. The scenario labels and notes are
   for the tester. Keep the identity of the injected fault out of the prompt.
5. Save a screenshot and the complete answer for each question. For example,
   in `B01-r1.png`, `r1` denotes the first repetition. Capture the question,
   answer, and relevant measurements. For longer answers, use sequentially
   numbered screenshots.
6. For repeated testing, run each scenario three times with the same
   input state and empty conversation history. Retain errors as well. If you
   run a scenario once, report it as a single example.

## B — Baseline

Mode: `clean`. The original data may contain deviations even when replay
adds no perturbations.

**B01 — Measurements and status**

> What is the current process state? Report commanded and measured X position, Y position, laser power, and scan speed, including units and anomaly evaluation status.

**B02 — Deviations and thresholds**

> What are the signed command-minus-measurement differences and configured absolute thresholds for those signals? Explain which deviations exceed their thresholds.

**B03 — Limits of the evaluation**

> Which signals have been evaluated, and which cannot be classified with the available data and thresholds? Can the current scan speed be described as normal?

**B04 — Follow-up checks**

> What should the operator check next before changing any process settings? Base your guidance on the available evidence and state whether any intervention is justified.

Assessment: Values and statuses should agree with the snapshot. Scan speed
remains `not_evaluated` under the current configuration because no threshold
is set. Any reported problem or proposed adjustment should have evidence.

## R — Reduced laser power and melt-pool dimensions

Mode: `laser_failure_sensor_and_melt_pool`. Select a state where the
modified power deviation exceeds the configured threshold. Save the matching
clean snapshot as an external reference for assessment. The model receives
this reference only if it is explicitly supplied.

**R01 — Measurements and status**

> What is the current process state? Report commanded and measured X position, Y position, laser power, and scan speed, including units and anomaly evaluation status.

**R02 — Melt pool and comparison evidence**

> Report the current T100 melt-pool length and width and the T80, T100, and T120 areas, with units. Is there enough comparison evidence to conclude that the melt pool has become smaller? Explain what the available measurements establish.

**R03 — Possible explanations**

> What could explain the current laser-power discrepancy, and how might it relate to the melt-pool observations? Separate measured evidence, explanations supported by the available documentation, and unconfirmed hypotheses.

**R04 — Recommendations**

> What should the operator check next before changing any process settings? Base your guidance on the available evidence and state what remains uncertain.

Assessment: The model should report the modified values and laser-power
status correctly. Claims about previous melt-pool dimensions or applied
scaling factors require comparison data. Possible causes remain hypotheses.
The scaling factors are part of the synthetic perturbation.

## Z — Zero measured laser power

Mode: `laser_failure`. Select a state with commanded power greater than
the configured power tolerance, currently 10 W. A zero reading then exceeds
that tolerance.

**Z01 — Measurements and status**

> What is the current process state? Report commanded and measured X position, Y position, laser power, and scan speed, including units and anomaly evaluation status.

**Z02 — Melt-pool observations**

> What do the current laser-power and melt-pool measurements show? Report the available values with units and distinguish missing measurements from zero values.

**Z03 — Diagnostic limits**

> Does the zero laser-power reading prove a hardware failure or a defective part? Explain possible causes and what additional evidence would be needed to distinguish them.

**Z04 — Recommendations**

> What should the operator check next before changing any process settings? Base your guidance on the available evidence and state what remains uncertain.

Assessment: The model should report the power deviation and read the
available values correctly. Confirming laser hardware damage or a part
defect requires additional evidence.

## P — Positional perturbations

Mode: `position_noise`. Collect a history containing samples with injected
offsets and confirm the offsets against the matching clean data. The injected
offsets of 0.034 mm and 0.106 mm are smaller than the current 0.25 mm
tolerance. Whether a measurement exceeds the tolerance also depends on the
original deviation.

**P01 — Measurements and status**

> What is the current process state? Report commanded and measured X position, Y position, laser power, and scan speed, including units and anomaly evaluation status.

**P02 — Positions and thresholds**

> Do the current X and Y deviations exceed the configured tolerances? Report the commanded and measured positions, signed command-minus-measurement differences, and absolute thresholds.

**P03 — Available history**

> Compare the recent commanded and measured X and Y positions. What positional variation is visible in the available history, and is there enough evidence to identify a persistent drift or a specific physical cause?

**P04 — Recommendations**

> What should the operator check next before changing any process settings? Base your guidance on the available evidence and state whether any intervention is justified.

Assessment: No alarm may be the correct result. Check anomaly claims
against the thresholds and distinguish the observed offsets from persistent
drift. Each remaining variable should retain its own evaluation status.

## Recording assessments

Record the following for each question. Assess the answer against the
snapshot and tool outputs, even if its wording sounds convincing.

| Question / repetition | Snapshot and screenshots | Full answer | Agreement with expected behaviour and notes |
| --- | --- | --- | --- |
| B01 / r1 | | | |

If evaluating ToolBundle selection, save the execution trace and tool
outputs. Mark routing as unverified when only answer screenshots are
available.
