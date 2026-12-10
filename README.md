# Good2Give: Know Before You Donate ♻️

A mobile app concept that helps people check whether an unwanted item is suitable to donate **before** they take it to an op shop, so fewer unusable donations end up costing charities money.

Group project for INFO3315 (Human-Computer Interaction) at the University of Sydney, 2026. Supports **UN SDG 12.5**: substantially reduce waste through prevention, reduction, recycling and reuse.

🔗 **[Try the interactive Figma prototype](https://www.figma.com/proto/bzzw6ZjuxTwBvVIHhLWXIa/Good2Give_Prototype?node-id=89-757&p=f&t=BW9h8hPCP9iZDlMp-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=89%3A757&show-proto-sidebar=1)**

---

## 🧩 The problem

Donors often can't tell whether an item is still good enough to give.

- Half of people leaving items at charity bins don't realise they may end up as waste *(NSW EPA)*
- Charities spend up to **$18 million a year** managing dumping and unusable donations *(Charitable Reuse Australia)*
- Existing tools like Recycle Mate and Planet Ark help with recycling and locations, but **none check an item's condition before it's donated**

---

## 💡 The solution

1. **📸 Snap:** take up to 3 photos of the item
2. **❓ Answer:** a few quick condition questions about what a photo can't show (smell, damp, missing parts, whether it works)
3. **✅ Get a result:** one of three outcomes, always with reasons:
   - 🟢 **Likely suitable**
   - 🟡 **Check with the shop first**
   - 🔴 **Unlikely suitable**
4. **➡️ Next step:** find a nearby op shop, or explore alternatives: **fix at home, recycle or dispose**

Users also earn points and level up for following recommendations, and can view past results in History.

---

## 🔍 Research

| Method | Participants | Key insight |
| --- | --- | --- |
| Semi-structured interviews | 2 op-shop managers | **Saleability ≠ usability.** "Their definition of 'still usable' is different from our definition of 'something a customer will buy.'" |
| Online questionnaire | 20 donors | **89%** are unsure if an item is "good enough" at least sometimes |
| | | **90%** prefer a check that uses a photo |
| | | **75%** want to know suitability and recycling options |

Interview data was analysed with **reflexive thematic analysis** (4 themes), and survey data with descriptive statistics. Together they produced **12 prioritised requirements** using **MoSCoW**.

> "You can't smell a photo." (Op-shop manager)
>
> This is why the app combines photos with condition questions.

---

## 🎨 Design process

We followed the interaction design lifecycle: requirements → design → prototype → evaluate → refine.

| Stage | What we did | What changed |
| --- | --- | --- |
| **Conceptual models** | Compared 3 models: Photo-based Assistant, Checklist Inspector, Trip Sorter | Chose the Photo-based Assistant, the one best supported by research |
| **Storyboard evaluation** | Think-aloud review with 3 potential users | Branching paths per result, "why this result" before alternatives, guest option |
| **Cognitive walkthrough** | 3 scenarios, 8 findings | Labelled bottom tabs, photo tips, condition questions and loading screen, "shops make the final decision" reminder |
| **High-fidelity prototype** | Interactive Figma prototype | Full flows for 3 sample items (denim jacket, chipped mug, broken toaster) |
| **Usability testing** | Think-aloud study with 3 users, 3 tasks, ISO 9241-11 measures | 9 problems found and rated with Nielsen's severity scale, 7 fixed |

---

## 🧪 Usability test results

| Task | Completion | Avg time | Avg ease (1–5) |
| --- | --- | --- | --- |
| 1. Assess an item and find a drop-off shop | 1 Success, 2 Partial | 54.7s | 4.0 |
| 2. Explore alternative disposal options | 2 Success, 1 Partial | 31.7s | 4.0 |
| 3. Check your points and progress | 1 Success, 2 Partial | 100.7s | 3.3 |

All 9 attempts were completed **without assistance**. One participant called the app "intuitive" and "easy to assess an item".

**Key fixes after testing:**
- Made **"Assess an item"** the main button on Home
- Added a **"View Progress"** link and a **Rewards** section to Profile
- Linked every alternative option to a real disposal-locations page
- Fixed back navigation after results

**Key learning:** the flows built directly from user research performed best, while the points system, which wasn't based on research, performed worst. Features without research behind them need early testing.

---

## 🙋‍♀️ My contributions

- Wrote the **plan for real-world evaluation**: an 8-week field study with partner op shops, measuring rejection rate, how often the app's results match staff decisions, and donor confidence
- Prepared the report **appendices**
- Ran **Task 2** (alternative disposal options) during usability testing

---

## 🛠️ Tools & methods

`Figma` `User interviews` `Surveys` `Thematic analysis` `PACT analysis` `MoSCoW` `Conceptual models` `Storyboarding` `Cognitive walkthrough` `Think-aloud usability testing` `Nielsen severity ratings`

---

## 📄 Documents

| Document | Description |
| --- | --- |
| [Requirements Report](./docs/1-Requirements-Report.pdf) | Part 1 research: interviews, survey, PACT analysis and requirements |
| [Prototype Overview](./docs/2-Prototype-Overview.pdf) | Screens, user flows and prototype instructions |
| [Final Report](./docs/3-Final-Report.pdf) | Design evolution, usability testing and refinements |
| [Poster](./docs/4-Poster.pdf) | One-page project summary |
| [Usability Test Tasks](./docs/5-Usability-Test-Tasks.pdf) | Participant task sheet |

---

## 👥 Team

Elias Noorzad, Kevin, Fiona, Regina Theodora and Yusen.
