# WE Learn courseware — selectors and JS snippets

All snippets run in the **parent** (StudyCourse) page, operating on `document.getElementById('contentFrame').contentDocument`. Both pages set `document.domain = 'sflep.com'`, so the parent reads the iframe DOM directly.

## Access the courseware

```js
const d = document.getElementById('contentFrame').contentDocument;
```

For real mouse events (some handlers need `isTrusted`), use CDP with iframe-local coords (iframe is at 0,0):

```python
cdp('Input.dispatchMouseEvent', type='mouseMoved',  x=x, y=y)
cdp('Input.dispatchMouseEvent', type='mousePressed', x=x, y=y, button='left', clickCount=1)
cdp('Input.dispatchMouseEvent', type='mouseReleased',x=x, y=y, button='left', clickCount=1)
```

## Verify the right exercise loaded

```js
d.body.innerText.slice(0, 120)   // breadcrumb shows e.g. "... / Exercise C"
```

If the breadcrumb shows a different exercise than the sco you opened, the SPA route desynced — reopen via `StartSCO` from the course card, not a URL edit.

## Multiple choice (`et-choice`)

`id` suffix `_N` is the question number (0-based); the inner `<li>`s are the options A–D. Print the mapping first (`[...d.querySelectorAll('et-choice')].map(c => c.id)`) instead of assuming the base.

```js
const picks = {0:1, 1:2, 2:3}; // question -> option index
for (const ch of d.querySelectorAll('et-choice')) {
  const q = +(ch.id.match(/_(\d+)$/)||[])[1];
  if (q in picks) ch.querySelectorAll('li')[picks[q]].click();
}
```

Selected option gets `class="chosen"`. Match by option **text** when re-answering (order can shuffle).

## True/False (`et-tof`)

```js
for (const [i, ans] of ['F','F','F','T','F'].entries()) {
  const tof = d.querySelectorAll('et-tof')[i];
  [...tof.querySelectorAll('span')].find(s => s.innerText.trim() === ans).click();
}
```

## Word-bank fill (`et-blank` + `div.optionsPicker`)

The blank is `et-blank > span.blank`. `focus()` opens the picker; `.click()` on the blank does not reliably open it.

```js
const blanks = d.querySelectorAll('et-blank span.blank');
blanks[i].scrollIntoView({block:'center'});
blanks[i].focus();                       // opens .optionsPicker
const li = [...d.querySelectorAll('.optionsPicker li')].find(x => x.innerText.trim() === word);
li.click();                              // fills the focused blank
// If the list is stale or empty, the SPA has not re-rendered — wait briefly and re-query.
```

Close the picker between blanks when needed (click its close button) so it does not cover the next target.

## Short answer (textarea)

```js
const setter = Object.getOwnPropertyDescriptor(d.defaultView.HTMLTextAreaElement.prototype, 'value').set;
const ta = blank.querySelector('textarea.blank') || blank.querySelector('textarea[ng-model]');
setter.call(ta, answer);
ta.dispatchEvent(new Event('input',  {bubbles:true}));
ta.dispatchEvent(new Event('change', {bubbles:true}));
```

## Short answer (contenteditable)

```js
const span = blank.querySelector('[contenteditable]');
span.focus();
span.textContent = answer;
span.dispatchEvent(new Event('input', {bubbles:true}));
span.dispatchEvent(new Event('blur',  {bubbles:true}));
// If ng-model still does not update, try: span.focus(); document.execCommand('insertText', false, answer); span.blur();
```

After submit the reference answer appears in `et-blank .key`; no instant 正确率 for these.

## Read the answers the courseware hides in the DOM

Every `et-blank` carries its correct answer in a `.key` span — read them before answering:

```js
[...d.querySelectorAll('et-blank')].map(b => (b.querySelector('.key')||{}).innerText || '')
```

For `et-multi-blank` (category exercises) each slot's `.key` gives the word that belongs there; fill slot-by-slot as in the word-bank recipe.

## Submit

```js
const b = [...d.querySelectorAll('span,button,a')].find(x => /^submit$/i.test(x.innerText.trim()));
b.click();
// then read: d.body.innerText.match(/正确率[：:]\s*\d+%/) || 'none'
```

Re-submitting updates the score.

## Hook the SCORM API (diagnostic only)

Proves the courseware does not report completion through SCORM:

```js
const api = window.API_1484_11;            // parent page's LMS instance
window.__log = [];
['SetValue','Commit','Terminate'].forEach(k => {
  const o = api[k].bind(api);
  api[k] = function(...a){ window.__log.push([k, ...a]); return o(...a); };
});
// methods live on LMS.prototype: Initialize, Terminate, GetValue, SetValue, Commit, GetLastError, ...
```

Reads: `api.GetValue('cmi.completion_status')`, `'cmi.progress_measure'`. After answering a quiz the log stays empty — the counter is server-side.
