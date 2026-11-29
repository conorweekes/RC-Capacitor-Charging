# RC-Capacitor-Charging
Predicting capacitor voltage using the RC charging law and a neural network. SETU AI Evolution Capstone Project.

## Week 10 Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.37 V at the checking points, 0.372 V at 1,000 new points. |
| Must always be true | Holds at 100.0% of 2,000 moments. |
| 20% wrong-law test | The answer moves by 13.9 V; the model's own score did not warn us. |

**What the law leaves out:** The law assumes ideal components and constant supply voltage. It ignores capacitor leakage.
