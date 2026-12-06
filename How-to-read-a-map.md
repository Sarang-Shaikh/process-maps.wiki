# How to read a map

Each map takes about 5 minutes to read if you follow this order.

## 1. Scope line (30 seconds)

Read where the process starts, where it ends and what is out. If your question sits outside the scope, this is the wrong map.

## 2. As-is diagram (1 minute)

Look for 3 things:

| Look for | Why |
|---|---|
| Arrows that go backwards | Rework loops. This is where time is lost |
| Swimlane crossings | Hand-offs. Each one is a wait |
| Diamonds with a No exit | Exceptions that people handle by hand |

## 3. As-is step table (2 minutes)

Read 2 columns first: **Wait** and **Control**.

| Pattern | Meaning |
|---|---|
| Large wait, Control = Full | Quick win. The team can fix it alone |
| Large wait, Control = None | Needs an agreement with another party |
| Small wait, large touch time | Candidate for automation or assistance |
| Pain point with a number | Evidence. Pain points without numbers are opinions |

## 4. To-be diagram (1 minute)

Check that every human decision point is drawn and that there is a path for when the new system fails or is unsure.

## 5. Delta table (30 seconds)

Every row names the as-is step it fixes. A change that fixes no step should not be there.

| Change type | Read as |
|---|---|
| Eliminate, Simplify, Resequence | Cheap. Do first |
| Assist, Automate | Needs build and testing |
| Integrate | Needs another system's owner |
| Agree | Needs someone outside the team |

## 6. Measures (30 seconds)

Before, target and source. If a before value says to be baselined, measuring it is the first task.

## Process efficiency

Touch time divided by touch time plus wait time. Under 5% is normal for cross-team processes and means the first gains are in waiting, not in working faster.

Back to [[Home]]
