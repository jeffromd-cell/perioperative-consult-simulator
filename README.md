# Perioperative Consult Simulator

Interactive, case-based perioperative consult simulations for anesthesiology and perioperative medicine learners.

Each case is a single self-contained HTML page with no backend: learners work through the consult stage by stage, answer single- and multi-select checks with immediate per-option rationale, and finish with a debrief that recaps their own choices.

## Cases

| Case | Path | Focus |
|---|---|---|
| The One-Day Knee | `cases/one-day-knee/` | Unaddressed RVSP in HFrEF, systems optimization, site of care, neuraxial vs GA, shared decision-making, hindsight bias |

## Adding a case

1. Copy `cases/one-day-knee/` to `cases/<new-case>/`.
2. Edit the stages, `.qblock` questions (`data-correct="true"` marks correct options), and the patient snapshot.
3. Add a card for it on `index.html`.

## Hosting

Served with GitHub Pages from the `main` branch root. No build step.

---

Fictional patients, built for education. Not clinical guidance for any real patient.
