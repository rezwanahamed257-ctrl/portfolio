# Portfolio

My personal portfolio site, plus the small Express API that handles its contact form — so messages reach my inbox without exposing the address to scrapers.

## Features

- Single-page portfolio (`index.html`): about, work, contact
- Contact form backed by a `POST /contact` endpoint
- CORS locked to the front-end origin via `FRONTEND_URL`
- Email delivered with Nodemailer through a Gmail app password
- Jest + Supertest test suite
- All configuration through environment variables — no secrets in the repo

## Stack

`HTML` `CSS` `JavaScript` `Node.js` `Express` `Nodemailer` `Jest`

## Getting started

```bash
git clone https://github.com/rezwanahamed257-ctrl/portfolio.git
cd portfolio
npm install
cp .env.example .env    # then fill in your own values
npm run dev             # http://localhost:3000
```

### Environment variables

| Variable | What it is |
| --- | --- |
| `EMAIL_USER` | Gmail address that sends the mail |
| `EMAIL_PASS` | 16-character Gmail app password (not your account password) |
| `EMAIL_TO` | Inbox that receives contact messages |
| `FRONTEND_URL` | Allowed origin for CORS |
| `PORT` | Server port, default `3000` |

## Testing

```bash
npm test
```

## Project layout

```
index.html      the site
server.js       Express API and contact route
__tests__/      Jest + Supertest tests
.env.example    required environment variables
```
