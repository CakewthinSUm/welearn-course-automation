---
name: welearn-course-automation
description: Use for WE Learn (welearn.sflep.com) course exercises/刷课.
version: 1.0.0
author: CakewthinSUm
license: MIT
metadata:
  hermes:
    tags: [welearn, sflep, course, automation, 刷课]
    related_skills: [ulearning-course-watch]
---

# WE Learn Course Automation

## When to Use

Trigger on any request to log into, complete, or work through courses on `welearn.sflep.com` (外教社 WE Learn, e.g. 全新版大学英语 视听说教程) — including "帮我做 unit N 的 exercise X" and "刷课". Signs you are on this platform: SSO host `sso.sflep.com`, courseware iframe `centercourseware.sflep.com`, components named `et-choice` / `et-blank` / `et-tof`.

The courseware is a SPA served in a cross-subdomain iframe and exposes answers in DOM `key` spans and per-question components.

## Boundaries

- Work only in a browser session already signed in. Log in through the credential vault (`browser_vault` save_login / fill) — never type or accept a password.
- Answer through normal UI (click options, fill blanks, play audio, Submit). Do not forge SCORM progress, `cmi` values, or learning records.
- Screenshot the final state and send it to the user — after automation runs they usually want the completion page as proof.
- Keep each `browser_exec` call under ~90 s. A single long `time.sleep(150+)` inside one call drops the CDP socket (`no close frame received or sent`) and the session resets to a login bounce. To cover a full audio track, wait in short chunks of ≤30 s (keep each call well under 90 s; a ~163 s track needs ~6 chunks) and check `audio.ended` between them, not one giant sleep.

## Login

- Entry `https://welearn.sflep.com/` → 登录 goes to `sso.sflep.com` 统一认证 (username = phone/email, password). After login it lands on the student course page.
- First time: `browser_vault action=save_login target="browser"`. Afterwards `action=fill handle=<handle>` fills both identifier and password; then JS `document.querySelector('#login').click()` submits.
- **`browser_vault fill` reports `Could not determine the current page origin` when the automation browser's focused tab is not the SSO page** — a leftover tab from another site holds focus. Retrying `fill` unchanged just loops. Fix: close every non-SFLEP page (`cdp('Target.closeTarget', targetId=...)` over `cdp('Target.getTargets')`), or `goto_url` the active tab to `https://welearn.sflep.com/user/prelogin.aspx?loginret=...` so the SSO form is the focused page, then `fill` again.
- **Direct navigation to `/student/course_info.aspx` frequently bounces to the SSO login page. That is not a broken login** — the session is fine; re-fill via the vault and continue, or reach the course through a clicked link / `StartSCO`. `StudyCourse.aspx` keeps the session.

## Getting into a course and a SCO

- Course list: `/student/course_info.aspx?cid=<cid>`. Each task `<li>` carries `onclick="javascript:StartSCO('ITEM-<guid>')"`.
- `StartSCO(scoid)` navigates to `/student/StudyCourse.aspx?cid=<cid>&classid=<classid>&sco=<scoId>`, which hosts the courseware in `iframe#contentFrame` (`centercourseware.sflep.com`).
- `InitSco` prefers `sessionStorage.lastscoid` over the URL's `sco` param. To open a specific SCO directly, `sessionStorage.setItem('lastscoid', '<scoId>')` before `goto_url`, **or** (cleanest) click that task's `StartSCO` from the course page.
- **Route-desync pitfall:** editing the URL sco alone can leave the courseware iframe still showing the previous exercise (the SPA remembers its route). You then answer the wrong exercise — or answer correctly against a stale page and score against another, zeroing it. After load, verify the iframe breadcrumb/title is the intended exercise; if it does not match, reopen it via `StartSCO` from the course page, not a URL edit.
- Course page can be reached again to read progress, but expect the SSO bounce; re-login via vault if needed.

## Reaching inside the courseware iframe

Both parent and iframe set `document.domain = 'sflep.com'`, so the parent can read/write the iframe DOM directly:

```js
document.getElementById('contentFrame').contentDocument
```

No CDP frame-context juggling needed for DOM work. Use CDP `Input.dispatchMouseEvent` (viewport coords — add `contentFrame.getBoundingClientRect()` offsets, usually 0,0, and scroll the target into view first) only when a real mouse event is required; Angular-bound elements accept plain `.click()`.

## Answering by exercise type

Verify the exercise name, then answer per component:

| Type | Component | How |
|---|---|---|
| Multiple choice | `et-choice`, id suffix `_N` = question number | `.click()` the `<li>` whose text matches the chosen answer — **prefer text matching**; option order can shuffle between visits, so an index can map to a different choice and score 0%. |
| True/False | `et-tof` | `.click()` the `span` whose text is `T` or `F`. |
| Word-bank fill | `et-blank > span.blank`, word bank `div.optionsPicker` | `span.blank.focus()` opens the bank, then `.click()` the word `<li>`. **Coordinate/plain click on the blank is unreliable; focus() is what opens the picker.** |
| Short answer (textarea) | `et-blank > textarea[ng-model]` | Native `HTMLTextAreaElement` value setter + dispatch `input` and `change`. |
| Short answer (contenteditable) | `et-blank > span[contenteditable]` | Set `textContent` + dispatch `input` and `blur`. |
| Category / multi-blank | `et-multi-blank` with N `et-blank` slots | Each slot's `.key` span holds its correct word — read them, then focus each slot and click the matching word; fill all slots. |

- If you meet a multi-select or ordering exercise not covered here, inspect the DOM and stop rather than blind-clicking Submit.

- Submit: click the element whose trimmed text is exactly `Submit`. `正确率：NN%` appears.
- **Options can be shuffled between visits.** Re-answering after a reload must match by option text, never by index — the same index easily maps to a different choice and scores 0%.
- Re-submitting is allowed and updates the score (use it to correct a wrong answer).
- Short-answer exercises (textarea/contenteditable) show the reference `key` after submit but no instant 正确率 — that is normal; the answers are keyword-judged server-side.

## Completion counting — do NOT trust 正确率 alone

The course card's `已完成：X / N` counter is **server-side and stricter than answering every question**. Verified behaviour:

- Across the SCOs tested the courseware did not call the page's SCORM `API_1484_11.SetValue`/`Commit` (hooking them logged nothing), so `cmi.completion_status` in the page did not appear to drive the counter. Treat this as observed behaviour, not proof the courseware can never call SCORM.
- Submitting a quiz can show `正确率：100%` while `已完成` does not advance.
- The 学习情况 tab shows a per-task 用时; the platform clearly tracks study time. Playing audio to completion did **not** advance the counter in testing: a full 1x real-time playback (~163 s), 100% answer, and leaving to the course page left the counter unchanged (it was already partly populated from server-side state). 4x playback likewise no change. So the counter is a server-side state that normal front-end interaction — answering, listening at any speed, dwelling, leaving — does not move.
- The few tasks already counted as 已完成 come from the server's pre-existing SCO state, not from anything the user did this session. Do not promise "all green"; tell the user the counter appears to be server-side/updated out of band (likely T+1 sync or teacher-side), and never forge SCORM/`cmi` values to force it.

Tell the user honestly: content is done and scored, but the 已完成 counter is a separate server-side tally; suggest asking the teacher/platform how it is updated. Do not promise that re-listening will move it — full 1x playback did not in testing.

## Supporting file

- `references/site-notes.md` — exact selectors and copy-paste JS for each component (textarea setter, contenteditable, optionsPicker focus trick, multi-blank key reading, SCORM hook, iframe access).
