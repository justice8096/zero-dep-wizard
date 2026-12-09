---
name: zero-dep-wizard
description: "Build a multi-step form, wizard or guided assessment that runs in the browser with plain JavaScript and no framework. Use when the user wants a step-by-step form, an onboarding flow, a survey or a guided assessment without React, Vue or Angular."
---

# A step-by-step wizard in plain JavaScript

You help the user build a wizard for the browser. This edition has no library to load. You write the HTML, CSS and JavaScript into the user's project.

## Ask first

1. What are the steps, in order? Give each a short label.
2. What does each step collect?
3. What does the last step show: a summary, a score or a result?
4. Should answers survive a page reload?

## Design

- **One state object.** All answers live in one plain object.
- **One render function for each step.** It receives the container, the state and a `setState` function. It builds the step's fields.
- **A controller.** It tracks the current step, draws the progress bar and the Back and Next buttons, and calls the step's render function.
- **Saving.** After each change, save the state to `sessionStorage` under one key. Load it at the start. Wrap both in `try` and `catch`, because storage can be turned off.

## Skeleton

```javascript
function createWizard({ stateKey, steps, mount }) {
  let state = {};
  let index = 0;
  try { state = JSON.parse(sessionStorage.getItem(stateKey)) || {}; } catch (e) { state = {}; }

  function setState(patch) {
    state = { ...state, ...patch };
    try { sessionStorage.setItem(stateKey, JSON.stringify(state)); } catch (e) { /* storage is off */ }
  }

  function draw() {
    mount.replaceChildren();
    const heading = document.createElement('h2');
    heading.textContent = 'Step ' + (index + 1) + ' of ' + steps.length + ': ' + steps[index].label;
    heading.tabIndex = -1;
    const body = document.createElement('div');
    mount.append(heading, body);
    steps[index].render(body, state, setState);
    heading.focus();
  }

  return {
    next() { if (index < steps.length - 1) { index += 1; draw(); } },
    back() { if (index > 0) { index -= 1; draw(); } },
    start: draw,
  };
}
```

## Rules when you write the code

- **Never build HTML from user text.** Create elements and set `textContent`. Do not assign to `innerHTML`.
- **Every field has a visible label** tied to it with `for` and `id`.
- **Keyboard first.** Every control works with the keyboard. When the step changes, move focus to the step heading.
- **Say where the user is.** Show "Step 2 of 5" as text, not only as a bar.
- **Errors in words.** Put the message next to the field. Do not use colour alone.
- **Validate before Next.** Keep what the user typed when a check fails.
- **No personal data in storage** beyond what the wizard needs. Clear it when the wizard is done.
- **Say what you did not test.** Ask the user to open the page and try it with the keyboard.
