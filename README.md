# Isaiah Kim

Senior / Staff full-stack software engineer with 8 years building React, TypeScript, Node.js and Python products in fintech, government and startups. Open to senior and staff software engineering roles in full-stack, product engineering and applied AI in New York or remote.

**[LinkedIn](https://linkedin.com/in/kyisaiah47)** · **[Email](mailto:kyisaiah47@gmail.com)** · **[getopenhealth.org](https://getopenhealth.org)**

### OpenHealth · Staff Software Engineer & Founder · 2026–present

<a href="https://getopenhealth.org"><img src="./assets/openhealth/openhealth-banner.jpg" alt="OpenHealth" width="100%"></a>

I founded and built OpenHealth (getopenhealth.org) as its sole engineer. It turns CMS and state agency records into one free public page per US doctor and hospital, with procedure volume, hospital outcomes, federal exclusion checks and industry payments. It cites the source for every figure.

- The stack uses Next.js, React and TypeScript on Cloudflare Workers, with Supabase Postgres behind a read proxy. It serves 100K+ server-rendered procedure and city pages.
- A nightly Python pipeline on DuckDB and Parquet harvests federal and state public files, validates them against source contracts and publishes reviewed releases.
- The models use public records to predict hospital procedure outcomes. Later held-out periods tested the models, and a public model card documents them.
- I developed the system with parallel Claude Code and Codex agents behind tests, CI checks and fail-closed quality gates.

### Permission Slips · An agentic workflow pattern for Claude Code and Codex

<a href="https://github.com/kyisaiah47/permission-slips"><img src="./assets/permission-slips/permission-slips-banner.png" alt="Permission Slips: sudo for coding agents" width="100%"></a>

I built Permission Slips for Claude Code and Codex. A permission slip grants one risky coding-agent action, such as a deploy, a database migration or a package publish. Only a prompt I type can issue a slip. The slip ends on a condition I name. I use Permission Slips to run OpenHealth with coding agents.

- Two hooks share a ledger. The issue hook reads each prompt I submit and records any slip I typed. The check hook runs before every tool call. It denies a guarded call that holds no valid slip.
- The model never writes the ledger. An agent cannot sign its own permission slip.

**[github.com/kyisaiah47/permission-slips](https://github.com/kyisaiah47/permission-slips)**

### SS&C Technologies · Senior Software Engineer, Private Markets · 2023–2026

I was the first web engineer in the Private Markets division.

- Built an Azure DevOps platform that 30+ engineers use daily. Pipeline work per client went from about 10 minutes to 30 seconds.
- Cut reporting development from 12 months to 2–3 months with AI-assisted code generation, for a platform that serves 2,000+ clients.
- Set the division's web architecture standards with an Angular CLI scaffolder and a 36-component UI library.

### DNA.inc · Senior Web Engineer · 2026

- Owned the onboarding experience for a greenfield ads platform for a major US payments company, in React, TypeScript and a Node.js backend-for-frontend. Shipped 50+ tickets in the first three months.

### Earlier

- **Capital Technology Group** · React and Spring Boot features for uscis.gov, which serves millions of users.
- **NoNameCharli** · Led three engineers and shipped a Next.js product with a live NFT mint.
- **Visneta** · Led a year-long redesign of the company's Vue.js web app.
- **Drexel University** · B.S. Computer Science, Cum Laude.

### Open source

Two tools I built are open source: [@gent](https://github.com/the-compound-labs/atgent), a CLI that runs a coding task you email to yourself through Codex or Claude Code on your own computer (Apache-2.0), and [Aircheck](https://github.com/the-compound-labs/aircheck), a review queue for social posts that agents scheduled (AGPL-3.0).

### Awards

- 1st Place, Starknet Re{Solve} Hackathon 2025 · Bitcoin Unleashed track, Xverse Prize Pool · [BTCUSD](https://github.com/kyisaiah47/btcusd-stablecoin)
- HackFS Finalist, ETHGlobal 2022 · Split Protocol, cross-token payment splitting

### Stack

`TypeScript` · `React` · `Next.js` · `Angular` · `Vue` · `Node.js` · `Python` · `Java Spring Boot` · `Postgres` · `Supabase` · `DuckDB` · `BigQuery` · `Apache Airflow` · `dbt` · `Cloudflare Workers` · `AWS` · `Playwright` · `Claude Code` · `Codex` · `MCP`
