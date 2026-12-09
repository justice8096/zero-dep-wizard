# Zero-Dep Wizard

A Claude skill for building a multi-step form or guided assessment that runs in the browser with plain JavaScript and no framework.

It is a set of instructions for Claude. It holds no program and loads no package. Claude writes the HTML, CSS and JavaScript into your project.

## What it covers

- One state object, and one render function for each step
- A controller for Back, Next and progress
- Saving answers so they survive a page reload
- A small skeleton to start from
- Rules for safe and accessible forms: labels, keyboard use, focus, and errors in words

## How to use it

Ask Claude, for example: "build a four-step onboarding wizard with no framework".

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes code into the project you name. The wizard it writes keeps answers in the visitor's own browser, until the tab closes.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
