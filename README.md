# Open Problems

**Problemas reales. Oportunidades construibles.**

Open Problems is an open platform to discover, publish, and validate real problems that can become startups.

Born from a challenge by **The 502 Project**, the MVP connects two sources of startup-worthy opportunities:

1. **Public signals** — reports, news, market data, and sector observations.
2. **Customer problems** — entrepreneurs/operators saying: “I have this problem; if someone solves it, I could be their customer.”

## MVP

This repository contains the first static MVP:

- light product UI with blue accents;
- searchable/filterable problem feed;
- 10 initial problem cards;
- problem detail modals;
- prototype intake forms for:
  - `Tengo este problema`
  - `Estoy construyendo una solución`

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Current demo

Deployed in the InstaBloom dev environment at:

https://dev.instabloom.gt/openproblem

## Status

Prototype. Forms currently store submissions locally in the browser; next step is wiring them to Airtable, Tally, Notion, or a Cloudflare Function.
