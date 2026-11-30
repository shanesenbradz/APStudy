# A+ Study Lab

A free study app for the CompTIA A+ Core 1 (220-1201) and Core 2 (220-1202) exams, with Network+ (N10-009), Security+ (SY0-701), Linux+ (XK0-006) and Project+ (PK0-005) built in as extra courses.

## Download

| | |
|---|---|
| **Android app** | [![Download the Android app](https://img.shields.io/github/v/release/shanesenbradz/APStudy?label=Download%20APK&logo=android&style=for-the-badge&color=3DDC84)](https://github.com/shanesenbradz/APStudy/releases/latest/download/APStudy.apk) |
| **Use it in your browser** | [![Open the web app](https://img.shields.io/badge/Open-web%20app-0A62CC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://shanesenbradz.github.io/APStudy/) |

The **Download APK** button always gets the newest Android version. Open it on your phone, tap the file when it finishes, then tap **Install**. The first time, Android asks you to allow installs from your browser or file manager. Needs Android 7.0 or newer.

Older versions and release notes: [all releases](https://github.com/shanesenbradz/APStudy/releases).

## What's inside

- A+: 9 modules, 46 concepts, 422 practice questions, 215 flashcards
- Linux+: 5 modules, 26 concepts, 422 practice questions, 208 flashcards
- Project+: 5 modules, 29 concepts, 520 practice questions, 185 flashcards, including an ITT411 Major Project PBA prep module
- Network+: 5 modules, 23 concepts, 422 practice questions, 138 flashcards, 6 terminal labs
- Security+: 5 modules, 27 concepts, 422 practice questions, 162 flashcards, 5 terminal labs
- Switch courses in Settings, Course Library. Each course keeps its own progress
- Learn, Flashcards and Quiz modes for every concept
- 100 exam-style scenario questions per course, spread across the domains by exam weight
- Multiple choice, true/false, matching, ordering, calculation and terminal lab questions
- Put in order questions work by dragging or tapping
- Checks GitHub about once a week for new and fixed questions (can be turned off)
- Wrong answers come back once in the same round
- Weak spots quiz and progress per concept, module and overall
- Make your own courses from any PDF with an AI chat, and switch between them in a course library
- Background photo (JPG, PNG, HEIC, WebP and more) and colour themes
- Light and dark mode, glass or classic style
- Works offline once opened
- Android app (APK) included

## Use it

**Online:** open [shanesenbradz.github.io/APStudy](https://shanesenbradz.github.io/APStudy/) and start studying.

**Install it as an app:**
- Android (Chrome): open the link, tap the menu, then **Install app** (or **Add to Home screen**).
- iPhone or iPad (Safari): tap **Share**, then **Add to Home Screen**.
- Windows or Mac (Chrome or Edge): click the install icon in the address bar, or go to Settings in the app and choose **Install as an app**.

**Android app:** use the **Download APK** button at the top of this page, or open the [latest release](https://github.com/shanesenbradz/APStudy/releases/latest) and tap **APStudy.apk** under Assets. Installing a new version over the old one keeps your progress.

**Download a single file:** save `index.html` and open it in any browser. It works with no internet.

## Your progress

Progress is saved in your browser on your device. Nothing about you is sent anywhere. The only network request the app makes on its own is the weekly content check, which downloads files from this repo. Clearing your browser data clears your progress.

## Change the content

The A+ content sits in one block in `index.html`, between `COURSE DATA` and `END OF COURSE DATA`. Linux+, Project+, Network+ and Security+ follow it in `window.BUILTIN_COURSES`, each as `{ id, color, data }` in the same course format. A copy of each of those courses also lives in `content/`.

### Ship new questions without a new APK

The app reads `content/manifest.json` from this repo about once a week. When a course there has a higher `version` than the one in the app, it downloads that course file, checks it, and uses it from then on.

1. Edit the course file in `content/` and raise its `"version"` by 1.
2. Run `python3 tools/content.py export --keep` to rebuild the manifest.
3. Commit and push to `main`.

Before the next APK build, run `python3 tools/content.py bake` so the new questions are inside the app too. A new course added to `content/` and the manifest also shows up in the apps as a built-in course.

### Lab questions

A `lab` question shows a simulated terminal. `commands` lists what the learner can type and what it prints. `when`, `unless` and `set` let output change after an earlier command, for example `arp -a` shows the printer only after `ping`. `tasks` are the questions underneath, with `kind` set to `mac`, `ip`, `number` or `text`, and optional `options` for a drop-down.

### Add your own course in the app

1. Go to **Settings**, then **Add your own course**, and tap **Copy AI prompt**.
2. Paste the prompt into any AI chat and attach your PDF or notes.
3. Paste the JSON it gives back into the box (or open it as a `.json` file) and tap **Load course**.

Every course you load goes into the **Course library** in Settings. Tap one to switch to it. Each course keeps its own progress, and the built-in courses are always there.

## Privacy

No accounts, ads or tracking. Read the [privacy policy](https://shanesenbradz.github.io/APStudy/privacy.html).

## Disclaimer

This is original practice content written for beginners. It is not affiliated with or endorsed by CompTIA. CompTIA, A+, Network+, Security+, Linux+ and Project+ are trademarks of CompTIA, Inc. Check the official exam objectives before you book your exam.
