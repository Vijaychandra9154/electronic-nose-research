# Experimental Methodology — Draft

This document is a working draft for the first practical experiment.

## Objective

Determine whether a small sensor array can produce repeatable response patterns for a limited, controlled set of odor samples.

## Variables to record

For every measurement, record:

- sample identifier
- sensor identifier/channel
- timestamp
- sensor reading
- exposure start/end
- recovery period
- ambient temperature
- relative humidity
- experimental notes

## Repetition

Each sample should be measured repeatedly rather than relying on a single exposure.

The experimental design should keep separate:

- training measurements;
- validation measurements;
- final test measurements.

## Controls

The setup should include a consistent baseline/reference measurement so that changes caused by the environment or sensor drift can be distinguished from changes associated with the sample.

## Analysis

Start with interpretable methods before using complex models.

Possible sequence:

1. Plot raw sensor responses.
2. Apply baseline correction.
3. Normalize features.
4. Compare repeated measurements.
5. Visualize clusters.
6. Train a simple classifier.
7. Evaluate on held-out measurements.
8. Test sensitivity to temperature, humidity and session changes.

## Evidence standard

Any performance claim should be based on measured experiments and clearly state:

- dataset size;
- classes/samples used;
- train/test split;
- evaluation metric;
- environmental conditions;
- known limitations.
