# TechPath demo: speaker cards

Total about 4:50. Keep talking while you tap. If we run long, cut in this order: Tumaini's year sentence → the Static switch-back → the limits sentence in the closing.

---

## HELLEN (Project Manager): about 1:30

**① Opening (0:00–0:30)**. Phone shows "Welcome to TechPath".
> "Good morning. We're Hellen, Mediatrice and Tumaini, and this is TechPath. Many students want a tech career but don't know which path fits them or what to learn first. Roadmap.sh has expert roadmaps for this, but with eighty-six paths and ten thousand skills it's overwhelming. TechPath uses our own machine-learning model to turn that data into a personal roadmap. Mediatrice is our student."

*(Mediatrice and Tumaini take over until 3:40.)*

**② Static vs AI (3:40–4:05)**. You or Mediatrice tap: **⚙ → Study mode: Static → back**.
> "To show what the model adds, this is our control condition, Static mode. Same Backend path, no ML: all one hundred and fifty-four topics, A to Z, no reasons."

[POINT: "Stage 2 · All topics (A-Z)"] → tap **⚙ → AI → back**
> "AI mode gives her thirty-two, in order, each with a reason."

*If it still shows the old list after switching back: tap **Regenerate**.*

**③ Closing (4:05–4:50)**
> "Everything you saw ran on the phone, with no internet and no API key. In our notebook we cleaned the roadmap.sh data to ten thousand two hundred skills, kept twenty percent aside for testing, and tuned the model with five-fold cross-validation. On that test set it was seventy-three percent accurate, and the correct path was in its top three eighty-eight percent of the time. Our limits: it matches words, not meaning, and the stage order is our own rule. The full notebook is ready for code review. Thank you, and we welcome your questions."

Numbers to remember: 86 paths · 10,204 skills · 80/20 split · 5-fold CV · accuracy 0.726 · top-3 0.882 · macro-F1 0.725.

---

## MEDIATRICE (Research Lead, the student, drives the phone): about 1:30

**Before you start:** autocorrect OFF, app on "Welcome to TechPath", Study mode = AI.

**① Persona 1: Amani (0:30–0:50)**
> "Hi, I'm Amani, a first-year."

[TYPE name: `Amani`] → [TAP: **Year 1**]
> "I don't know job titles yet, so I just describe what I want to build."

[TYPE interest: `websites with HTML, CSS, JavaScript and React`] → [TAP: **Next**]

**② Output 1 (0:50–1:00)**. [POINT: Frontend Developer card]
> "I get three career paths. Frontend Developer is top, probability zero point four five, then CSS and React."

*If Frontend isn't shown: tap "None of these? Browse all career paths", filter "front", select it.*

*(Tumaini explains matching, 1:00–1:25.)*

**③ Build the roadmap (1:25–1:40)**
[TAP: **Frontend Developer**] → [TAP: **Confirm**]
> "I'm new, so I'll skip known skills."

[TAP: **Build my roadmap**] → [POINT: "0 of 31 skills done"]
> "My roadmap: thirty-one skills in four stages."

*(Tumaini explains the stages, 1:40–2:10. Scroll slowly when he points at Stage 2, then Stage 3.)*

**④ Open a skill (2:10–2:25)**. In **Stage 3 · Core skills**, it's the 4th card.
[TAP: **React**]
> "I'll open React. Why now: a typical Frontend skill, eighty-eight percent. Then what it means, what it involves, why it matters, and links."

[SCROLL to "Learning resources"]. **Don't tap the links.**

*(Tumaini explains the explanation, 2:25–2:45.)*

**⑤ Persona 2: Wanjiru (2:45–3:25)**
[TAP: back] → [TAP: **⚙**] → [SCROLL to Maintenance] → [TAP: **Reset onboarding**] → [TAP: **Reset**]
> "Now I'm Wanjiru, a third-year."

Leave the name empty → [TAP: **Year 3**] → [TYPE: `server-side APIs and databases`] → [TAP: **Next**]
> "Backend Developer comes first."

[TAP: **Confirm**]
> "I already know Python and Git."

In "Add another skill": [TYPE: `Python`] → **Add** → [TYPE: `Git`] → **Add** (exactly these words, nothing extra) → [TAP: **Build my roadmap**]
[TAP: "2 skills you already know"]
> "And they're already marked done."

*(Tumaini 3:25–3:40, then hand the phone to Hellen or tap for her: ⚙ → Static → back … ⚙ → AI → back.)*

**Expected screens:** Frontend 0.45 / CSS 0.20 / React 0.17 · "0 of 31" · React "88%" · Backend 0.36 · "2 of 32" · Static "154 topics".

---

## TUMAINI (Technical Lead, explains the "how"): about 1:25

**① Matching (1:00–1:25)**. Cards on screen.
> "Behind that, Amani's sentence is cleaned and turned into TF-IDF numbers, where rare words like 'React' count more than common ones. A Logistic Regression model trained in our notebook gives a probability for each of the eighty-six paths. Random guessing would give about one percent, so zero point four five is a strong signal."

**② Stages (1:40–2:10)**
[POINT: "Stage 1 · Foundations"]
> "Every skill here is a real row from the dataset. Nothing is generated, so the app can't invent a skill. Foundations are the path's core topics."

[POINT: "Stage 2 · Closest to your goal"]
> "Stage two is retrieval: cosine similarity compares Amani's sentence with every Frontend skill and keeps the closest five."

[POINT: "Stage 3 · Core skills"]
> "The rest are ranked by how typical the model thinks each skill is of Frontend."

**③ Explanation and links (2:25–2:45)**
[POINT: "What it means"]
> "These sentences come from the dataset's own description of React, not from AI."

[POINT: "Why it matters"]
> "This part is the model's evidence: from React's description alone it predicts Frontend at eighty-eight percent."

[POINT: react.dev]
> "And links always come from the dataset, never the model."

**④ Known skills and year (3:25–3:40)**
> "The app matched what she typed against the skill titles, so she won't relearn them. And because she's a third-year, Foundations is shorter and 'Go further' is longer: twelve skills, not eight."

**Q&A cheat lines**
- *Typicality* = the classifier's P(this path | the skill's own description).
- Stages 3–4 rank skills by 0.6 × typicality + 0.4 × goal similarity. Years 1–2 get 8/10/8; Years 3+ get 5/8/12.
- Known skill = chip ticked, exact title typed, or TF-IDF cosine ≥ 0.60.
- Grid search: C ∈ {1, 10, 30} × n-grams (1,1)/(1,2) → C = 30, (1,2), CV macro-F1 0.696 ± 0.010.
- App model = the same settings refit on all 10,204 rows, so its probabilities differ slightly from the notebook's (Android 0.74 vs 0.66).
- `ModelParityTest` checks that Kotlin matches scikit-learn (TF-IDF, top-3 within 0.002, top-5 skills).
