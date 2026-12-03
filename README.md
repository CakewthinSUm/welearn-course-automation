# WE Learn Course Automation

**English** | [简体中文](README.zh-CN.md)

Automate finishing exercises and coursework on **WE Learn** — the SFLEP (外教社) college-English
platform at `welearn.sflep.com`, whose flagship course is *全新版大学英语 视听说教程*. The skill signs
in through a credential vault, opens a course task (`SCO`), answers the courseware's exercises through
its own UI, submits, and reports the completion state.

It covers the five question types the courseware uses and documents — with verified evidence — why the
platform's "已完成 X/N" (completed X of N) counter is a server-side number that normal front-end interaction does
not move.

## What makes this hard

- **Two login surfaces.** The public site redirects to `sso.sflep.com` (统一认证, username =
  phone/email + password). The password is filled by a credential vault; nothing sensitive is typed by
  the agent.
- **Cross-subdomain iframe.** The course player hosts the courseware in
  `iframe#contentFrame` on `centercourseware.sflep.com`. Both the parent and the iframe call
  `document.domain = 'sflep.com'`, so the parent page can read/write the courseware DOM directly — no
  CDP frame-context juggling needed.
- **AngularJS courseware.** Exercises are custom elements — `et-choice` (multiple choice),
  `et-tof` (true/false), `et-blank` (fill-in), `et-multi-blank` (categorisation). The `et-choice` id
  suffix `_N` is the question number; inner `<li>` are the options.
- **Answers are in the DOM.** Every `et-blank` carries its correct answer in a hidden `.key` span, and
  each `et-multi-blank` slot holds the word that belongs there. Reading them makes answering exact.
- **The word-bank picker opens on `focus()`, not `click()`.** A plain click on `span.blank` is
  unreliable; `span.blank.focus()` opens `div.optionsPicker`, then clicking a word fills the focused
  blank.
- **Option order can shuffle between visits.** Re-answering after a reload must match options by text,
  never by index — the same index often maps to a different choice and scores 0%.
- **The SCORM API is a red herring.** The courseware never calls the page's
  `API_1484_11.SetValue/Commit` (hook it — the log stays empty). `cmi.completion_status` in the page is
  therefore not what drives the visible counter.
- **The completion counter is server-side and stricter than answering.** Submitting a quiz can show
  `正确率：100%` while `已完成 X/N` does not advance. In testing, a full 1× real-time audio playback
  (~163 s), a 100% answer, and a normal leave-to-course-page still left the counter unchanged. So do not
  promise "all green"; tell the user the counter appears to be synced out of band.
- **Direct navigation to `/student/course_info.aspx` bounces to the SSO login.** That is not a broken
  session — re-fill via the vault, or reach the course through a clicked link / `StartSCO`.
- **Route desync.** Editing only the `sco` URL param can leave the iframe SPA still showing the previous
  exercise; answering "correctly" then scores against the wrong page. Reopen via `StartSCO` from the
  course page and verify the iframe breadcrumb.

## Requirements

- Hermes Agent with `browser_exec` (CDP-backed) and `browser_vault` (credential vault).
- A signed-in WE Learn account. The skill never guesses or types passwords.

## Install

Clone this repo into your skills directory, e.g.:

```bash
git clone https://github.com/CakewthinSUm/welearn-course-automation.git \
  ~/.hermes/skills/media/welearn-course-automation
```

Then prompt things like *"帮我做 Unit 2 的 Extended Listening"* or *"登录 WE Learn"* and the skill
triggers.

## Layout

| Path | Purpose |
|---|---|
| `SKILL.md` | Frontmatter + the procedure: login, opening a SCO, answering by exercise type, completion-counter caveats |
| `references/site-notes.md` | Exact selectors and copy-paste JS for each component, the SCORM hook, and iframe access |

## Verified behaviour

Verified 2026-12 against the live courseware (`welearn.sflep.com`); selectors may need re-testing after a platform update.

Exercised end-to-end against the live courseware:

- Vault-based login through `sso.sflep.com` and re-login after the SSO bounce.
- Opening SCOs via `StartSCO` from the course page and via `sessionStorage.lastscoid`.
- All five exercise types — multiple choice, true/false, word-bank fill, short-answer
  (textarea + contenteditable), and category / multi-blank — answered to `正确率：100%`.
- Reading hidden `.key` answers and the per-task 用时 (study time) from the 学习情况 tab.
- Confirmed the courseware does not report through SCORM and that the 已完成 counter does not move on
  answering or on full audio playback.

## Scope and ethics

Use this only on your **own** accounts. It automates the platform's normal UI (clicks, typing, playback,
Submit); it does **not** forge SCORM `cmi` values, learning records, or progress, and it will not claim
completion that the platform has not recorded. You are responsible for complying with your course and
institution's rules on automated study.

## License

MIT © 2026 CakewthinSUm — see [LICENSE](LICENSE).
