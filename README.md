# Portfolio

My single-page portfolio for video editing and motion design — selected reels, client reviews, services and a contact form that emails me directly.

Live site: **https://rezwanahamed257-ctrl.github.io/portfolio/**

## What's in it

- **Hero** with a playable showreel and quick stats
- **Selected work** — a grid of projects, each opening in a video lightbox
- **Client reviews** — a testimonial slider
- **Services** and an about section
- **Contact form** — sends straight to my inbox through EmailJS, so the site needs no server
- Responsive layout, custom cursor and scroll animations, all in one file

## Stack

`HTML` `CSS` `JavaScript` `EmailJS`

The whole site is `index.html` — no build step, no framework. It deploys as-is to any static host.

## Running it locally

```bash
# just open the file
open index.html

# or serve it (some browsers need this for the YouTube embeds)
npx serve .
```

## Contact form setup

The EmailJS IDs live near the bottom of `index.html`:

```js
emailjs.init("PUBLIC_KEY");
const EMAILJS_SERVICE_ID  = "SERVICE_ID";
const EMAILJS_TEMPLATE_ID = "TEMPLATE_ID";
```

EmailJS keys are public by design, but it's still worth restricting allowed origins in the EmailJS dashboard so nobody else can send mail through the account.

## Note on `server.js`

The repo also holds an earlier Express + Nodemailer version of the contact endpoint (`server.js`, `package.json`, `__tests__/`). The live site no longer uses it — the form talks to EmailJS directly. It's kept for reference; its settings are documented in `.env.example`.
