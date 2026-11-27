# TechPath: mobile app class script (about 2:30)

Read the plain text out loud. Lines in **[brackets]** are what you do, not what you say.

**Before you start:** emulator running, app storage cleared, app open on the welcome screen. Android
Studio open with the README's "Kotlin code tour" box visible. Study mode = AI.

---

## Part 1: The Kotlin code (about 1:00)

**[Show the "Kotlin code tour" box in the README]**

TechPath is written in Kotlin with two modules: app, the Android part, and core, our machine-learning
engine in plain Kotlin.

**[Point at 1 and 2: TechPathApp, AppContainer]**

When the app starts, AppContainer creates every service once and loads the model in the background.

**[Point at 3 to 5: TechPathRoot, Settings, Database]**

TechPathRoot handles navigation. The profile is saved with DataStore and progress in Room, and both
return Flows, so the screen updates by itself when data changes.

**[Point at 7 and 8: TextCleaner, Tfidf, CareerClassifier]**

This is the AI. TextCleaner cleans what the student types, Tfidf turns it into numbers, and
CareerClassifier, a Logistic Regression model, gives a probability for each of 86 career paths. It all
runs on the phone, with no internet.

**[Point at 10 and 11: RoadmapRepository, RoadmapScreen]**

RoadmapRepository builds and saves the roadmap. The ViewModel keeps the screen's state in a StateFlow,
and Compose redraws when it changes.

**[Point at 12: ModelParityTest]**

And our unit tests check that Kotlin gives the same answers as our Python model.

Now let me show it running.

---

## Part 2: Demo (about 1:30, including tapping and typing)

**[Switch to the emulator, on the welcome screen]**

**[Type name: `Amani`] [Tap: Year 1]**
**[Type interest: `websites with HTML, CSS, JavaScript and React`] [Tap: Next]**

I'm a first-year student, and I just describe what I want to build in my own words.

**[Point at the three career cards]**

The model suggests three career paths. Frontend Developer comes first, with its probability, and under
each one are the closest matching skills.

**[Tap: Frontend Developer] [Tap: Confirm] [Tap: Build my roadmap]**

This is my personal roadmap, in four stages: Foundations, then the skills closest to my goal, then core
skills, then skills to go further. Each skill has a short reason why it's there.

**[Tap the circle next to the first skill, twice]**

I can track my progress. Tap once for Learning, again for Done, and the progress bar updates straight
away. That's the Room Flow and StateFlow I just showed you.

**[Tap a skill name, for example React]**

Opening a skill explains what it is and why it matters for my career, with learning links.

**[Tap: back] [Tap: Opportunities tab]**

The Opportunities tab lists internships and jobs, ranked by how relevant they are to my path.

**[Tap: Resources tab]**

And Resources has guides on CVs, interviews and LinkedIn.

That's TechPath. Thank you.

---

### If something goes wrong

- **Frontend isn't in the top 3:** tap "None of these? Browse all career paths", type "front" in the
  filter and select it.
- **The roadmap is still loading:** say "the model is ranking the skills on the phone" and wait a second.
- **Running long:** skip the Resources tab.
