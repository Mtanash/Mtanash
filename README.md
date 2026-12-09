<div align="center">

# Hi, I'm Mohamed Tanash 👋

**Senior Full Stack Developer · 4+ years · Cairo, Egypt 🇪🇬 · Open to full-time, part-time & freelance work · remote or relocation**

I build production web and mobile apps end to end with TypeScript, Node.js, NestJS, React and React Native:
from backend architecture and databases to the UI, the infrastructure and the deploy.

[![Email](https://img.shields.io/badge/Email-mohamedtanash104%40gmail.com-05122A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamedtanash104@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-mohamed--tanash.vercel.app-05122A?style=for-the-badge&logo=vercel&logoColor=white)](https://mohamed-tanash.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohamed--tanash-05122A?style=for-the-badge)](https://www.linkedin.com/in/mohamed-tanash)

</div>

## About me

- Full Stack Developer at **Fitlog**, a coaching platform for trainers and their clients, where I work across **18 NestJS services**, the React web app and the React Native app
- I ship my own products too: a **POS & van-sales suite**, a **workshop management system** and **an Android game with ~1,600 daily players**
- I like the hard parts: slow queries, legacy migrations, event-driven systems and infrastructure cost
- Production **AI / LLM work**: MCP servers, tool calling, streaming and validated structured output
- I build **2D games with Godot**, from gameplay to the backend, live updates and crash tracking
- Arabic (native) · English (fluent)

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,react,nextjs,postgres,mysql,redis,rabbitmq,aws,docker,githubactions&perline=12" alt="Main tech stack" />

</div>

| Area | Tools |
| :-- | :-- |
| **Backend** | Node.js, NestJS, Express, Fastify, Hono, tRPC, GraphQL, gRPC, WebSockets |
| **Frontend & Mobile** | React, Next.js, React Native, Redux, React Query, Tailwind CSS, Vite |
| **Data** | PostgreSQL, MySQL, MongoDB, Redis, Prisma, Drizzle, Sequelize |
| **Messaging** | RabbitMQ, Amazon SQS, event-driven architecture |
| **Cloud & DevOps** | AWS (ECS, RDS, S3), DigitalOcean, Docker, Caddy, GitHub Actions, OpenTelemetry |
| **AI** | MCP servers, LLM APIs, tool calling, structured output |

## Experience

**Full Stack Developer · Fitlog** · Nov 2024 – present · remote

- **Legacy to microservices:** moved features off a LoopBack 3 monolith onto NestJS services behind a BFF, over gRPC, TCP and RabbitMQ
- **Chat rebuild:** moved chat out of the monolith into its own service. The old "last messages" query took **3–10 s**, discussion access had no authorization, and the client opened one socket per group
- **Performance:** traced a check-in screen that took up to ~10 s to a query scanning **176,648 rows where it should read one**. Fixed the queries, cached token checks in the BFF, closed leaking sockets and set the same timeouts in all 11 services
- **Infrastructure:** costed a move from AWS (**~$3,000/month**) to DigitalOcean with a projected saving of **~$1,600–1,900/month**, and built the Docker Compose + Caddy stack that runs dev and preprod with nightly backups to S3
- **AI:** built MCP servers so AI agents can manage translations and the food system, and an AI worker that imports forms
- **Product, web and mobile:** wearables sync (Health Connect + Apple Health), Stripe finance screens, before/after transformation exports with custom branding, an offline write queue, and the React 16 → 18 upgrade
- About **4,500 commits across 24 repositories**

**Full Stack Developer · Appgain.io** · Aug 2022 – Nov 2024

- Designed the **microservices architecture** of the Retail Gain invoice platform (Node.js + Python)
- Built loyalty and engagement APIs, client SDKs and the backend of a P2P video platform
- **Top Performer award, twice**

## Products I built

### 🎮 [Nile's End (آخر النيل)](https://nilesend.com)

<a href="https://play.google.com/store/apps/details?id=com.nilesend.app"><img src="assets/niles-end/how-long-can-you-last.jpg" alt="Nile's End: Egypt, 1985, three weeks after the bomb" width="100%" /></a>

An Egyptian offline survival game for Android, set in Egypt in 1985, three weeks after a nuclear war.
Scavenge, craft and travel a real map of Egypt to find your family. **~1,600 daily players** on Google Play.

- Built with **Godot**, in 5 languages (Arabic, Egyptian Arabic, Spanish, Portuguese, Turkish), with **1,600+ automated tests**
- **Fastify + PostgreSQL** backend with an admin dashboard, player analytics, push campaigns, **over-the-air patches** and forced updates
- Crash and ANR tracking with Sentry and Play Console, fixed release by release

<p align="center">
  <img src="assets/niles-end/search-every-house.jpg" alt="Search every house: 156 real towns" width="32%" />
  <img src="assets/niles-end/fight-or-run.jpg" alt="Fight or run" width="32%" />
  <img src="assets/niles-end/build-your-camp.jpg" alt="Build your camp" width="32%" />
</p>

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Nile's_End-05122A?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.nilesend.app)
[![Website](https://img.shields.io/badge/Website-nilesend.com-05122A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nilesend.com)

### 🧾 Orino POS & Vansales

Business software for retail and field sales, built for Orino Apps.

- **Orino POS**: billing, inventory, staff performance and real-time reports. [App](https://pos.orinoapps.com/)
- **Orino Vansales**: field sales and deliveries that work offline and sync with the warehouse. [App](https://vansale.orinoapps.com/login)
- One admin dashboard for both. [Dashboard](https://admin.orinoapps.com/login)

### 🔨 [Warshaty (ورشتي)](https://warshaty.net)

Management system for aluminum and UPVC workshops: calculates sizes and materials, prepares price quotes and tracks the profit of every job. Arabic first.

## Open source

- [**EGGamesDB**](https://github.com/Zeyad97/EGGamesDB), the open database of games made in Egypt ([eggamedb.com](https://www.eggamedb.com)): added Google Play and App Store listings for mobile games ([merged PR](https://github.com/Zeyad97/EGGamesDB/pull/10))

## Let's talk

Open to **full-time senior full stack roles** (remote or with relocation), **part-time work** and **freelance projects**: AI features, backend and APIs, performance, full stack products and 2D games.
See [how I can help](https://mohamed-tanash.vercel.app/hire/).
Email me at **[mohamedtanash104@gmail.com](mailto:mohamedtanash104@gmail.com)**, or find me on [LinkedIn](https://www.linkedin.com/in/mohamed-tanash).
