# Experiment 2: Conjunction and Disjunction

## Description

This experiment extends the urn paradigm from Experiment 1 to test causal judgments across four types of causal structures: overdetermined-positive, overdetermined-negative, triple (where all three causes contribute), and scenarios with varying numbers of causes. Participants draw balls from urns and rate the causal responsibility of individual causes and groups of causes (pairs, triples) for outcomes.

The experiment tests whether people's plural causal judgments follow conjunctive or disjunctive patterns — i.e., whether a group of causes is judged as more or less responsible than the sum of its parts.

## Paper

This experiment corresponds to **Experiment 2** in the manuscript.

## How to Run

1. Open `exp-2.html` in a modern web browser (Chrome recommended).
2. The experiment will load and begin with a consent screen.
3. No internet connection is required — all dependencies are bundled locally.

## Group Counterbalancing

The experiment uses **8 between-subjects groups** to counterbalance the order in which four scenario types are presented. Each group sees the same four scenarios but in a different order. The HTML files map to groups as follows:

| File | Group | Description |
|------|-------|-------------|
| `exp-2.html` | 1 | Default entry point (same as Group 1) |
| `exp-2-g1.html` | 1 | Explicit Group 1 |
| `exp-2-g2.html` | 2 | Group 2 |
| `exp-2-g3.html` | 3 | Group 3 |
| `exp-2-g4.html` | 4 | Group 4 |
| `exp-2-g5.html` | 5 | Group 5 |
| `exp-2-g6.html` | 6 | Group 6 |
| `exp-2-g7.html` | 7 | Group 7 |
| `exp-2-g8.html` | 8 | Group 8 |
| `exp-2-random.html` | 9 | Random order (used for piloting) |

In the live experiment, a server-side dispatcher assigned participants to groups evenly. For reviewing purposes, `exp-2.html` (Group 1) provides a representative experience.

## Files

| File | Description |
|------|-------------|
| `exp-2*.html` | Entry points for each counterbalancing group (see table above) |
| `script.js` | Main experiment logic (trial definitions, stimuli, timeline, counterbalancing) |
| `urn-selection.js` | Custom jsPsych plugin for the interactive ball-drawing urn display |
| `extra.css` | Additional styling specific to this experiment |
| `jsp.css` | Base jsPsych styling overrides |
| `lib/` | jsPsych 7 core, plugins, consent form plugin, and helper utilities |

## Notes

- **Data saving is disabled** in this standalone version. The `SaveData()` function has been stubbed out — it originally posted data to a server-side script. To save data locally, uncomment the `localSave` line in `script.js`.
- The experiment was originally hosted on a lab server and recruited participants through Prolific. Prolific-specific elements (completion URLs, ID prompts) remain in the code for transparency but are non-functional in this version.
- The consent form plugin (`Consent-Dec-v7.js`) displays a standard ethics board consent form.

## Dependencies

- [jsPsych 7](https://www.jspsych.org/) (bundled in `lib/`)
- jQuery 1.11.1 (bundled in `lib/`)
