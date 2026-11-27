# TechPath: solo demo script (about 4:30)

Read the plain text out loud. Lines in **[brackets]** are what you do on the phone.

**Before you start:** clear the app's storage, open the app once, leave it on "Welcome to TechPath". Autocorrect off. Study mode = AI.

---

## 1. Intro (≈30 s)

[Phone on "Welcome to TechPath"]

Good morning. This is TechPath, an Android app that gives tech students a personal career-skills roadmap.

A lot of students want a tech career but don't know which path suits them or what to learn first. roadmap.sh has expert roadmaps for this, but there are 86 career paths and over ten thousand skills, which is a lot to take in.

TechPath uses a machine-learning model we trained ourselves to turn that data into a roadmap for one student. The whole model runs on the phone, so it needs no internet and no API key.

I'll use the app as a first-year student would.

---

## 2. My input (≈20 s)

**[Type name: `Amani`] [Tap: Year 1]**

I'm a first-year student. I don't know job titles yet, so in this box I describe what I want to build, in my own words.

**[Type: `websites with HTML, CSS, JavaScript and React`] [Tap: Next]**

---

## 3. Output 1: career matches (≈35 s)

**[Point at the three cards]**

The app suggests three career paths. Frontend Developer is first with a probability of 0.45, then CSS and React.

How it works: first my sentence is cleaned, the same way as in our notebook. Then it becomes TF-IDF numbers, where rare words like "React" count more than common words. A Logistic Regression model trained on 10,204 roadmap skills gives a probability for each of the 86 paths. 0.45 is a strong result when random guessing would give about 1 percent. That's also why it shows three options and lets me choose.

**[Tap: Frontend Developer] [Tap: Confirm]**

---

## 4. Known skills (≈10 s)

Next it asks which skills I already have. I'm new, so I'll skip this for now.

**[Tap: Build my roadmap]**

---

## 5. Output 2: the roadmap (≈45 s)

**[Point: "0 of 31 skills done"]**

This is my roadmap: 31 skills in four stages.

Every skill here is a real entry from the roadmap.sh dataset. The app doesn't generate text, so it can't invent a skill.

**[Point: Stage 1 · Foundations]** Stage 1 is the path's core topics, such as JavaScript and HTML.

**[Scroll] [Point: Stage 2 · Closest to your goal]** Stage 2 is retrieval. The app compares my sentence with every Frontend skill using cosine similarity, which measures how many important words they share, and keeps the closest five.

**[Scroll] [Point: Stage 3 · Core skills]** Stages 3 and 4 rank the remaining skills by how typical the model thinks each one is of Frontend, combined with how close it is to my goal. I'm in first year, so I get more foundation topics.

---

## 6. Output 3: one skill (≈35 s)

**[Tap: React (Stage 3, 4th card)]**

I'll open React. It tells me why it's on my list: a typical Frontend skill, with a model probability of 88 percent.

**[Point: What it means / What it involves]** These sentences come straight from the dataset's own description of React, so nothing is made up.

**[Point: Why it matters]** This is the model's evidence: from React's description alone, it predicts Frontend at 88 percent. React also appears on four other roadmaps.

**[Scroll to Learning resources]** The learning links, such as react.dev, also come from the dataset, never from the model.

**[Tap: back]**

---

## 7. A second student (≈40 s)

Now I'll be a third-year student who already knows some skills.

**[Tap: ⚙] [Scroll down] [Tap: Reset onboarding] [Tap: Reset]**
**[Tap: Year 3] [Type: `server-side APIs and databases`] [Tap: Next]**

Backend Developer comes first, with 0.36.

**[Tap: Confirm]**

I already know Python and Git.

**[Type: `Python`] [Tap: Add] [Type: `Git`] [Tap: Add] [Tap: Build my roadmap]**
**[Tap: "2 skills you already know"]**

The app matched what I typed against the skill titles, so Python and Git are already marked done. Because I'm in third year, the Foundations stage is shorter and "Go further" is longer.

---

## 8. What the model adds (≈25 s)

**[Tap: ⚙] [Tap: Study mode → Static] [Tap: back]**

To show what the model adds, this is Static mode, which works without the model. It's the same Backend path, just all 154 topics from A to Z, with no order and no reasons.

**[Tap: ⚙] [Tap: AI] [Tap: back]** *(if the list doesn't change, tap Regenerate)*

With the model, I get 32 skills, in order, each with a reason.

---

## 9. Notebook and close (≈40 s)

This model comes from our notebook. We cleaned the roadmap.sh data from 10,634 rows down to 10,204 skills. We held back 20 percent for testing and tuned the model with five-fold cross-validation. On the test set it was 72.6 percent accurate, and the correct path was in its top three 88 percent of the time. Unit tests check that the app gives the same answers as the Python code.

Its limits: it matches words, not meaning, and the stage order is a rule we designed.

That's TechPath. Thank you, and I'm happy to take questions.

---

### If something goes wrong
- **Frontend isn't in the top 3:** tap "None of these? Browse all career paths", type "front" in the filter, and select it.
- **A link won't open:** don't worry about it. The links are the only part that needs internet.
- **Asked "what if the AI fails?":** there's no online AI. Everything runs on the phone.
