# Oxford Discover 6 • Units 9 & 10 Interactive Assessment

![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?style=flat-square&logo=html5&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN-10B981?style=flat-square)
![Offline Ready](https://img.shields.io/badge/Offline-100%25%20Ready-6366F1?style=flat-square)
![Questions](https://img.shields.io/badge/Questions-58%20Items-F59E0B?style=flat-square)

A standalone, **100% offline-proof** HTML5 web application for **Oxford Discover 6 (Units 9 & 10)** designed for classroom assessment, homework review, and self-paced exam practice. Built with pure Vanilla HTML, CSS, and JavaScript—requiring no external CDNs, frameworks, or internet connection—it runs reliably whether hosted on GitHub Pages or shared directly as an `.html` file via Telegram or WhatsApp.

🔗 **Live Demo:** `https://mohammadjavadhn.github.io/oxford-discover-6-units-9-10/` *(update slug to match your repository name)*

---

## Key Features

* **100% Zero-CDN & Offline-Proof Architecture:** All CSS, JavaScript, icons (inline SVGs), custom storm-scene illustrations, and certificate rendering live inside a single HTML file.
* **In-App Browser Detector:** Automatically alerts students opening the file inside restricted Telegram/WhatsApp viewers to switch to Chrome or Safari for full audio and direct file downloads.
* **Flexible Test Scopes & Modes:**
  * **Scope Selection:** All Units (`58 Qs`), Unit 9 Only (`28 Qs`), or Unit 10 Only (`30 Qs`).
  * **Practice Mode:** Instant pedagogical explanations, live answer streak counter, and grammar highlight callouts (*Comma Boundaries* & *"That" Trap* notes).
  * **Exam Mode:** Locks answers and explanations until final submission for formal testing.
* **UK / US Audio Playback:** Built-in `window.speechSynthesis` pronunciation toggle (`🇬🇧 UK` / `🇺🇸 US`) with animated sound bars and a Web Audio API chime fallback for sandboxed environments.
* **Academic Integrity & Verification:**
  * **Focus Shield:** Blurs the test and logs alerts if a student switches tabs, copies text, or triggers screen capture shortcuts.
  * **Tamper-Evident Receipt:** Generates a deterministic verification code (`OD6-910-XXXX-XXXX`) tied to the student's name, score, mode, and focus log.
* **Native HTML5 `<canvas>` Scorecard Export:** Renders a downloadable PNG certificate locally (with a press-and-hold preview modal fallback), plus one-tap **Share on Telegram** and **Copy Text Receipt** actions.
* **Adaptive Visual Design:** 6 rotating slide color themes, Light/Dark mode toggle, filterable Answer Review drawer (`All` / `Missed Only`), and full mobile responsiveness.

---

## Curriculum Blueprint

| Unit | Question Count | Sections & Skills Covered |
| :--- | :---: | :--- |
| **Unit 9** | **28** | **Part A:** Confusable Vocabulary Pairs • **Part B:** Word Clues • **Part C:** Context Vocabulary • **Parts D–F:** Nondefining Relative Clauses (`who`, `which`, `whose`, comma rules, sentence combining) |
| **Unit 10** | **30** | **Part A:** Academic Vocabulary • **Part B:** Present Perfect Passive Word Order • **Part C:** Letter-Tile Anagram & Definition Match • **Part D:** Audio-First Vocabulary Round • **Part E:** Passive Verb Completion • **Part F:** Illustrated Storm-Repair Scene (Custom Inline SVG) |
| **Total** | **58** | Full coverage of non-dictation and adapted audio/visual test items across both units |

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1` – `4` | Select option A, B, C, or D |
| `R` | Read current question aloud |
| `Enter` | Proceed to the next slide |

---

## Usage & Deployment

### Option 1: Direct Offline Sharing (Telegram / WhatsApp / USB)
1. Download `oxford_discover_units9_10_quiz.html` (or `index.html`).
2. Send the file directly to students.
3. Students tap the file and choose **Open in Chrome / Safari** for full voice synthesis and PNG certificate downloads.

### Option 2: Host on GitHub Pages
1. Rename `oxford_discover_units9_10_quiz.html` to `index.html` in the repository root.
2. Navigate to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

---

## Author & Attribution

* **Created by:** Mohammad Javad Hassani Nejad (**Teacher Hassani-Nejad**)
* **Institution:** Diploma Language Center
* **GitHub:** [@mohammadjavadhn](https://github.com/mohammadjavadhn)

> **Instructional Use Notice:** Assessment items are adapted for non-commercial classroom instruction from *Oxford Discover 6* (Oxford University Press).
