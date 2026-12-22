# Blue Sea Contact Form

A contact form with a deep-sea look, built as a single HTML file. It speaks English and Arabic, flips the entire layout to RTL, validates input as you type, and keeps a local draft so a refresh doesn't wipe your work.

HTML · CSS · vanilla JavaScript · one file · no dependencies · no build step

Open `index.html` in a browser and it runs. That's the whole setup.
<img width="1366" height="1282" alt="view" src="https://github.com/user-attachments/assets/d57392a2-da1b-4d6f-93dd-844991bc23c6" />

---

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Run it locally](#run-it-locally)
- [Deploy to GitHub Pages](#deploy-to-github-pages)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Hook up a real backend](#hook-up-a-real-backend)
- [Customizing](#customizing)
- [Accessibility](#accessibility)
- [Browser support](#browser-support)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### Language and direction
- One button switches between English and Arabic. Every visible string is translated: labels, placeholders, select options, error messages, buttons, toasts, the success screen, even the page title.
- Arabic mode sets `dir="rtl"` on the document, so the whole layout mirrors — including the info panel, select arrows, and button order.
- The font swaps to IBM Plex Sans Arabic, and letter-spacing is reset (Arabic script should never be letter-spaced).
- The choice is saved in `localStorage` and restored on the next visit.
- The switch is a 150 ms fade, not a hard jump. Errors, toasts, and the success screen that are already on screen get re-translated in place.

### Form behavior
- 15 fields and controls across three sections: your details, request details, and the message itself.
- Live validation with inline errors, an error summary at the top, and focus moved to the first invalid field on submit.
- Phone becomes required automatically when the preferred reply channel is Phone or WhatsApp — the "(optional)" tag flips to a `*` and a hint appears.
- Message counter (`n / 1000`) that turns amber near the limit and red at it. Minimum 20 characters.
- Selects show their placeholder in a muted color until a real option is picked.

### Drafts and recovery
- The form autosaves to `localStorage` while you type (600 ms debounce). A small "Draft saved" note confirms it.
- Coming back to the page restores the draft and says so with a toast.
- "Clear form" wipes everything, but a toast offers **Undo** for 6 seconds. Undo brings every field back, including the consent checkbox.

### Attachment
- Optional file upload: click to browse or drag and drop.
- Accepts PDF, PNG, JPG up to 5 MB, with translated error messages for wrong type or size.
- The picked file shows as a chip with name, size, and a remove button.

### Feedback and states
- Submit shows a spinner and "Sending…", then a success screen with a reference number (`BS-2026-XXXX`) and a "Send another message" button.
- Toasts for draft restored and form cleared.
- A native `<dialog>` for the privacy policy — real text, closes with Esc, the button, or a backdrop click.
- A hidden honeypot field quietly drops bot submissions.

### Design
- Deep-sea palette: navy panel, foam background, aqua accents, faint nautical-chart contour lines behind the page.
- Two slow SVG wave layers at the bottom of the info panel (18 s and 30 s loops).
- The info panel is sticky on desktop, so contact details stay visible while you scroll the form.
- Fully responsive: two columns above 960 px, stacked below, single-column fields on phones. Inputs bump to 16 px on small screens so iOS doesn't zoom on focus.
- Custom scrollbar, visible focus rings, and everything animated is disabled under `prefers-reduced-motion`.

---

## Screenshots

<!-- Add screenshots and uncomment:

| English | Arabic (RTL) |
| ------- | ------------ |
| ![English form](screenshots/en.png) | ![Arabic form](screenshots/ar.png) |

-->

---

## Run it locally

No tooling needed:

```bash
git clone https://github.com/khdxsohee/Blue-Sea-contact-form.git
cd Blue-Sea-contact-form
```

Then open `index.html` in any modern browser. Double-clicking the file works too.

If you prefer serving it (closer to production, and required by some browser features):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

The only network request is Google Fonts (Manrope + IBM Plex Sans Arabic). Offline, the form still works with system fonts.

## Deploy to GitHub Pages

1. Push `index.html` to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`.
4. After a minute the form is live at:

```
https://khdxsohee.github.io/Blue-Sea-contact-form/
```

No workflow file or build action is needed — it's a static file.

---

## Project structure

```
Blue-Sea-contact-form/
├── index.html    # the entire app: styles, markup, and logic
├── README.md
└── LICENSE       # MIT
```

Inside `index.html`, top to bottom:

| Part | What's there |
| ---- | ------------ |
| `<style>` | Design tokens in `:root`, layout, components, RTL rules, responsive breakpoints, reduced-motion overrides |
| SVG `<defs>` | All icons as `<symbol>`s, referenced with `<use>` — no icon library |
| Markup | Header + language toggle, info panel, the form, success screen, toast region, privacy dialog |
| `<script>` | One IIFE: translation dictionaries, validation, draft persistence, file handling, toasts, language switching, submit flow |

---

## How it works

### The translation system

There is no i18n library. A single `I18N` object holds an `en` and an `ar` dictionary, and markup points at keys with data attributes:

| Attribute | What it sets |
| --------- | ------------ |
| `data-i18n` | `textContent` (labels, buttons, options, headings) |
| `data-i18n-html` | `innerHTML` — only used for strings containing a link, like the consent line |
| `data-i18n-ph` | `placeholder` |
| `data-i18n-aria` | `aria-label` |

`setLang()` walks these attributes, then re-renders anything dynamic: visible field errors, the file error, the "Sending…" button state, the success message, and any active toast. Strings with variables use `{name}`-style placeholders filled by `t(key, vars)`.

### RTL

The layout uses CSS logical properties (`margin-inline`, `padding-inline`, `inset-inline`, `text-align: start`), so mirroring is mostly free once `dir` flips. Two things need explicit rules:

- the select chevron moves to the left edge under `[dir="rtl"]`,
- `html[lang="ar"]` resets letter-spacing everywhere, since the English section headings are letter-spaced.

### Validation

| Field | Required | Rule |
| ----- | -------- | ---- |
| Full name | yes | at least 2 characters |
| Email | yes | basic `user@host.tld` format |
| Phone | only if reply channel is Phone/WhatsApp | 7–15 digits; `+`, spaces, `( ) . -` allowed |
| Company | no | — |
| Country | yes | an option must be picked |
| City | no | — |
| Topic | yes | an option must be picked |
| Budget / Timeline / Heard via | no | — |
| Message | yes | 20–1000 characters (minimum checked on trimmed text) |
| Attachment | no | `.pdf .png .jpg .jpeg`, max 5 MB |
| Privacy consent | yes | must be checked |

When it runs:

- **On blur** — only if the field has a value or already has an error. Tabbing through empty fields doesn't scream at you.
- **While typing** — only fields that already show an error, so the error clears the moment it's fixed.
- **On submit** — everything. The first invalid field gets focus and is scrolled into view, and a summary alert appears above the form.

Every input is wired to its error with `aria-describedby` and gets `aria-invalid` while invalid.

### Draft autosave

| Key | Contents |
| --- | -------- |
| `bluesea.draft.v1` | the 11 text/select fields, reply channel, newsletter checkbox |
| `bluesea.lang` | `"en"` or `"ar"` |

Deliberately **not** saved: the consent checkbox (consent should be given fresh), the file (browsers can't persist file inputs), and the honeypot. Saves are debounced 600 ms; the "Draft saved" note fades out after ~2 s. A draft is only restored if name, email, or message has content. All storage access is wrapped in try/catch, so private-browsing modes don't break the form.

"Clear form" takes a full snapshot first (including consent), resets the UI, deletes the stored draft, and offers Undo. One honest caveat: Undo restores fields, not the attached file — browsers don't allow re-filling a file input.

### Submit flow

1. Honeypot check — if the hidden `website` field is filled, the submit is silently ignored.
2. Full validation pass.
3. Button enters the loading state; Clear is disabled too.
4. After ~1.1 s the success screen replaces the form, showing a reference number and which channel you'll be answered on.
5. The draft is deleted and the form is reset behind the scenes, so "Send another message" starts clean.

**The send itself is simulated.** There is no backend in this repo — step 4 is a `setTimeout`. See below for wiring a real one.

### Honeypot

A visually hidden input named `website` sits in the form. Humans never see or fill it; most spam bots do. It's excluded from drafts and never focused (`tabindex="-1"`, `aria-hidden`). It's a cheap first filter, not a replacement for server-side checks.

---

## Hook up a real backend

The whole integration point is the `setTimeout` inside the submit handler. Replace it with a request. Example using [Formspree](https://formspree.io):

```js
$("#form-alert").hidden = true;
setBusy(true);

const payload = new FormData(form);
payload.delete("website"); // honeypot — no need to send it

fetch("https://formspree.io/f/YOUR_FORM_ID", {
  method: "POST",
  body: payload,
  headers: { Accept: "application/json" }
})
  .then((res) => {
    if (!res.ok) throw new Error("Request failed");
    lastSubmit = { name: els.name.value.trim(), channel: getChannel() };
    refCode = "BS-" + new Date().getFullYear() + "-" +
              Math.random().toString(36).slice(2, 6).toUpperCase();
    dropDraft();
    renderSuccess();
    form.hidden = true;
    $("#success").hidden = false;
    resetFormUI();
  })
  .catch(() => {
    toast("t_send_failed"); // add this key to both dictionaries
  })
  .finally(() => setBusy(false));
```

Notes:

- `FormData` includes the attached file. Check whether your provider supports file uploads on your plan.
- Add a `t_send_failed` key to both `en` and `ar` (e.g. "Couldn't send. Please try again." / "تعذّر الإرسال. حاول مرة أخرى.") so failures are translated too.
- Prefer your own API? Send `JSON.stringify(collect())` instead, and handle the file as a separate upload.
- Whatever you use: re-validate on the server. Client-side validation is for the user, not for you.

EmailJS, Getform, or a small Go/Node endpoint all work the same way — one `fetch` in that one spot.

---

## Customizing

### Colors

Everything runs through tokens in `:root`:

| Token | Default | Used for |
| ----- | ------- | -------- |
| `--abyss` | `#06283F` | toast background |
| `--deep` | `#0A3A5C` | panel gradient, headings |
| `--sea` | `#0E5E8C` | primary button, checked controls |
| `--sea-strong` | `#0B4F79` | button hover |
| `--wave` | `#1287C4` | focus borders |
| `--aqua` | `#2DD4BF` | waves, toast action |
| `--aqua-ink` | `#0F766E` | section numbers, hints |
| `--foam` | `#F2F9FA` | page background |
| `--field` | `#FAFDFE` | input background |
| `--ink` | `#122F44` | body text |
| `--muted` | `#4A6B80` | secondary text |
| `--danger` | `#BE3B2F` | errors, required marks |
| `--warn` | `#B97D10` | counter near limit |
| `--ok` | `#177A53` | success, draft-saved check |

Change these and the whole form follows — including the scrollbar and focus rings.

### Contact details

- Email and phone: the `mailto:` / `tel:` links in the info panel markup.
- Office address and hours: the `office_value` and `hours_value` keys in **both** dictionaries.
- The coordinates line under the panel is plain text in the markup.

### Limits

| Limit | Where |
| ----- | ----- |
| Message max (1000) | `maxlength` on the textarea + the divisor in `updateCounter()` |
| Message min (20) | the `message` case in `validate()` |
| File size (5 MB) | the size check in `handleFile()` |
| File types | the `accept` attribute + the regex in `handleFile()` |
| Draft debounce (600 ms) | `queueDraft()` |
| Simulated send delay (1.1 s) | the `setTimeout` in the submit handler |

### Adding a field

1. Copy an existing `.field` block into the right section. Give the input `id="f-yourfield"` and `name="yourfield"`, add an `err-yourfield` paragraph, and link it with `aria-describedby`.
2. Add its label/placeholder keys to both the `en` and `ar` dictionaries and tag the markup with `data-i18n` / `data-i18n-ph`. Select options get `data-i18n` too.
3. Add `"yourfield"` to the `TEXT_IDS` array — that wires up the element lookup and draft saving automatically.
4. If it's required: add a case in `validate()`, add the name to `REQ_IDS`, and to the `ids` list in the submit handler.

### Adding a third language

The toggle currently flips between two languages. To add more:

1. Copy the `en` dictionary and translate it.
2. Extend `setLang()` for the new language's `dir` and any font rules.
3. Change the toggle from a flip to a cycle (or a small menu).
4. Load the language's font and extend the `html[lang="ar"]` letter-spacing reset to cover it if the script needs it.

### Fonts

Both fonts come from one Google Fonts link in `<head>`. Swap the families there and in the two `font-family` rules (body, and the `html[lang="ar"]` override).

---

## Accessibility

- Every control has a real `<label>`; the radio group uses `<fieldset>`/`<legend>`.
- Errors are linked with `aria-describedby`, flagged with `aria-invalid`, and the summary uses `role="alert"`.
- Toasts and the draft note live in `aria-live="polite"` regions.
- Focus goes to the first invalid field on a failed submit, and to the success heading after sending.
- Keyboard works everywhere: the file dropzone is a focusable native input, pills and checkboxes are native controls, the dialog traps focus and closes with Esc.
- Visible `:focus-visible` rings on all interactive elements.
- `prefers-reduced-motion` disables the waves, pulses, and transitions.
- Placeholder and muted text colors were picked to keep readable contrast on the light background.

## Browser support

Current Chrome, Edge, Firefox, and Safari. The form uses native `<dialog>` (Safari 15.4+), CSS logical properties, and `:focus-visible` — all fine in evergreen browsers. No Internet Explorer, no polyfills.

## Limitations

- Sending is simulated; there's no backend until you add one (see above).
- The attachment never leaves the browser in the current version.
- Drafts are per browser and per device — nothing syncs.
- Undo restores fields but not the attached file (a browser restriction, not a bug).
- Validation is client-side only.
- The two fonts need a network connection on first load; offline the form falls back to system fonts.

## Roadmap

- [ ] Real submit endpoint with a translated failure state
- [ ] Move dictionaries into separate JSON files
- [ ] A third language
- [ ] Example server (validation + rate limiting) in a `/server` folder
- [ ] A small Playwright smoke test for EN/AR and the submit flow

## Contributing

Issues and PRs are welcome. Two house rules:

1. Keep it dependency-free and single-file. That's the point of the project.
2. Any new user-facing string goes into **both** dictionaries. Check the form in Arabic (RTL) and on a narrow screen before opening a PR.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Khalid | Halcyonx.

---

Built by [@khdxsohee](https://github.com/khdxsohee).
