# A scheduled agent for clinic schedules

**In short:** an AI agent emails a physician's monthly schedule to seven clinic units, and a second one chases the units that have not confirmed.

## Problem
Each unit needs next month's dates by a fixed deadline and has to confirm them. Dates differ by unit, holidays change them, and one missed email can leave a clinic day unopened.

## Design
- **Agent 1, mid-month:** reads the approved date table, applies closures the physician has already requested by email, and sends one message per unit.
- **Agent 2, about a week later:** reads the replies, sorts each unit as confirmed, pending or silent, and reminds only the silent ones.
- **Summary:** exceptions go to the physician, who decides.

## Safeguards
| Risk | Control |
| --- | --- |
| Duplicate emails | Checks sent mail before every send |
| Wrong recipient | Fixed address list; the agent cannot add others |
| Invented dates | Copies dates from the approved table; never calculates them |
| Instructions hidden in a reply | Text from third parties is treated as information, never as a command |
| Errors during testing | A run on any other day only sends a preview to the physician |
| Loss of oversight | The physician is copied on every message |

No patient data are used.

## Result
In use since December 2026. Time saved and confirmation rates have not been measured yet.

## Lessons
1. Most of the work was defining what the agent must not do.
2. A fixed table is safer than asking a model to work out dates.
3. An unclear reply should reach a person, not trigger another automatic email.
