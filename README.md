# The 4-Box Bullwhip Simulator · Orbital Logic Labs

An interactive browser-based **4-tier MIT Beer Distribution Game & Bullwhip Effect Simulator** created as the companion lab to the **Orbital Logic Labs** YouTube episode:

> **Why Stores Run Out of Things Nobody Is Buying More Of**
> Channel: [@OrbitaLogic](https://www.youtube.com/@OrbitaLogic) · *LOOK CLOSER — Small questions. Big systems.*

---

## Live Interactive Demo

Play directly in your browser (no install required):
👉 **`https://andrefrg.github.io/bullwhip-effect-lab/`**

---

## What You Can Do

1. **Play the 36-Week MIT 4-Box Game (`Retailer` → `Wholesaler` → `Distributor` → `Factory`)**

   - Customer demand starts at **4 cases/week** and steps up once to **8 cases/week** in Week 5—then stays completely flat.
   - Experience realistic **4-week round-trip delays** (2 weeks order mail + 2 weeks shipping), **$0.50/case holding cost**, and **$1.00/case backlog cost**.
   - Compare your final 36-week team cost directly against **Sterman's (1989) MIT average ($2,028)** and the **theoretical optimum (~$204)**.
   - Copy your score with one click to share in the YouTube comments.
2. **Explore the Full Deterministic Sandbox Lab**

   - Tune **Supply-Line Weight ($\beta$)**, **Shortage Gaming**, **Round-Trip Delays**, and **Walmart/P&G Live POS Sharing (VMI)** in real time.
   - Reproduce the exact 4 scenarios featured in Episode 01:


| Scenario (36 weeks · Demand `4 → 8` at Week 5) | Retailer Peak | Factory Peak | Factory / Demand Ratio | Total 4-Tier Cost |
| :----------------------------------------------- | ------------: | -----------: | ---------------------: | ----------------: |
| **Optimal 1-to-1 Pass-Through**                  |           8.0 |          8.0 |              **1.0×** |            $1,112 |
| **Sterman Human Heuristic** ($\beta = 0.33$)     |          11.6 |     **48.8** |              **6.1×** |        **$3,648** |
| **Shortage Gaming Shock** (+ rationing fear)     |          13.4 |    **126.0** |             **15.8×** |        **$7,547** |
| **Live POS Sharing + VMI** (Walmart/P&G)         |          11.4 |     **10.9** |              **1.4×** |  **$662** (−82%) |

---

## Academic References

- **Sterman, J. D. (1989).** *Modeling Managerial Behavior: Misperceptions of Feedback in a Dynamic Decision Making Experiment.* Management Science, 35(3), 321–339. `doi:10.1287/mnsc.35.3.321`
- **Lee, H. L., Padmanabhan, V., & Whang, S. (1997).** *Information Distortion in a Supply Chain: The Bullwhip Effect.* Management Science, 43(4), 546–558. `doi:10.1287/mnsc.43.4.546`

---

## Run Locally

This project is a zero-dependency single-file HTML5 app. Just download or clone the repo and open `index.html` in any modern browser.

## License

MIT License — free to use, share, and adapt in classrooms, workshops, or personal experiments.
