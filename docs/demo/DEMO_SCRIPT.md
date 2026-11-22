# TechPath: ML engine live demo script

**Length:** about 4:50 (limit 3–6 min). **Team:** Hellen Mutemi (PM), Mediatrice Kasongo (Research Lead), Tumaini Wekesa (Technical Lead).
**Device:** one Android phone, mirrored to the projector. The app is `com.techpath.app`, debug build `0.1.0`.

> **Read this first: the app works differently from the original brief.**
> The current app has **no Gemini or other LLM**. Gemini was removed (see `techpath-android/README.md`, "Replacing Gemini"). The app has no `INTERNET` permission, and the whole ML engine runs **on the phone**:
> TF-IDF + Logistic Regression (trained in the notebook) → cosine-similarity retrieval → a fixed set of rules that splits the skills into stages → an explanation built from the dataset's own sentences.
> So nothing in this script says "the AI orders the stages", "validates LLM output" or "falls back when the API fails". Those parts no longer exist. Every number below comes from `model_meta.json`, `pipeline_report.txt`, the notebook outputs, or from running the app's own logic against the bundled assets (see "How the expected outputs were produced" at the end).

---

## 1. Timing table

| # | Time | Speaker | Segment | On screen |
|---|---|---|---|---|
| 1 | 0:00–0:30 | **Hellen** | Opening: the problem and what TechPath does | Onboarding "Welcome to TechPath" |
| 2 | 0:30–0:50 | **Mediatrice** | Persona 1 inputs: name, Year 1, interest | About-you step |
| 3 | 0:50–1:00 | **Mediatrice** | Reads output 1: top-3 career matches | "Best matches for your interest" cards |
| 4 | 1:00–1:25 | **Tumaini** | How matching works (TF-IDF + Logistic Regression) | Same cards |
| 5 | 1:25–1:40 | **Mediatrice** | Picks Frontend, skips skills, builds roadmap; reads output 2 | Roadmap: header + Stage 1 |
| 6 | 1:40–2:10 | **Tumaini** | How the stages are built (retrieval + typicality) | Scrolling the stages |
| 7 | 2:10–2:25 | **Mediatrice** | Opens **React**; reads output 3 | Skill detail: React |
| 8 | 2:25–2:45 | **Tumaini** | How the explanation and links stay grounded | React explanation + resources |
| 9 | 2:45–3:25 | **Mediatrice** | Persona 2: reset, Year 3, interest, Backend, types Python + Git; reads output 4 | Onboarding → Backend roadmap |
| 10 | 3:25–3:40 | **Tumaini** | How known skills and year of study change the roadmap | "2 skills you already know" expanded |
| 11 | 3:40–4:05 | **Hellen** | Static vs AI side by side (what the ML adds) | Settings → Static → roadmap → back to AI |
| 12 | 4:05–4:50 | **Hellen** | Closing: offline, notebook results, limits, hand-off to Q&A | AI roadmap |
| | **4:50** | | **Buffer to 5:00: 0:10 · to the 6:00 hard limit: 1:10** | |

**Time on stage** (476 spoken words at 130 wpm = 3:40, plus about 1:00 of tapping/typing): Hellen ≈ 1:30 · Mediatrice ≈ 1:30 (0:45 speech + typing/tapping) · Tumaini ≈ 1:25.

**Why I changed your suggested split:** Hellen also presents the **Static vs AI comparison** and the **notebook results** in the closing. Static mode is the "control condition" of the study design (it is called that in `Models.kt` and in Settings). It is a project and evaluation point rather than an algorithm, so it suits the PM, and it evens out speaking time. Tumaini's explanations stay short and come straight after each output. Mediatrice reads the facts on screen (the "what"), and Tumaini gives only the "how".

---

## 2. Personas: exact inputs and expected outputs

All expected outputs below come from running the app's own engine logic against the bundled model files (see Section 7). The engine is **deterministic**: the same inputs give the same output every time. The only exception is the "x of N skills done" counter, which depends on progress already saved on the phone (see the checklist).

### Persona 1: "Amani", Year 1, new to tech, wants Frontend

| Screen | Exact input |
|---|---|
| About you | Name: `Amani` · tap **Year 1** · interest box: `websites with HTML, CSS, JavaScript and React` · tap **Next** |
| Choose a career path | Tap the **Frontend Developer** card (it is first and usually already selected) · tap **Confirm** |
| Skills you already have | Select nothing · tap **Build my roadmap** |

**Output 1: career matches** (onboarding step 2, "Best matches for your interest")

| Card | Probability shown | "Closest skills:" | Topics |
|---|---|---|---|
| Frontend Developer | **probability 0.45** | Browsers, Shadow DOM, GitHub Pages, DevTools Usage, React Native | 112 topics |
| CSS | probability 0.20 | JavaScript, Frontend Development, HTML, PostCSS, CSS-in-JS | 103 topics |
| React | probability 0.17 | Styling, GSock, Server APIs, JSX, Component / Libraries | 82 topics |

Changing letter case or punctuation makes no difference. Adding "I want to build …" at the start keeps Frontend first, but its probability drops to 0.29, so type the short phrase.

**Output 2: the roadmap** (title "Amani's roadmap", badge **"AI (ML) roadmap"**, **"0 of 31 skills done"**)

| Stage | Count | Skills (in order) | One-line "why" |
|---|---|---|---|
| Stage 1 · Foundations | 8 | JavaScript, Package Managers, Playwright, Jest, HTML, Cursor, Internet, What is HTTP? | e.g. "A fundamental of Frontend Developer that also appears on 11 other roadmaps." (JavaScript) |
| Stage 2 · Closest to your goal | 5 | Browsers, Shadow DOM, GitHub Pages, DevTools Usage, React Native | "Among the topics most similar to your goal "websites with HTML, CSS, JavaScript and React" (similarity 0.21)." |
| Stage 3 · Core skills | 10 | Electron, Progressive Web Apps, Ionic, **React**, Parcel, Astro, Modern CSS, Rolldown, Eleventy, HTML Templates | "A typical Frontend Developer skill (model probability 88%)." (React) |
| Stage 4 · Go further | 8 | Tailwind CSS, Module Bundlers, Vite, Static Site Generators, esbuild, Next.js, SWC (Speedy Web Compiler), CSS | same pattern |

**Output 3: open React** (Stage 3, 4th card)

- Header: "Frontend Developer" · badge "AI (ML) roadmap" · **Why now:** "A typical Frontend Developer skill (model probability 88%)."
- **What it means:** "React is Facebook's JavaScript library for building user interfaces with reusable components."
- **What it involves:** • Uses virtual DOM for performance and one-way data flow. • Features component-based architecture, works with Redux for state management and React Native for mobile. • Popular for its clarity, speed, and ecosystem.
- **Why it matters for Frontend Developer:** "React is a characteristic Frontend Developer skill: from its description alone, the TechPath model predicts Frontend Developer with 88% probability. It also appears on 4 other roadmaps (AI Engineer, AI Product Builder, Blockchain Developer, …), so it carries over if you change direction."
- Footer: "Explanation built on your phone from the roadmap.sh description and the TechPath ML model."
- **Learning resources:** "Full Stack React Developer Course" (Course · youtube.com) · "React Website" (Official docs · react.dev)

### Persona 2: "Wanjiru", Year 3, knows Python and Git, wants Backend

| Screen | Exact input |
|---|---|
| (switch) | Roadmap ⚙ → Settings → scroll to **Maintenance** → **Reset onboarding** → **Reset** |
| About you | Name: leave empty (saves time) · tap **Year 3** · interest: `server-side APIs and databases` · **Next** |
| Choose a career path | **Backend Developer** is first and selected → **Confirm** |
| Skills you already have | In "Add another skill" type `Python` → **Add** · type `Git` → **Add** · **Build my roadmap** |

> ⚠ Type **exactly** `Python` and `Git`. A typed skill counts as known when it matches a skill title exactly, or when its TF-IDF similarity to a title is at least 0.60. Tested: "Python programming", "git version control", "SQL" and "REST APIs" mark **nothing**, because the extra words pull the similarity under 0.60.
> Don't use **AI Engineer** for this persona. That roadmap has no "Python" or "Git" topic, so nothing would be marked done.

**Output 1:** Backend Developer **0.36** (154 topics) · Computer Science 0.08 · API Design 0.06.

**Output 4: the roadmap** ("Your roadmap", **"2 of 32 skills done"**)

| Stage | Count | Skills |
|---|---|---|
| Stage 1 · Foundations | 7 | collapsed row **"2 skills you already know"** (Git, Python: "You said you already know this.") + GitHub, C#, Java, Ruby, Cursor |
| Stage 2 · Closest to your goal | 5 | Integration Testing (similarity 0.23), Backend Development, Scaling Databases, Throttling, JSON APIs |
| Stage 3 · Core skills | 8 | Learn a Language, Relational Databases, NoSQL databases, Client Side Caching, Server Sent Events, Databases, Elasticsearch, Apache |
| Stage 4 · Go further | 12 | Web Servers, Frontend Basics, Server Security, Sharding strategies, Long Polling, OAuth, … SOAP |

**Year effect (same inputs, Year 1 vs Year 3):** Foundations / Core / Go further = **8 / 10 / 8** for Years 1–2 and **5 / 8 / 12** for Years 3–5. Known skills are added on top of Stage 1, so Wanjiru's shows 5 + 2 = 7.

Optional skill to open if there's time: **Relational Databases** ("A typical Backend Developer skill (model probability 84%)", appears on 3 other roadmaps: ASP.NET Core, Data Engineer, SQL; 4 links). **Don't open "Learn a Language"**: it has no learning links.

### Static vs AI (same Backend input)

| | AI mode | Static mode |
|---|---|---|
| Badge | "AI (ML) roadmap" | "Static roadmap" |
| Stages | 4 stages, **32** chosen skills, each with a "why" | **Stage 1 · Fundamentals (10)** + **Stage 2 · All topics (A-Z) (144)**. All **154** topics, starting ACID, AI Agents, … |
| Known skills | grouped as "2 skills you already know" | not grouped. Git and Python keep their saved "Done" status, so the header reads "2 of 154" |
| Skill detail | What it means / involves / why it matters + model evidence | one "About this skill" card with the raw description |
| Career step | top-3 predicted matches | plain list of all 86 paths, no prediction |

---

## 3. Full script

Cues: `[TAP: …]`, `[TYPE: …]`, `[POINT: …]`, `[SCROLL]`. Lines in quotation marks are spoken. Keep talking while you tap.

### 1 · Hellen: Opening (0:00–0:30)
`[Phone shows "Welcome to TechPath"]`
"Good morning. We're Hellen, Mediatrice and Tumaini, and this is TechPath. Many students want a tech career but don't know which path fits them or what to learn first. Roadmap.sh has expert roadmaps for this, but with eighty-six paths and ten thousand skills it's overwhelming. TechPath uses our own machine-learning model to turn that data into a personal roadmap. Mediatrice is our student."

### 2 · Mediatrice: Persona 1 inputs (0:30–0:50)
"Hi, I'm Amani, a first-year." `[TYPE: Amani]` `[TAP: Year 1]`
"I don't know job titles yet, so I just describe what I want to build." `[TYPE: websites with HTML, CSS, JavaScript and React]` `[TAP: Next]`

### 3 · Mediatrice: Output 1 (0:50–1:00)
`[POINT: Frontend Developer card]`
"I get three career paths. Frontend Developer is top, probability zero point four five, then CSS and React."

### 4 · Tumaini: How matching works (1:00–1:25)
"Behind that, Amani's sentence is cleaned and turned into TF-IDF numbers, where rare words like 'React' count more than common ones. A Logistic Regression model trained in our notebook gives a probability for each of the eighty-six paths. Random guessing would give about one percent, so zero point four five is a strong signal."

### 5 · Mediatrice: Choose path → Output 2 (1:25–1:40)
`[TAP: Frontend Developer]` `[TAP: Confirm]` "I'm new, so I'll skip known skills." `[TAP: Build my roadmap]`
`[POINT: "0 of 31 skills done"]` "My roadmap: thirty-one skills in four stages."

### 6 · Tumaini: How the stages are built (1:40–2:10)
`[POINT: "Stage 1 · Foundations"]`
"Every skill here is a real row from the dataset. Nothing is generated, so the app can't invent a skill. Foundations are the path's core topics." `[SCROLL]` `[POINT: "Stage 2 · Closest to your goal"]` "Stage two is retrieval: cosine similarity compares Amani's sentence with every Frontend skill and keeps the closest five." `[SCROLL]` "The rest are ranked by how typical the model thinks each skill is of Frontend."

### 7 · Mediatrice: Open a skill → Output 3 (2:10–2:25)
`[TAP: React]`
"I'll open React. Why now: a typical Frontend skill, eighty-eight percent. Then what it means, what it involves, why it matters, and links." `[SCROLL to "Learning resources"]`

### 8 · Tumaini: Grounded explanation and links (2:25–2:45)
`[POINT: "What it means"]` "These sentences come from the dataset's own description of React, not from AI."
`[POINT: "Why it matters"]` "This part is the model's evidence: from React's description alone it predicts Frontend at eighty-eight percent."
`[POINT: react.dev]` "And links always come from the dataset, never the model."

### 9 · Mediatrice: Persona 2 → Output 4 (2:45–3:25)
`[TAP: back]` `[TAP: ⚙]` `[SCROLL]` `[TAP: Reset onboarding]` `[TAP: Reset]`
"Now I'm Wanjiru, a third-year." `[TAP: Year 3]` `[TYPE: server-side APIs and databases]` `[TAP: Next]`
"Backend Developer comes first." `[TAP: Confirm]` "I already know Python and Git." `[TYPE: Python]` `[TAP: Add]` `[TYPE: Git]` `[TAP: Add]` `[TAP: Build my roadmap]`
`[TAP: "2 skills you already know"]` "And they're already marked done."

### 10 · Tumaini: Known skills and year (3:25–3:40)
"The app matched what she typed against the skill titles, so she won't relearn them. And because she's a third-year, Foundations is shorter and 'Go further' is longer: twelve skills, not eight."

### 11 · Hellen: Static vs AI (3:40–4:05)
`[TAP: ⚙]` `[TAP: Study mode → Static]` `[TAP: back]`
"To show what the model adds, this is our control condition, Static mode. Same Backend path, no ML: all one hundred and fifty-four topics, A to Z, no reasons." `[POINT: "Stage 2 · All topics (A-Z)"]`
`[TAP: ⚙]` `[TAP: AI]` `[TAP: back]` "AI mode gives her thirty-two, in order, each with a reason."

### 12 · Hellen: Closing and results (4:05–4:45)
"Everything you saw ran on the phone, with no internet and no API key. In our notebook we cleaned the roadmap.sh data to ten thousand two hundred skills, kept twenty percent aside for testing, and tuned the model with five-fold cross-validation. On that test set it was seventy-three percent accurate, and the correct path was in its top three eighty-eight percent of the time. Our limits: it matches words, not meaning, and the stage order is our own rule. The full notebook is ready for code review. Thank you, and we welcome your questions."

---

## 4. Technical explanations (reference: plain-language and backed by the code)

| Output | What actually happens | Code |
|---|---|---|
| Career matches | Text → `TextCleaner.clean` (same 7 steps as the notebook's `clean_text`) → `TfidfVectorizer.transform` (unigrams + bigrams, English stop words, sublinear tf, L2 norm, vocabulary of 64,825 terms) → `CareerClassifier.predictProba` = softmax(W·x + b) over 86 classes → top 3. If the student typed a path's exact name, that path goes first. Each card's "Closest skills" = top 5 by cosine on that path. | `core/Retrieval.kt` `CareerMatcher.topMatches`; `RoadmapRepository.matchCareers` |
| Skill chips | The path's core topics + the 18 skills most similar to the interest, duplicates removed. | `RoadmapRepository.suggestedSkills` |
| Known skills | Chip ticked, exact title typed, or cosine(TF-IDF(typed), TF-IDF(title)) ≥ 0.60 (can be changed in Settings). | `SkillGap.knownNodeIds` |
| Stages | **Foundations:** core topics sorted by how many roadmaps share them, then typicality; 8 (Y1–2) / 5 (Y3+). **Closest to your goal:** top 5 by cosine(goal, skill). **Core skills / Go further:** the rest ranked by 0.6·typicality + 0.4·(relevance ÷ max relevance); 10+8 (Y1–2) / 8+12 (Y3+). *Typicality* = P(this path \| skill's own text) from the classifier. | `core/Roadmaps.kt` `MlRoadmap.build` |
| "Core" flag | Chosen offline by the pipeline: titles that look like fundamentals ("Introduction", "Basics", …), how many paths share the title, and closeness to the path's centroid. Max 10 per path. | `pipeline/train_model.py` (`FUNDAMENTALS`, `MAX_CORE`) |
| Explanation | Extractive: the first 1–2 sentences of the dataset description → "What it means"; the next up to 5 → "What it involves". "Why it matters" is built from rules using typicality (≥ 50 % "characteristic", ≥ 15 % "clearly linked", otherwise "general skill"), other roadmaps with the same title, the core flag and the roadmap's reason. | `SkillExplainer.explain` |
| Links | Parsed from the dataset's `courses / articles / official_docs / videos / opensource` columns at export time and stored in `nodes.json`. They open in the phone's browser. | `ResourceParser`, `train_model.py parse_resources` |
| Notebook ↔ app | `pipeline/train_model.py` repeats the notebook's cleaning and model (C = 30, n-grams (1,2)), reports test metrics from the same 80/20 split (seed 42), then **refits on all 10,204 rows** and exports vocab/IDF/weights (float16) to `app/src/main/assets/model/`. `ModelParityTest` checks that Kotlin matches scikit-learn (cleaned text, TF-IDF values, top-3 probabilities within 0.002, top-5 skills). | `train_model.py`, `core/src/test/.../ModelParityTest.kt` |

---

## 5. Risks and backup plan

### Pre-demo checklist (the evening before, then again 15 minutes before)
- [ ] **Install the APK built from the current code** (`./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`). I built it on 22 Nov; the build succeeded and all 22 core unit tests passed.
- [ ] **Clear the app's data before the demo** (`adb shell pm clear com.techpath.app`, or Android Settings → Apps → TechPath → Storage → Clear storage). Rehearsals leave "Done" statuses for frontend/backend, and those survive **Reset onboarding**, so the "x of N skills done" counters would be wrong. Clearing also resets the known-skill threshold and the study mode to AI.
- [ ] After clearing, **open the app once** so the 8.9 MB `nodes.json` and the 11 MB model load before you go on. Then leave it on the "Welcome to TechPath" screen. Cold-start load time on your phone: [VERIFY]. Roadmap build time: [VERIFY]. It is logged as `durationMs` in the event log.
- [ ] Check **Settings → Study mode = AI**.
- [ ] No API key is needed. **Wi-Fi/data is needed only for opening "Learning resources" links** in the browser. Check that react.dev opens.
- [ ] Phone charged above 80 %, Do Not Disturb on, auto-rotate off, keyboard autocorrect **off** (so "JavaScript" doesn't get changed), font size normal.
- [ ] Screen mirroring tested on the room's projector (scrcpy over USB is the most reliable: `scrcpy --stay-awake`).
- [ ] Copy the two interest phrases into the keyboard clipboard as a fallback for slow typing.
- [ ] **Record a full backup run** with the same inputs (`adb shell screenrecord /sdcard/techpath_demo.mp4` or the phone's own recorder) and keep it on the laptop.
- [ ] One full timed rehearsal: aim for 4:40–4:55.

### What could go wrong live, and what to do

| Risk | Likelihood | Response |
|---|---|---|
| "AI call fails" | **Can't happen.** There is no AI call. | Use it as a talking point: "Everything you saw ran on the phone. We can turn on airplane mode and it still works." (Optional: turn on airplane mode before persona 2 to prove it. Only the resource links would stop opening.) |
| Typo in the interest | Medium | Matching is fairly robust to case and punctuation. If Frontend isn't in the top 3, tap **"None of these? Browse all career paths"**, filter for "front" and select it. Say: "The model shows its top three, and the student can always choose." |
| Resource link doesn't open (no internet, or browser picker appears) | Medium | Don't open links. Pointing at them is enough. Say: "Links open in the browser; that is the only part that needs internet." |
| Mode switch doesn't rebuild the roadmap | Low | The roadmap rebuilds automatically **once** per path and mode. If toggling again shows the old list, tap **Regenerate**. |
| Year chip not tapped (stays Year 1) | Low | Persona 2 then shows 10/10/8 instead of 5/8/12. Tumaini says "In Year 3 Foundations would be shorter" and moves on. |
| Mirroring fails | Low | Switch to the backup video. Mediatrice narrates over it with the same lines. |
| Running over time | Medium | Cut optional lines in this order: (a) persona 2 skill open (already optional); (b) Tumaini segment 10 cut to its first sentence; (c) skip the Static switch-back (just say "AI mode gives her thirty-two"); (d) drop the limits sentence from the closing (it's covered in Q&A). |

---

## 6. Likely lecturer questions (answers from the code)

1. **"Why RAG and not just an LLM? Where's the generation?"**
   The app now uses **retrieval plus classification, with no generation**. Every skill, sentence and link shown is a row from the roadmap.sh dataset, retrieved by cosine similarity and ranked using the classifier's probabilities. We removed Gemini for four reasons: it works offline with no API key, the same input always gives the same output, it can't invent skills, and we can unit-test it against Python. (Note: the notebook's opening still says "Retrieval Augmented Generation framework". See notebook gap #2.)

2. **"How did you validate the model?"**
   We used an 80/20 stratified train/test split (8,163 / 2,041 rows, seed 42). We tuned C ∈ {1, 10, 30} and n-grams (1,1)/(1,2) with 5-fold stratified cross-validation, and TF-IDF was refitted inside each fold so no test words leaked into training. The best setting was C = 30 with unigrams + bigrams: CV macro-F1 0.696 ± 0.010. We used the test set once at the end. In the app, `ModelParityTest` checks that Kotlin reproduces scikit-learn.

3. **"What were your metrics?"**
   On the held-out test set: accuracy **0.726**, macro-F1 **0.725**, top-3 accuracy **0.882**. Random guessing gets 0.012. The weakest paths are r-programming (F1 0.11), r (0.15), backend (0.21) and frontend (0.38), because many skills such as Git and HTML appear on several roadmaps. The easiest are ai-red-teaming (1.00), engineering-manager and mongodb (0.98).

4. **"How do you stop it inventing skills?"**
   Nothing is generated. A roadmap item is a `nodeId` from `nodes.json`. The explanation is cut from the dataset description (`SkillExplainer`). Links are parsed from the dataset's resource columns. The model only **ranks**; it never writes.

5. **"Why does the app show Android 0.74 when the notebook shows 0.66?"**
   After evaluation, the pipeline refits the same settings on **all** 10,204 rows for the app (`fit_on: all`). The metrics we report come from the 80/20 evaluation, before the refit. That is standard practice, but the probabilities shift slightly.

6. **"Where does the data come from? What about permissions and privacy?"**
   The data comes from the roadmap.sh open-source repository (`nilbuild/developer-roadmap` on GitHub), which we converted from JSON to CSV. The About screen credits "© roadmap.sh contributors". Licence terms for reusing roadmap.sh content: [VERIFY] (check the repo's LICENSE before claiming anything). The app has no INTERNET permission. The profile, progress and an anonymised event log (a random participant ID, no name) stay on the device and leave it only through a manual CSV export.

7. **"Why Logistic Regression?"**
   It gives probabilities, which we need for the top 3, the "typicality" score and opportunity relevance. It is fast, its word weights are easy to interpret, and it is small enough for a phone (about 11 MB of float16 weights). *Honest gap:* the notebook imports LinearSVC, Naive Bayes, KNN and a Dummy baseline but **doesn't run the comparison** yet (notebook gap #1).

8. **"What are the limitations?"**
   TF-IDF matches **words, not meaning**: "React" in the goal pulls in "React Native", and "Python programming" doesn't count as knowing "Python". The stage order and the 0.6/0.4 blend are rules we designed, not learned from data or checked by experts. The dataset has no prerequisite information. Short or vague interests give low probabilities. 967 of the 10,204 skills have no learning links. Opportunities are sample data.

---

## 7. How the expected outputs were produced

- `./gradlew :core:test assembleDebug` on 22 Nov 2026: **BUILD SUCCESSFUL**. EngineTest 11/11, ModelParityTest 6/6, ResourceParserTest 5/5. Not run on a phone or emulator (no device connected). **Do one full on-device rehearsal.**
- The persona outputs come from a Python replica of `MlRoadmap`, `SkillGap`, `CareerMatcher`, `SkillExplainer` and `suggestedSkills` that reads the **bundled** `assets/model/*`, `nodes.json` and `careers.json`. The replica reproduces all 7 cases in `model_parity_fixture.json` exactly (top-3 paths and probabilities, top-5 skills), and that fixture is what the Kotlin tests check against.
- Metrics: `assets/model/model_meta.json` and `pipeline/pipeline_report.txt`, which match the notebook's printed outputs (cells 32, 34, 37, 38).
