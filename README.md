# 🏥 Doctor Simulation (ER Shift)

**Can you survive the night shift?**

ER Shift is a quick diagnosis game that runs in your browser. You're a junior doctor on a night shift at an Indian hospital. Five patients walk in, one at a time. Each one tells you a single line about what's wrong, and you have 90 seconds to work out the diagnosis. The fewer clues you need, the more points you earn.

> ⚠️ For education and fun only. Not medical advice.

---

## 🚀 Play

There's nothing to install, no account to create and no internet needed.

1. Download `index.html`
2. Double-click it to open it in any browser

It works on laptops and phones, and follows your device's light or dark mode.

---

## 🎮 How it works

1. **A patient walks in.** You see their name, age, job and mood, plus one opening line like *"Doctor, my stomach's been hurting since last night."*
2. **Investigate.** Every other detail is hidden behind a `???` button. Click a button to reveal that one clue:
   - 💬 **History questions** (4 per patient): the patient answers in their own words
   - 🌡️ **Vitals:** temperature, heart rate, BP, breathing rate and SpO2, with abnormal values flagged in red ⚠
   - 🩺 **Physical exam:** findings from examining the relevant body part
   - 🧪 **Tests** (4 per patient, in random order): some crack the case and some are red herrings
3. **Diagnose whenever you're ready,** even with zero clues. You pick from 4 believable options.
4. **Learn.** The result screen shows:
   - what gave it away
   - the smallest set of clues that would have solved it
   - your clues next to the key ones, which are starred ★ and highlighted in gold

While you play, the top bar shows your score, your streak, how many clues you've used, a live **"Points if correct now"** counter and the shift clock. As the clock runs down, the patient's mood goes from 🙂 to 😫.

---

## 🏆 Scoring

Every patient starts at **100 points**, and each clue you reveal costs points:

| Clue | Cost |
|---|---|
| 💬 History question | −5 |
| 🌡️ Check vitals | −5 |
| 🩺 Physical exam | −8 |
| 🧪 Basic test (CBC, urine routine, fasting blood sugar) | −10 |
| 🧪 Advanced test (X-ray, ultrasound, ECG, cultures, hormones…) | −15 |

If your diagnosis is right, you also get a **Sharp Eye bonus** based on how many clues you used:

| Clues used | Bonus |
|---|---|
| 0–2 | 🦅 +60 Sharp Eye! |
| 3–4 | 🧠 +30 Smart Doctor |
| 5–6 | 👍 +10 Solid Work |
| 7+ | 📋 +0 Thorough |

The other rules:

- **Time bonus:** +1 point for every 3 seconds left on the clock.
- **Minimum score:** a correct diagnosis always earns at least 10 points.
- **Wrong diagnosis:** −20 points, so guessing blind is a gamble.
- **Time's up:** the patient goes home and you score 0.
- **Streaks:** 3 correct diagnoses in a row shows 🔥 *On fire!* Every correct answer also sets off confetti 🎉.

**Ranks at the end of a shift:**

| Total score | Rank |
|---|---|
| 0–249 | 🩺 Intern |
| 250–449 | 👨‍⚕️ Resident |
| 450–649 | 🧑‍⚕️ Senior Resident |
| 650+ | 🏆 Chief of Medicine |

---

## 🦠 The cases

There are 10 real-life cases, including diseases that are common in India. Each shift draws 5 of them at random, and **Play Again** gives you a fresh set.

| # | Patient | Diagnosis |
|---|---|---|
| 1 | Arjun, 22, student | Acute appendicitis |
| 2 | Priya, 28, teacher | Dengue fever |
| 3 | Ramesh, 30, construction worker | Malaria (P. vivax) |
| 4 | Kabir, 19, hostel student | Typhoid fever |
| 5 | Mr. Sharma, 58, shopkeeper | Heart attack (STEMI) |
| 6 | Mr. Iyer, 45, bank manager | Type 2 diabetes |
| 7 | Sneha, 19, college student | Iron deficiency anaemia |
| 8 | Meena, 35, homemaker | Hypothyroidism |
| 9 | Harpal Singh, 65, retired farmer | Pneumonia |
| 10 | Ananya, 24, software engineer | Urinary tract infection |

*(Spoilers above! 🙈)*

---

## 🛠️ Tech

- One self-contained HTML file (~19 KB) with inline CSS and vanilla JavaScript
- No frameworks, no backend, no API keys, no external assets
- Light and dark themes through CSS variables
- Respects `prefers-reduced-motion`
- Accessible modal dialogs instead of `alert()` and `confirm()`

### Adding a case

Each case is written in the `CASES` array with the `C(...)` helper, plus a matching entry in the `META` array:

```js
C(11, "Name", 30, "F", "Job", "👩", "Short quote", "Chief complaint",
  [37.0, 80, "120/80", 16, 98],                 // temp, HR, BP, RR, SpO2
  [Q("Question?", "Patient's answer"), /* ×4 */],
  "Physical exam findings",
  [T("Test name", 0, "Result", true), /* ×4; true = useful */],
  ["Correct diagnosis", "Decoy 1", "Decoy 2", "Decoy 3"],  // the first option is the answer
  ["What gave it away 1", "2", "3"])
```

The `META` entry adds the opening line, the exam label, the key clue IDs (`"q0"` to `"q3"` for questions, `"v"` for vitals, `"x"` for exam, or a test name) and a one-line tip for the result screen.

Test costs are set automatically: tests named in `BASIC` cost 10 points and all other tests cost 15. To make a new test count as basic, add its name to `BASIC`.

---

## 🔮 Roadmap

- 🤖 AI patient mode: ask any question and the patient answers in character
- 🎚️ Easy and Hard difficulty levels
- 📅 A daily case with a shareable score
- 🏫 Leaderboards for medical colleges
- ➕ 20+ more cases

---

## 💡 Inspiration

ER Shift was inspired by **Medkit**, the 1st-place winner of Anthropic's *Built with Opus 4.7* competition, which simulates hospital patients for medical students. ER Shift takes that idea and makes it a fast, game-first experience that anyone can pick up and play.
