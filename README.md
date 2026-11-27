# TechPath (Android)

TechPath is an Android app that helps technology students pick a career path and plan which skills to learn.
A student describes, in their own words, the work they want to do. The app then:

1. predicts the most likely **career paths** (with a probability for each),
2. builds a **staged skills roadmap** for the chosen path, marking skills they already know,
3. explains each skill and links to **learning resources**,
4. lists **opportunities** (internships, attachments, entry-level jobs) ranked by relevance, and
5. offers short **career guides** (CVs, interviews, LinkedIn, GitHub, ...).

All the AI runs **on the phone**, in Kotlin: TF-IDF + Logistic Regression + cosine similarity, trained in
the `SemProject_MLEngine` project. **No API key, no internet connection and no external AI service.**

Group: Tumaini Wekesa (189813) · Kasongo Wasingya Mediatrice (190013) · Mutemi Hellen Nzisa (179581)

**Tech stack:** Kotlin 2.4 · Jetpack Compose + Material 3 · Navigation Compose · ViewModel + `StateFlow` ·
Coroutines/Flow · Room · DataStore · kotlinx.serialization · minSdk 26, targetSdk 36.

---

## Kotlin code tour

```
app  = app/src/main/java/com/techpath/app
core = core/src/main/kotlin/com/techpath/core

1  app/TechPathApp.kt, MainActivity.kt
   Starts the app; one Activity hands over to Compose.
2  app/AppContainer.kt
   Creates every service once (manual DI).
3  app/ui/TechPathRoot.kt
   Shows onboarding or the tabs; all navigation routes.
4  app/data/Settings.kt
   Saves the student's profile with DataStore (Flow).
5  app/data/db/Database.kt
   Room tables for roadmaps and progress, as live Flows.
6  app/data/KnowledgeBase.kt
   Loads the ML model from assets once, in background.
7  core/TextCleaner.kt, Tfidf.kt
   Cleans the text and turns it into TF-IDF numbers.
8  core/CareerClassifier.kt
   Logistic Regression: predicts the top-3 careers.
9  core/Retrieval.kt, Roadmaps.kt
   Cosine similarity ranks skills into a staged roadmap.
10 app/data/RoadmapRepository.kt
   Runs the ML steps and saves the roadmap in Room.
11 app/ui/roadmap/RoadmapScreen.kt
   ViewModel (StateFlow) + Compose UI for the roadmap.
12 core/src/test/.../ModelParityTest.kt
   Checks Kotlin gives the same answers as Python.
```

---

## Run it in Android Studio

**You do not need to run any command first.** The trained model and all data files are already in
`app/src/main/assets/`.

| Requirement | Version |
|---|---|
| Android Studio | a recent stable release (must support Android Gradle Plugin 9.4) |
| JDK used by Gradle | 17 or newer (Android Studio's bundled JDK is fine) |
| Android SDK | Platform **37** (compileSdk); Android Studio offers to install it |
| Emulator | any phone image with **API 26 or newer**; API 34-36 recommended |

1. **File → Open** and select the **`techpath-android`** folder itself (the one with `settings.gradle.kts`).
   Do not open `app/`, `core/` or `SemProject_MLEngine`.
2. Let the **Gradle sync** finish (the first one downloads Gradle and libraries and needs internet). Accept
   any prompt to install missing SDK components.
3. If you have no virtual phone: **Tools → Device Manager → +** → pick a phone → system image API 34-36 →
   **Finish**.
4. Select the **`app`** run configuration and your phone, then press **Run ▶** (Shift+F10). The first
   launch shows onboarding. Loading the model takes a few seconds on an emulator.

---

## How the model was trained

TechPath follows the method in `SemProject_MLEngine/RoadmapSH1_Exploration.ipynb`. Training is done offline
in Python ([pipeline/train_model.py](pipeline/train_model.py)); its output is committed in `assets/`, and
the phone only runs predictions.

```mermaid
flowchart LR
    subgraph Offline["Offline: pipeline/train_model.py (Python, scikit-learn)"]
        CSV[roadmap_dataset.csv<br/>10,634 rows, 93 paths] --> Clean[clean_text + cleaning steps<br/>10,204 skills, 86 paths]
        Clean --> Train[TF-IDF 1-2 grams<br/>+ Logistic Regression C=30]
        Train --> Eval[80/20 test:<br/>acc 0.726, F1 0.725, top-3 0.882]
        Train --> Export[(assets/model/*<br/>careers.json, nodes.json)]
    end
    subgraph Phone["On the phone (Kotlin, core module)"]
        Export --> Load[Load vocabulary, IDF,<br/>weights, skill vectors]
        Text[Student's interest] --> C[clean_text]
        C --> V[TF-IDF vector]
        V --> LR[Logistic Regression<br/>softmax → top-3 paths]
        V --> Cos[Cosine similarity<br/>vs skills on the path]
        LR --> Pick[Student confirms a path]
        Pick --> Cos
        Cos --> RM[Staged roadmap<br/>+ known skills]
    end
```

**Data cleaning** (from roadmap.sh, 10,634 rows, 93 paths): drop rows with no title/description (10,604) →
drop duplicates (10,296) → drop descriptions under 10 words (10,293) → keep paths with at least 30 skills
(**10,204 skills, 86 paths**). The model input is `title + ". " + description` after `clean_text`.

**Model:** TF-IDF (English stop words, 1-2 grams, `min_df=2`, `sublinear_tf=True`, 64,825 features) +
multinomial Logistic Regression (`C = 30`, chosen by 5-fold grid search, CV macro-F1 0.696). On an 80/20
stratified split: accuracy **0.726**, macro-F1 **0.725**, top-3 accuracy **0.882**. The shipped model is
refitted on all 10,204 skills with the same settings.

**Where each model output is used in the app**

| Feature | Screen | What the engine does |
|---|---|---|
| Career matching | Onboarding, Switch career | top 3 paths with probabilities + 5 closest skills per path |
| Skill suggestions | Onboarding step 3 | the path's core topics + skills most similar to the interest |
| Skill gap | Roadmap | known if ticked, typed exactly, or cosine ≥ **0.60** with a typed skill (adjustable in Settings) |
| Roadmap | Roadmap tab | relevance (cosine) + typicality (classifier) → four stages, each skill with a "why" |
| Skill explanation | Skill detail | dataset description + model evidence (typicality, other roadmaps sharing the skill) |
| Opportunity relevance | Opportunities tab | P(student's path \| listing text) |

The previous version used the Gemini API. That has been removed completely (API-key setting, network
client, OkHttp and the `INTERNET` permission).

---

## Screens and routes

One activity (`MainActivity`) and Navigation Compose; routes are in
[TechPathRoot.kt](app/src/main/java/com/techpath/app/ui/TechPathRoot.kt). Onboarding is not a route:
`TechPathRoot` shows it until the `onboarded` flag is set. To see it again: **Settings → Reset onboarding**.

| Screen | Route | File (under `ui/`) |
|---|---|---|
| Onboarding (About you → Choose a career → Skills you have) | *(none)* | `onboarding/OnboardingScreen.kt`, `CareerChoice.kt` |
| **Roadmap** (start screen, tab) | `roadmap` | `roadmap/RoadmapScreen.kt` |
| Skill detail | `skill/{path}/{nodeId}` | `roadmap/SkillDetailScreen.kt` |
| Switch career path | `career_picker` | `roadmap/CareerPickerScreen.kt` |
| **Opportunities** (tab) | `opportunities` | `opportunities/OpportunitiesScreen.kt` |
| **Resources** / Career hub (tab) | `resources` | `hub/HubScreen.kt` |
| Article | `article/{id}` | `hub/HubScreen.kt` (`ArticleScreen`) |
| Settings | `settings` | `settings/SettingsScreen.kt` |
| About & AI use | `about` | `settings/AboutScreen.kt` |

- **Roadmap:** progress, **Regenerate**, **Switch career**; stages with progress bars; tap a skill's circle
  to cycle *Not started → Learning → Done*.
- **Skill detail:** "Why now", status selector, *What it means / What it involves / Why it matters*, and
  learning resources that open in the browser.
- **Opportunities:** 20 **fictional sample** listings with filters, relevance %, bookmarks and application
  status tracking. The app never submits applications.
- **Resources:** searchable career guides stored as Markdown in `app/src/main/assets/articles/`.
- **Settings:** study mode, model information, "already known" threshold, participant ID, **Export data
  (CSV)**, clear roadmaps, reset onboarding.

---

## Study modes (AI vs Static)

The app was built for a study comparing a personalised roadmap with a static one (**Settings → Study
mode**). Switching rebuilds the roadmap.

| | AI mode (default) | Static mode (control) |
|---|---|---|
| Career selection | free text → top-3 predicted paths + closest skills | plain list of all 86 paths |
| Roadmap | personalised stages, "why" per skill, known skills marked done | every topic: core first, then A-Z |
| Skill detail | What it means / involves / why it matters | the dataset description |

Anonymised usage events are stored in Room under a random participant ID and can be exported as CSV.

---

## Project structure

```
techpath-android/                  ← open THIS folder in Android Studio
├── settings.gradle.kts            modules :app and :core
├── gradle/libs.versions.toml      library versions
├── app/                           Android app (Kotlin, Jetpack Compose, Material 3)
│   └── src/main/
│       ├── assets/
│       │   ├── model/             trained engine: model_meta.json, vocab.txt, idf.bin, coef.bin, skill_vectors.bin
│       │   ├── careers.json       86 career paths
│       │   ├── nodes.json         10,204 skills with descriptions and resources
│       │   ├── opportunities.json sample listings (fictional)
│       │   └── articles/*.md      career guides
│       └── java/com/techpath/app/
│           ├── TechPathApp.kt, MainActivity.kt, AppContainer.kt   start-up + manual DI
│           ├── data/              KnowledgeBase, RoadmapRepository, Settings,
│           │                      Opportunities, Articles, EventLogger, db/Database.kt
│           └── ui/                TechPathRoot, onboarding, roadmap, opportunities, hub, settings, theme
├── core/                          pure Kotlin/JVM ML engine + unit tests
│   └── src/main/kotlin/com/techpath/core/
│       ├── TextCleaner.kt         clean_text()
│       ├── Tfidf.kt               SparseVector, TfidfVectorizer, SkillVectors
│       ├── CareerClassifier.kt    Logistic Regression (softmax) + MlModel loader
│       ├── Retrieval.kt           CareerMatcher, Retriever, SkillGap, Relevance
│       ├── Roadmaps.kt            MlRoadmap, StaticRoadmap, SkillExplainer
│       └── ResourceParser.kt, Models.kt
└── pipeline/                      offline training in Python (train_model.py)
```

---

## Retraining, tests and command-line builds

**Tests** (no emulator needed):

```bash
./gradlew :core:test          # Windows: gradlew.bat :core:test
```

**Build from the command line:**

```bash
./gradlew assembleDebug       # APK: app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug        # install on a running emulator/phone
```

If Android Studio has never opened the project, first copy `local.properties.example` to
`local.properties` and set `sdk.dir`. GitHub Actions runs the core tests and builds the debug APK on every
push.

**Retraining the model** (optional, Python 3.10+):

```bash
cd pipeline
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python train_model.py         # reads ../../SemProject_MLEngine/roadmap_dataset.csv by default
```

Options: `--csv <path>`, `--grid` (re-run the grid search), `--fit-on train` (ship the 80% model). It
overwrites the files in `app/src/main/assets/` and the test fixture, then you rebuild the app.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| *"SDK location not found"* | Open the project in Android Studio once, or create `local.properties` from the example. |
| AGP 9.4 not supported | Update Android Studio (Help → Check for Updates). |
| *"Failed to find target android-37"* | SDK Manager → SDK Platforms → install **Android API 37**. |
| Gradle JDK errors | Settings → Build Tools → Gradle → **Gradle JDK** = 17 or newer. |
| Sync fails while offline | The first sync needs internet. The app itself never does. |
| Stuck on "Loading roadmaps…" | The model loads in the background; wait a few seconds. |
| Old data after updating | The database schema changed, so local data is reset. **Settings → Reset onboarding** starts over. |

---

## Data, privacy and limitations

- **Privacy:** everything stays on the device; the app has no `INTERNET` permission and app data is
  excluded from cloud backup.
- **Opportunities are fictional sample data.** They come through the `OpportunitySource` interface, so a
  real feed could replace `SampleOpportunitySource`.
- **Model limits:** it knows only the 86 roadmap.sh paths. It confuses close paths (r vs r-programming,
  backend vs API design), and short or vague interests give low probabilities.
- **Stage order is a heuristic**; the dataset has no prerequisite information.
- **967 skills have no learning links**; the app says so.
- **APK size:** about 38 MB because of the bundled model and knowledge base.

Roadmap content © roadmap.sh contributors, used for non-commercial educational research.
