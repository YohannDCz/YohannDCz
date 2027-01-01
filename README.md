# Hi, I'm Yohann 👋

Full-stack developer working across web and mobile: Next.js, React Native (Expo), Flutter, PHP and Python.

🌐 **Portfolio:** [dicrescenzo.dev](https://dicrescenzo.dev)

---

## Projects

### Shared features

The features I want to turn into packages: one package per feature, so every project shares the same code. Most of them start from the TurboStarter base, and **[StarterPack](https://github.com/YohannDCz/electron-cli)** will hold their native version for each platform.

The features are grouped by type, in the order I build them. This list and the [D9 steps](#project-status) never overlap: a feature is a part that my projects share, and a step is something a project reaches. What is already a step, such as the database, the languages or the monitoring, is followed there only.

✅ already a package · 🟡 built inside the app, to extract · ⬜ not in the project

#### 🧱 1. Foundations

| Feature | Recursive | Singularity | Wellbeing | Binko | Wordy | Portfolio | Playbook |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Settings check**: the app refuses to start if a key is missing | ✅ | ✅ | ✅ | ⬜ | ⬜ | 🟡 | ✅ |
| **API**: typed routes, rate limits | ✅ | ✅ | ✅ | ⬜ | 🟡 | 🟡 | ✅ |
| **UI kit**: buttons, fields, cards and other components | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 | ✅ |

#### 👤 2. Accounts

| Feature | Recursive | Singularity | Wellbeing | Binko | Wordy | Portfolio | Playbook |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Email**: templates and sending | ✅ | ✅ | ✅ | ⬜ | ⬜ | 🟡 | ✅ |
| **Sign-in**: email, magic link, passkeys, two-factor, Google and Apple | ✅ | ✅ | ✅ | 🟡 | ⬜ | 🟡 | ✅ |
| **Organizations**: teams, members, invitations, roles | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Admin panel**: users, customers, organizations, content | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ | 🟡 | 🟡 |
| **Activity log**: who changed what, and when | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

#### 🗂️ 3. Content

| Feature | Recursive | Singularity | Wellbeing | Binko | Wordy | Portfolio | Playbook |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **File storage**: uploads and images | ✅ | ✅ | ✅ | 🟡 | ⬜ | 🟡 | ✅ |
| **Blog**: articles written in files | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Notifications**: reminders and alerts on the phone | 🟡 | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |

#### 🚀 4. Launch and growth

| Feature | Recursive | Singularity | Wellbeing | Binko | Wordy | Portfolio | Playbook |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Feature flags**: switch a feature on or off | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Analytics**: visits and events | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ | ⬜ |
| **Waitlist**: sign up before the launch | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| **Billing**: plans, checkout, subscriptions | ✅ | ✅ | ✅ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Onboarding and paywall**: first steps in the mobile app | 🟡 | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |

### Project by project

What each project is, with the features that belong only to it.

<details open>
<summary><b>Main projects</b> (7)</summary>

Wellbeing, Recursive and Singularity share the same **TurboStarter** base: Turborepo + pnpm, **Next.js 16** (App Router) with React 19 and TypeScript, a **Hono** API, **Drizzle ORM** on PostgreSQL, **Better Auth**, i18next, Tailwind CSS and the **Vercel AI SDK**. Playbook starts from the same base.

| Project | What it is | Stack |
| --- | --- | --- |
| [Wellbeing](https://wellbeing-inky.vercel.app) | Wellbeing platform: articles, experts, member accounts, paid plans and an AI assistant<br>**Own features:** articles and categories, article editor, expert directory, guided sessions with their player, calls with experts, AI coach and guided chat, planner, tracker, favourites, family accounts, search | TurboStarter, Supabase (storage), Stripe, xAI Grok, PostHog, Three.js |
| [Recursive](https://recursive-ruby.vercel.app) | Web and mobile app, sharing one codebase<br>**Own features:** 3D tetrahedron scene, word campaign with its countdown, experience menu, visitor tracks, tips (all in one package already), wallet ticket | TurboStarter + Expo (React Native), Supabase, Stripe, OpenAI, Three.js |
| [Singularity](https://singularity-seven-chi.vercel.app) | Creative meditation collective<br>**Own features:** 3D sphere field, scroll animations, arrival loader, practices with the weekly schedule, collective pages with applications, health check | TurboStarter, OpenAI, Three.js |
| Binko | Mobile app that helps sort waste: scan a product, find its bin, see collection points and days<br>**Own features:** product scan, product search, sorting guide, collection map, collection reminders, history, impact, badges | Flutter, Supabase, RevenueCat, Google Maps |
| [Wordy](https://wordy-mu-ten.vercel.app) | Word explorer in English and French: families, roots, sounds and offline dictionaries<br>**Own features:** offline dictionaries, word search, word families, root and morphology breakdown, respelling and syllables, synonym filters, favourites | React Native (Expo), SQLite |
| [StarterPack](https://github.com/YohannDCz/electron-cli) | The shared features above as packages, with a native version for each platform (in creation)<br>**Planned features:** one contract per feature, native packages for web, iOS, macOS, Android, Windows and Linux, cross-platform packages for Expo, Capacitor, React Native desktop, Electron, Tauri, Kotlin Multiplatform, Flutter, .NET MAUI, Avalonia, Skip and Qt, shared tokens and translations, command to add a feature to a project | TypeScript, Swift, Kotlin, C#, Rust, Dart, C++ |
| Playbook | My personal playbook: one app for my acting, music, sport, social media, coding, belongings and branding (in creation)<br>**Planned features:** one page per area, shared timeline, wiki and media library, concert reservations, posts from my social accounts, iPhone companion app | TurboStarter + Expo (React Native), Neon |

</details>

<details>
<summary><b>Medium projects</b> (6)</summary>

| Project | What it is | Stack |
| --- | --- | --- |
| [Portfolio](https://dicrescenzo.dev) | My portfolio in four languages (FR, EN, HI, AR), with its own admin panel<br>**Own features:** project pages with device frames, app preview in an iPhone frame, web terminal, multilingual fields, drag-and-drop ordering, CV page, image uploads, guest mode for the admin panel | Next.js 16, React 19, Tailwind CSS 4, shadcn/ui, Supabase, Resend |
| [Taillé d'or](https://airbnb-php.vercel.app) | Airbnb-style booking site (school project) | PHP, MariaDB |
| [Social View](https://facebook-php.vercel.app) | A mini social network built at HETIC | PHP, PostgreSQL |
| [Garage V. Parrot](https://garage-flutter.vercel.app) | Garage app: cars for sale, services, reviews, admin | Flutter, Supabase |
| Binko kiosk | Kiosk that recognises products by barcode or photo | React, Scandit, AWS SageMaker |
| Link sharing | Build and share a page of your links | React Native, Supabase |

</details>

<details>
<summary><b>Small projects</b> (12)</summary>

| Project | What it is | Stack |
| --- | --- | --- |
| [Cocktaylz](https://cocktaylz-reactnative.vercel.app) | Cocktail browser with search, filters and favourites | React Native (Expo) |
| [Kanban](https://kanban-react-sepia.vercel.app/) | Kanban task manager | React, TypeScript, Sass |
| [Forest Run](https://webrunner-w3c.vercel.app) | A runner game with a level editor | HTML, CSS, JavaScript |
| [macOS Ventura on the web](https://ventura-w3c.vercel.app) | The macOS desktop recreated in the browser: dock, windows, apps | HTML, CSS, JavaScript |
| Devjobs | Job board with search and filters | Flutter |
| myteam | Multi-page agency site as a mobile app | Flutter |
| Pompeii quiz | Quiz about the Pompeii casts, with a map | Flutter, Google Maps |
| The Chuck Game | A role-playing game in the terminal | Python |
| [StickerSmash](https://sticker-smash-reactnative.vercel.app) | Pick a photo, add stickers, save it | React Native (Expo) |
| [Simple Todo](https://github.com/YohannDCz/simpletodo-reactnative) | A simple todo list | React Native (Expo) |
| [Portfolio 1.0](https://portfolio-ashen-five-41.vercel.app/) | My first portfolio site | React, Vite |
| [Code archive](https://code-clones.vercel.app/) | My first websites, summer 2022, browsable from one page | HTML, CSS, ES5 |

</details>

_Most of the medium and small projects were cleaned up, updated and given tests in December 2026._

---

## Project status

Where each project stands across the eight phases of its life: **Drive → Docs → Design → Diversity → Develop → Differentiate → Database → Deploy**. Each phase is split into steps, grouped by type and in the order I do them, detailed in the tables below. The method has its own page: **[the D9 system](https://github.com/YohannDCz/YohannDCz/tree/main/d9)**. Percentages count a done step as 1 and a partial step as ½, and leave out steps that don't apply.

✅ done · 🟡 partly done · ❌ set up but failing · ⬜ not yet · ➖ doesn't apply

| Project | Overall | 🧭 Drive | 📚 Docs | 🎨 Design | 🌍 Diversity | 🛠️ Develop | ✨ Differentiate | 🗄️ Database | 🚀 Deploy |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Recursive](https://recursive.gold) | **73%** | ➖ | 89% | 89% | 69% | 70% | 50% | 69% | 70% |
| [Singularity](https://singularity.blue) | **70%** | 43% | 94% | 89% | 69% | 89% | 38% | 57% | 67% |
| [Wellbeing](https://www.wellbeing.pink) | **69%** | 21% | 83% | 78% | 75% | 85% | 44% | 88% | 65% |
| Binko | **54%** | 7% | 75% | 61% | 44% | 80% | 36% | 75% | 38% |
| [Wordy](https://wordy-mu-ten.vercel.app) | **40%** | ➖ | 64% | 50% | 36% | 28% | 25% | 67% | 30% |
| [StarterPack](https://github.com/YohannDCz/electron-cli) | **4%** | 7% | 30% | 0% | 0% | 0% | 0% | ➖ | 0% |
| Playbook | **34%** | 7% | 44% | 61% | 25% | 40% | 6% | 64% | 20% |
| **Medium** | **38%** | ➖ | 50% | 36% | 24% | 49% | 24% | 41% | 39% |
| **Small** | **39%** | ➖ | 53% | 39% | 22% | 49% | 28% | ➖ | 42% |

**Medium** and **Small** are calculated: in every table, they show the average of their projects.

- **Medium** (6): Portfolio, Taillé d'or, Social View, Garage V. Parrot, Binko kiosk, Link sharing.
- **Small** (12): Cocktaylz, Kanban, Forest Run, macOS Ventura, Devjobs, myteam, Pompeii quiz, The Chuck Game, StickerSmash, Simple Todo, Portfolio 1.0, Code archive.

<details open>
<summary><b>✏️ Draft</b>: The substance of a project, with the essential step of each block below.</summary>

Steps, in order: **1. Pitch deck** (Drive) → **2. README** (Docs) → **3. Design mockup** (Design) → **4. i18n** (Diversity) → **5. Features** (Develop) → **6. Offline** (Differentiate) → **7. Hosted database** (Database) → **8. Store deployment** (Deploy)

| Project | Draft | 1. Pitch deck | 2. README | 3. Design mockup | 4. i18n | 5. Features | 6. Offline | 7. Hosted DB | 8. Store deploy |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | **86%** | ➖ | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | 🟡 |
| Singularity | **71%** | ✅ | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ | ➖ |
| Wellbeing | **69%** | ⬜ | ✅ | ✅ | ✅ | ✅ | ⬜ | ✅ | 🟡 |
| Binko | **63%** | ⬜ | ✅ | ⬜ | ✅ | ✅ | 🟡 | ✅ | 🟡 |
| Wordy | **67%** | ➖ | ✅ | ⬜ | 🟡 | ✅ | ✅ | ➖ | 🟡 |
| StarterPack | **20%** | ⬜ | ✅ | ➖ | ⬜ | ⬜ | ⬜ | ➖ | ➖ |
| Playbook | **25%** | ⬜ | 🟡 | ⬜ | ⬜ | 🟡 | ⬜ | ✅ | ⬜ |
| Medium | **43%** | ➖ | 100% | 17% | 17% | 92% | 0% | 50% | 0% |
| Small | **47%** | ➖ | 96% | 32% | 0% | 100% | 29% | ➖ | 0% |

The marks come from the blocks below, so they are not counted twice in the percentages above.

</details>

<details>
<summary><b>🧭 Drive</b>: Steer the project with its business and technical documents.</summary>

**Understand**: **1. Market analysis** (customers and competitors) → **2. Product review** (users, gaps, priorities) → **3. Technical review** (code and architecture, with UML diagrams)

| Project | 1. Market analysis | 2. Product review | 3. Technical review |
| --- | :---: | :---: | :---: |
| Singularity | ⬜ | 🟡 | 🟡 |
| Wellbeing | ⬜ | 🟡 | 🟡 |
| Binko | ⬜ | ⬜ | 🟡 |
| StarterPack | ⬜ | ⬜ | 🟡 |
| Playbook | ⬜ | ⬜ | 🟡 |
| Lifestyle (coming) | ⬜ | ⬜ | 🟡 |

**Plan**: **4. Business plan** (offer, prices, costs, funding) → **5. Launch plan** (opening and first users) → **6. Financial forecast** (sales, costs, cash) → **7. Pitch deck** (slides for partners and investors)

| Project | 4. Business plan | 5. Launch plan | 6. Financial forecast | 7. Pitch deck |
| --- | :---: | :---: | :---: | :---: |
| Singularity | 🟡 | 🟡 | ⬜ | ✅ |
| Wellbeing | ⬜ | 🟡 | ⬜ | ⬜ |
| Binko | ⬜ | ⬜ | ⬜ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | ⬜ | ⬜ |
| Lifestyle (coming) | ⬜ | ⬜ | ⬜ | ⬜ |

These documents are tracked for the big projects only. Planned formats: Notion, Office and PDF. _Updated on 1 January 2027._

<details>
<summary><b>What goes in each document</b></summary>

| Document | Contents | Format |
| --- | --- | --- |
| Market analysis | Who needs it and who else is there: market size, trends, customer groups, competitors, rules to follow | Notion, Word, PDF |
| Product review | What to build first: users and their needs, what works, gaps, priorities, measures of success | Notion, Word, PDF |
| Technical review | How it is built and what to fix: architecture, data, API, security, tests, speed. With its UML and other diagrams: use case, class, sequence, activity, state, component and deployment, plus the data model and the user journeys | Notion, Word, PDF |
| Business plan | How the project earns money: problem, offer, prices, costs, team, funding, next steps | Notion, Word, PDF |
| Launch plan | When it opens and where the first users come from: channels, messages, dates, budget | Notion, PDF |
| Financial forecast | The next three years: sales, costs, cash and break-even, in a careful and a hopeful case | Excel, PDF |
| Pitch deck | The project in a few slides, for partners and investors | PowerPoint, PDF |

</details>

</details>

<details>
<summary><b>📚 Docs</b>: Explain the project, what is planned and what has changed.</summary>

**Project**: **1. README** (what it is) → **2. Setup** (how to run it locally) → **3. Architecture** (how the code is organised) → **4. Linear** (backlog and changelog together) → **5. License** (what others may do with the code)

| Project | 1. README | 2. Setup | 3. Architecture | 4. Linear | 5. License |
| --- | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | ✅ | ✅ |
| Singularity | ✅ | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | ✅ | ✅ |
| Binko | ✅ | 🟡 | ✅ | 🟡 | ⬜ |
| Wordy | ✅ | ✅ | ✅ | ✅ | 🟡 |
| StarterPack | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |
| Playbook | 🟡 | ✅ | ✅ | ⬜ | ✅ |
| Medium | 100% | 100% | 67% | 58% | 17% |
| Small | 96% | 83% | 75% | 50% | 8% |

**Legal**: **6. Legal notice** (who publishes and hosts it) → **7. Privacy policy** (personal data) → **8. Terms** (rules of use and sale) → **9. Cookie policy** (cookies and trackers)

| Project | 6. Legal notice | 7. Privacy policy | 8. Terms | 9. Cookie policy |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ | 🟡 |
| Singularity | 🟡 | ✅ | ✅ | ✅ |
| Wellbeing | ⬜ | 🟡 | ✅ | ✅ |
| Binko | ✅ | ✅ | ✅ | ➖ |
| Wordy | ⬜ | ⬜ | ➖ | ➖ |
| StarterPack | ➖ | ➖ | ➖ | ➖ |
| Playbook | ⬜ | ⬜ | ➖ | ⬜ |
| Medium | 8% | 17% | 17% | ➖ |
| Small | 0% | ➖ | ➖ | ➖ |

The Linear marks count the backlog and changelog each project already has. The four legal steps are ➖ when a project doesn't need the page.

</details>

<details>
<summary><b>🎨 Design</b>: Decide how it looks and feels, before and while it is built.</summary>

**Foundations**: **1. User flow** (path from the first screen to the goal) → **2. Mockups** (Figma or wireframes) → **3. Tokens** (colours, type, spacing) → **4. Theming** (light and dark modes) → **5. Design system** (tokens, components and rules in one documented place)

| Project | 1. User flow | 2. Mockups | 3. Tokens | 4. Theming | 5. Design system |
| --- | :---: | :---: | :---: | :---: | :---: |
| Recursive | 🟡 | ✅ | ✅ | ✅ | 🟡 |
| Singularity | ⬜ | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ⬜ | ✅ | ✅ | ✅ | 🟡 |
| Binko | ⬜ | ⬜ | ✅ | 🟡 | 🟡 |
| Wordy | ⬜ | ⬜ | ✅ | 🟡 | ✅ |
| StarterPack | ➖ | ➖ | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | ✅ | ✅ | 🟡 |
| Medium | 0% | 17% | 50% | 42% | 25% |
| Small | 0% | 32% | 45% | 40% | 10% |

**Screens**: **6. Responsive** (phone to desktop) → **7. Empty states** (empty, loading and error screens) → **8. Animations** (motion and transitions) → **9. Store visuals** (icon, sharing image, store screenshots)

| Project | 6. Responsive | 7. Empty states | 8. Animations | 9. Store visuals |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ | ✅ |
| Singularity | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | 🟡 |
| Binko | ✅ | ✅ | ✅ | 🟡 |
| Wordy | ✅ | 🟡 | 🟡 | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | 🟡 | ✅ | 🟡 | ✅ |
| Medium | 70% | 58% | 42% | 25% |
| Small | 77% | 55% | 55% | 32% |

**6. Responsive, screen by screen.** Checked on the main pages of each project, on 31 December 2026. The Responsive step above covers the whole project. Playbook is designed for phone and desktop, and its tablet view is still to check.

| Project | 📱 Phone | 📲 Tablet | 🖥️ Desktop |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ |
| Singularity | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ |
| Binko | ✅ | ➖ | ➖ |
| Wordy | ✅ | ✅ | ✅ |
| Playbook | 🟡 | ⬜ | 🟡 |
| Medium | 100% | 90% | 83% |
| Small | 82% | 86% | 92% |

<table>
  <tr>
    <td width="50%" align="center"><img src="screenshots/recursive.jpg" alt="Recursive on the screens it supports" width="100%"><br><b>Recursive</b></td>
    <td width="50%" align="center"><img src="screenshots/singularity.jpg" alt="Singularity on the screens it supports" width="100%"><br><b>Singularity</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/wellbeing.jpg" alt="Wellbeing on the screens it supports" width="100%"><br><b>Wellbeing</b></td>
    <td width="50%" align="center"><img src="screenshots/portfolio.jpg" alt="Portfolio on the screens it supports" width="100%"><br><b>Portfolio</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/wordy.jpg" alt="Wordy on the screens it supports" width="100%"><br><b>Wordy</b></td>
    <td width="50%" align="center"><img src="screenshots/binko.jpg" alt="Binko on the screens it supports" width="100%"><br><b>Binko</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/airbnb.jpg" alt="Taillé d'or on the screens it supports" width="100%"><br><b>Taillé d'or</b></td>
    <td width="50%" align="center"><img src="screenshots/facebook.jpg" alt="Social View on the screens it supports" width="100%"><br><b>Social View</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/kanban.jpg" alt="Kanban on the screens it supports" width="100%"><br><b>Kanban</b></td>
    <td width="50%" align="center"><img src="screenshots/cocktaylz.jpg" alt="Cocktaylz on the screens it supports" width="100%"><br><b>Cocktaylz</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/webrunner.jpg" alt="Forest Run on the screens it supports" width="100%"><br><b>Forest Run</b></td>
    <td width="50%" align="center"><img src="screenshots/ventura.jpg" alt="macOS Ventura on the screens it supports" width="100%"><br><b>macOS Ventura</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/stickersmash.jpg" alt="StickerSmash on the screens it supports" width="100%"><br><b>StickerSmash</b></td>
    <td width="50%" align="center"><img src="screenshots/portfolio-1-0.jpg" alt="Portfolio 1.0 on the screens it supports" width="100%"><br><b>Portfolio 1.0</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/devjobs.jpg" alt="Devjobs on the screens it supports" width="100%"><br><b>Devjobs</b></td>
    <td width="50%" align="center"><img src="screenshots/linksharing.jpg" alt="Link sharing on the screens it supports" width="100%"><br><b>Link sharing</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/my-team.jpg" alt="myteam on the screens it supports" width="100%"><br><b>myteam</b></td>
    <td width="50%" align="center"><img src="screenshots/quiz-app.jpg" alt="Pompeii quiz on the screens it supports" width="100%"><br><b>Pompeii quiz</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/simple-todo.jpg" alt="Simple Todo on the screens it supports" width="100%"><br><b>Simple Todo</b></td>
  </tr>
</table>

</details>

<details>
<summary><b>🌍 Diversity</b>: Open the project to everyone, whatever their abilities or language.</summary>

**Languages**: **1. i18n** (several languages) → **2. Local formats** (dates, numbers and prices written the local way) → **3. RTL** (right-to-left languages, such as Arabic)

| Project | 1. i18n | 2. Local formats | 3. RTL |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | 🟡 | 🟡 |
| Singularity | ✅ | 🟡 | 🟡 |
| Wellbeing | ✅ | ✅ | 🟡 |
| Binko | ✅ | 🟡 | ✅ |
| Wordy | 🟡 | ➖ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | 🟡 | ⬜ |
| Medium | 17% | 38% | 17% |
| Small | 0% | 50% | 0% |

**People**: **4. A11y** (accessibility) → **5. Large text** (readable when the text is twice as big) → **6. Reduced motion** (fewer animations for people who ask for it)

| Project | 4. A11y | 5. Large text | 6. Reduced motion |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ |
| Singularity | ✅ | 🟡 | ✅ |
| Wellbeing | ✅ | 🟡 | ✅ |
| Binko | ⬜ | 🟡 | ⬜ |
| Wordy | 🟡 | 🟡 | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ |
| Playbook | 🟡 | ⬜ | ✅ |
| Medium | 25% | 25% | 13% |
| Small | 33% | 27% | 20% |

**Devices**: **7. Compatibility** (earlier versions of phones, computers and browsers) → **8. Low connection** (usable on a slow network)

| Project | 7. Compatibility | 8. Low connection |
| --- | :---: | :---: |
| Recursive | 🟡 | ⬜ |
| Singularity | 🟡 | 🟡 |
| Wellbeing | 🟡 | 🟡 |
| Binko | 🟡 | ⬜ |
| Wordy | ⬜ | ✅ |
| StarterPack | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ |
| Medium | 10% | 50% |
| Small | 17% | 54% |

</details>

<details>
<summary><b>🛠️ Develop</b>: Write the code, then make it reliable.</summary>

**Code**: **1. Lint & types** (linter, formatter, type checks) → **2. Features** (everything planned is built) → **3. Scheduled** (syncs and jobs that run by themselves) → **4. Debug** (logging, error handling, debug tools)

| Project | 1. Lint & types | 2. Features | 3. Scheduled | 4. Debug |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | ✅ |
| Singularity | ✅ | ✅ | ➖ | ✅ |
| Wellbeing | ✅ | ✅ | 🟡 | ✅ |
| Binko | ✅ | ✅ | ✅ | ✅ |
| Wordy | 🟡 | ✅ | ➖ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | ✅ | 🟡 | 🟡 | 🟡 |
| Medium | 75% | 92% | 100% | 0% |
| Small | 67% | 100% | ➖ | 0% |

**Tests**: **5. Unit** (unit tests) → **6. Integration** (tests across modules, API or database) → **7. E2E** (end-to-end tests in a browser or device) → **8. Coverage** (coverage threshold)

| Project | 5. Unit | 6. Integration | 7. E2E | 8. Coverage |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | ⬜ |
| Singularity | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | ✅ |
| Binko | ✅ | ✅ | ⬜ | ✅ |
| Wordy | ⬜ | ⬜ | ⬜ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | 🟡 | ⬜ | ⬜ | ⬜ |
| Medium | 100% | 100% | 0% | 8% |
| Small | 83% | 67% | 17% | 0% |

**Upkeep**: **9. Security** (secrets, dependencies and access checked) → **10. Updates** (packages kept recent)

| Project | 9. Security | 10. Updates |
| --- | :---: | :---: |
| Recursive | 🟡 | 🟡 |
| Singularity | 🟡 | 🟡 |
| Wellbeing | 🟡 | 🟡 |
| Binko | 🟡 | 🟡 |
| Wordy | 🟡 | 🟡 |
| StarterPack | ⬜ | ⬜ |
| Playbook | 🟡 | 🟡 |
| Medium | 17% | 38% |
| Small | 46% | 61% |

**3. Scheduled, sync by sync.** What runs by itself in each project, checked in the code on 1 January 2027. The others have nothing to keep in sync yet.

| Project | What runs by itself | When |
| --- | --- | --- |
| Recursive | Euro to dollar rate | Every hour |
| | Tracks, between the device and the account | At sign-in and after each change |
| | Payments | As they happen |
| Wellbeing | Articles and reviews | Every 1 to 5 minutes |
| | Home page | Every hour |
| | Payments | As they happen |
| Binko | Clean-up of old searches | Every day |
| | Collection reminders | On the days chosen by the user |
| | Subscriptions | As they change |
| Playbook | Projects, from my portfolio | Every day |
| | Social posts | Every day, once the accounts are connected |
| Portfolio (Medium) | Pages, from the database | Every minute |
| | Project dates, from GitHub | Every day |

</details>

<details>
<summary><b>✨ Differentiate</b>: Go further than a project that simply works.</summary>

**Extras**: **1. AI features** (AI that helps the user) → **2. Offline** (the main part works without a connection) → **3. Shortcuts** (keyboard or home screen shortcuts)

| Project | 1. AI features | 2. Offline | 3. Shortcuts |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | 🟡 | ⬜ |
| Singularity | 🟡 | ⬜ | ⬜ |
| Wellbeing | ✅ | ⬜ | 🟡 |
| Binko | 🟡 | 🟡 | ⬜ |
| Wordy | ⬜ | ✅ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | ⬜ |
| Medium | 17% | 0% | 10% |
| Small | 0% | 29% | 17% |

**Speed**: **4. Refactoring** (clean-up passes on the code) → **5. Performance** (loads fast, even on a phone) → **6. Lite version** (a lighter mode for slow phones and networks)

| Project | 4. Refactoring | 5. Performance | 6. Lite version |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | ⬜ | ⬜ |
| Singularity | ✅ | ⬜ | 🟡 |
| Wellbeing | 🟡 | 🟡 | ⬜ |
| Binko | ✅ | 🟡 | ⬜ |
| Wordy | ⬜ | 🟡 | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | ⬜ |
| Medium | 50% | 42% | 0% |
| Small | 54% | 50% | 0% |

**Audience**: **7. SEO** (title, description and other search basics) → **8. Newsletter** (news by email for those who want it)

| Project | 7. SEO | 8. Newsletter |
| --- | :---: | :---: |
| Recursive | ✅ | 🟡 |
| Singularity | ✅ | ⬜ |
| Wellbeing | ✅ | ⬜ |
| Binko | ➖ | ⬜ |
| Wordy | 🟡 | ⬜ |
| StarterPack | ➖ | ⬜ |
| Playbook | 🟡 | ⬜ |
| Medium | 60% | 0% |
| Small | 50% | ➖ |

</details>

<details>
<summary><b>🗄️ Database</b>: Model, change and protect the data.</summary>

**Structure**: **1. Schema** (data model) → **2. Migrations** (versioned changes) → **3. Database rules** (roles, RLS, auth checks) → **4. Seeds** (demo or starter data)

| Project | 1. Schema | 2. Migrations | 3. Database rules | 4. Seeds |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | ✅ |
| Singularity | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | ✅ |
| Binko | ✅ | ✅ | ✅ | 🟡 |
| Wordy | 🟡 | ➖ | ➖ | 🟡 |
| StarterPack | ➖ | ➖ | ➖ | ➖ |
| Playbook | ✅ | ✅ | ✅ | ⬜ |
| Medium | 75% | 17% | 50% | 58% |
| Small | ➖ | ➖ | ➖ | ➖ |

**Live data**: **5. Hosted** (managed database online) → **6. Populate** (filled with real content) → **7. Backups** (saved, and a restore tried) → **8. Export & delete** (users can take or erase their data)

| Project | 5. Hosted | 6. Populate | 7. Backups | 8. Export & delete |
| --- | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ⬜ | 🟡 | 🟡 |
| Singularity | ⬜ | ⬜ | ⬜ | ➖ |
| Wellbeing | ✅ | ✅ | 🟡 | 🟡 |
| Binko | ✅ | 🟡 | 🟡 | 🟡 |
| Wordy | ➖ | ✅ | ➖ | ➖ |
| StarterPack | ➖ | ➖ | ➖ | ➖ |
| Playbook | ✅ | ⬜ | 🟡 | ➖ |
| Medium | 50% | 50% | 8% | 13% |
| Small | ➖ | ➖ | ➖ | ➖ |

</details>

<details>
<summary><b>🚀 Deploy</b>: Ship it and keep it running.</summary>

**Release**: **1. Build** (production build) → **2. CI** (tests run on every push) → **3. Hosting** (live online) → **4. Domain** (custom domain) → **5. Stores** (App Store / Play Store)

| Project | 1. Build | 2. CI | 3. Hosting | 4. Domain | 5. Stores |
| --- | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ❌ | ✅ | ✅ | 🟡 |
| Singularity | ✅ | ❌ | ✅ | ✅ | ➖ |
| Wellbeing | ✅ | ❌ | ✅ | ✅ | 🟡 |
| Binko | ✅ | ❌ | ➖ | ➖ | 🟡 |
| Wordy | ✅ | ⬜ | ✅ | ⬜ | 🟡 |
| StarterPack | ⬜ | ⬜ | ➖ | ➖ | ➖ |
| Playbook | ✅ | ⬜ | 🟡 | ⬜ | ⬜ |
| Medium | 100% | 50% | 100% | 17% | 0% |
| Small | 100% | 67% | 92% | 0% | 0% |

**Operations**: **6. Monitoring** (errors and alerts) → **7. Status** (an alert when the site is down) → **8. Rollback** (back to the previous version in minutes) → **9. Maintenance** (a clear page during planned work) → **10. Feedback** (users can write from inside the project)

| Project | 6. Monitoring | 7. Status | 8. Rollback | 9. Maintenance | 10. Feedback |
| --- | :---: | :---: | :---: | :---: | :---: |
| Recursive | 🟡 | 🟡 | 🟡 | 🟡 | ✅ |
| Singularity | 🟡 | 🟡 | 🟡 | ⬜ | ✅ |
| Wellbeing | ✅ | ⬜ | 🟡 | ⬜ | ✅ |
| Binko | ⬜ | ⬜ | ⬜ | ⬜ | ✅ |
| Wordy | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ |
| StarterPack | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ |
| Medium | 0% | 0% | 50% | 0% | 40% |
| Small | 0% | 0% | 50% | ➖ | 100% |

</details>

_Filled in from what each repository contains (docs, tests, CI workflows, migrations, deploy config) and from the live sites, as of 1 January 2027._
