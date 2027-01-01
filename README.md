# Hi, I'm Yohann 👋

Full-stack developer working across web and mobile: Next.js, React Native (Expo), Flutter, PHP and Python.

🌐 **Portfolio:** [dicrescenzo.dev](https://dicrescenzo.dev)

---

## Projects

### Shared features

The features I want to turn into packages: one package per feature, so every project shares the same code. Most of them start from the TurboStarter base, and **[electron-cli](https://github.com/YohannDCz/electron-cli)** will hold their native version for each platform.

✅ already a package · 🟡 built inside the app, to extract · ⬜ not in the project

| Feature | Recursive | Singularity | Wellbeing | Binko | Wordy | Portfolio |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Sign-in**: email, magic link, passkeys, two-factor, Google and Apple | ✅ | ✅ | ✅ | 🟡 | ⬜ | 🟡 |
| **Billing**: plans, checkout, subscriptions | ✅ | ✅ | ✅ | 🟡 | ⬜ | ⬜ |
| **API**: typed routes, access checks, rate limits | ✅ | ✅ | ✅ | ⬜ | 🟡 | 🟡 |
| **Database**: schema, migrations, seeds | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| **Email**: templates and sending | ✅ | ✅ | ✅ | ⬜ | ⬜ | 🟡 |
| **File storage**: uploads and images | ✅ | ✅ | ✅ | 🟡 | ⬜ | 🟡 |
| **Blog and legal pages**: content written in files | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| **Languages**: translations and local formats | ✅ | ✅ | ✅ | 🟡 | ⬜ | 🟡 |
| **Analytics**: visits and events | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| **Feature flags**: switch a feature on or off | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| **Monitoring**: errors and alerts | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| **UI kit**: components, tokens, themes | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 |
| **Neon connection**: one access point to the hosted database | ✅ | ⬜ | ✅ | 🟡 | ⬜ | 🟡 |
| **Browser tests**: shared test pages and helpers | 🟡 | 🟡 | ✅ | ⬜ | ⬜ | ⬜ |
| **Organizations**: teams, members, invitations, roles | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |
| **Admin panel**: users, customers, organizations, content | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ | 🟡 |
| **AI**: chat and assistants | 🟡 | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ |
| **Onboarding and paywall**: first steps in the mobile app | 🟡 | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ |
| **Notifications**: reminders and alerts on the phone | 🟡 | ⬜ | 🟡 | 🟡 | ⬜ | ⬜ |
| **Waitlist**: sign up before the launch | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| **Contact form**: message sent by email | 🟡 | 🟡 | 🟡 | ⬜ | ⬜ | 🟡 |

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
| [electron-cli](https://github.com/YohannDCz/electron-cli) | The shared features above as packages, with a native version for each platform (in creation)<br>**Planned features:** one contract per feature, native packages for web, iOS, macOS, Android, Windows and Linux, cross-platform packages for Expo, Capacitor, React Native desktop, Electron, Tauri, Kotlin Multiplatform, Flutter, .NET MAUI, Avalonia, Skip and Qt, shared tokens and translations, command to add a feature to a project | TypeScript, Swift, Kotlin, C#, Rust, Dart, C++ |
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

Where each project stands across the eight phases of its life: **Drive → Docs → Design → Diversity → Develop → Differentiate → Database → Deploy**. Each phase is split into ordered steps, detailed in the tables below. The method has its own page: **[the D9 system](https://github.com/YohannDCz/YohannDCz/tree/main/d9)**. Percentages count a done step as 1 and a partial step as ½, and leave out steps that don't apply.

✅ done · 🟡 partly done · ❌ set up but failing · ⬜ not yet · ➖ doesn't apply

| Project | Overall | 🧭 Drive | 📚 Docs | 🎨 Design | 🌍 Diversity | 🛠️ Develop | ✨ Differentiate | 🗄️ Database | 🚀 Deploy |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [Recursive](https://recursive.gold) | **77%** | ➖ | 89% | 93% | 67% | 75% | 58% | 75% | 75% |
| [Singularity](https://singularity.blue) | **77%** | 43% | 94% | 100% | 75% | 100% | 50% | 67% | 80% |
| [Wellbeing](https://www.wellbeing.pink) | **76%** | 21% | 83% | 93% | 83% | 94% | 50% | 100% | 83% |
| Binko | **59%** | 7% | 75% | 64% | 42% | 88% | 50% | 83% | 50% |
| [Wordy](https://wordy-mu-ten.vercel.app) | **46%** | ➖ | 64% | 64% | 40% | 21% | 33% | 67% | 42% |
| [Electron](https://github.com/YohannDCz/electron-cli) | **5%** | 7% | 30% | 0% | 0% | 0% | 0% | ➖ | 0% |
| Playbook | **40%** | ➖ | 44% | 64% | 33% | 38% | 8% | 67% | 25% |
| **Medium** | **44%** | ➖ | 50% | 43% | 27% | 55% | 27% | 50% | 50% |
| **Small** | **42%** | ➖ | 53% | 45% | 23% | 48% | 30% | ➖ | 47% |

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
| Electron | **20%** | ⬜ | ✅ | ➖ | ⬜ | ⬜ | ⬜ | ➖ | ➖ |
| Playbook | **29%** | ➖ | 🟡 | ⬜ | ⬜ | 🟡 | ⬜ | ✅ | ⬜ |
| Medium | **43%** | ➖ | 100% | 17% | 17% | 92% | 0% | 50% | 0% |
| Small | **47%** | ➖ | 96% | 32% | 0% | 100% | 29% | ➖ | 0% |

The marks come from the blocks below, so they are not counted twice in the percentages above.

</details>

<details>
<summary><b>🧭 Drive</b>: Steer the project with its business and technical documents.</summary>

Steps, in order: **1. Market analysis** (customers and competitors) → **2. Product review** (users, gaps, priorities) → **3. Technical review** (code and architecture, with UML diagrams) → **4. Business plan** (offer, prices, costs, funding) → **5. Launch plan** (opening and first users) → **6. Financial forecast** (sales, costs, cash) → **7. Pitch deck** (slides for partners and investors)

| Project | 1. Market analysis | 2. Product review | 3. Technical review | 4. Business plan | 5. Launch plan | 6. Financial forecast | 7. Pitch deck |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Singularity | ⬜ | 🟡 | 🟡 | 🟡 | 🟡 | ⬜ | ✅ |
| Wellbeing | ⬜ | 🟡 | 🟡 | ⬜ | 🟡 | ⬜ | ⬜ |
| Binko | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| Electron | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |
| Lifestyle (coming) | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ |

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

Steps, in order: **1. README** (what it is) → **2. Setup** (how to run it locally) → **3. Architecture** (how the code is organised) → **4. Linear** (backlog and changelog together) → **5. License** (what others may do with the code) → **6. Legal notice** (who publishes and hosts it) → **7. Privacy policy** (personal data) → **8. Terms** (rules of use and sale) → **9. Cookie policy** (cookies and trackers)

| Project | 1. README | 2. Setup | 3. Architecture | 4. Linear | 5. License | 6. Legal notice | 7. Privacy policy | 8. Terms | 9. Cookie policy |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 |
| Singularity | ✅ | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | ✅ | ✅ | ⬜ | 🟡 | ✅ | ✅ |
| Binko | ✅ | 🟡 | ✅ | 🟡 | ⬜ | ✅ | ✅ | ✅ | ➖ |
| Wordy | ✅ | ✅ | ✅ | ✅ | 🟡 | ⬜ | ⬜ | ➖ | ➖ |
| Electron | ✅ | ⬜ | 🟡 | ⬜ | ⬜ | ➖ | ➖ | ➖ | ➖ |
| Playbook | 🟡 | ✅ | ✅ | ⬜ | ✅ | ⬜ | ⬜ | ➖ | ⬜ |
| Medium | 100% | 100% | 67% | 58% | 17% | 8% | 17% | 17% | ➖ |
| Small | 96% | 83% | 75% | 50% | 8% | 0% | ➖ | ➖ | ➖ |

The Linear marks count the backlog and changelog each project already has. The four legal steps are ➖ when a project doesn't need the page.

</details>

<details>
<summary><b>🎨 Design</b>: Decide how it looks and feels, before and while it is built.</summary>

Steps, in order: **1. Mockups** (Figma or wireframes) → **2. Tokens** (colours, type, spacing) → **3. UI kit** (reusable components) → **4. Design system** (tokens, components and rules in one documented place) → **5. Responsive** (phone to desktop) → **6. Theming** (light and dark modes) → **7. Animations** (motion and transitions)

| Project | 1. Mockups | 2. Tokens | 3. UI kit | 4. Design system | 5. Responsive | 6. Theming | 7. Animations |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | ✅ |
| Singularity | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | ✅ |
| Binko | ⬜ | ✅ | 🟡 | 🟡 | ✅ | 🟡 | ✅ |
| Wordy | ⬜ | ✅ | 🟡 | ✅ | ✅ | 🟡 | 🟡 |
| Electron | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ✅ | ✅ | 🟡 | 🟡 | ✅ | 🟡 |
| Medium | 17% | 50% | 58% | 25% | 70% | 42% | 42% |
| Small | 32% | 45% | 55% | 10% | 77% | 40% | 55% |

**5. Responsive, screen by screen.** Checked on the main pages of each project, on 31 December 2026. The Responsive step above covers the whole project.

| Project | 📱 Phone | 📲 Tablet | 🖥️ Desktop |
| --- | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ |
| Singularity | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | ✅ | ✅ |
| Binko | ✅ | ➖ | ➖ |
| Wordy | ✅ | ✅ | ✅ |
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

Steps, in order: **1. A11y** (accessibility) → **2. i18n** (several languages) → **3. RTL** (right-to-left languages, such as Arabic) → **4. Local formats** (dates, numbers and prices written the local way) → **5. Reduced motion** (fewer animations for people who ask for it) → **6. Low connection** (usable on a slow network)

| Project | 1. A11y | 2. i18n | 3. RTL | 4. Local formats | 5. Reduced motion | 6. Low connection |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | 🟡 | 🟡 | ✅ | ⬜ |
| Singularity | ✅ | ✅ | 🟡 | 🟡 | ✅ | 🟡 |
| Wellbeing | ✅ | ✅ | 🟡 | ✅ | ✅ | 🟡 |
| Binko | ⬜ | ✅ | ✅ | 🟡 | ⬜ | ⬜ |
| Wordy | 🟡 | 🟡 | ⬜ | ➖ | ⬜ | ✅ |
| Electron | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | 🟡 | ⬜ | ⬜ | 🟡 | ✅ | ⬜ |
| Medium | 25% | 17% | 17% | 38% | 13% | 50% |
| Small | 33% | 0% | 0% | 50% | 20% | 54% |

</details>

<details>
<summary><b>🛠️ Develop</b>: Write the code, then make it reliable.</summary>

Steps, in order: **1. Features** (everything planned is built) → **2. Scheduled** (syncs and jobs that run by themselves) → **3. Lint & types** (linter, formatter, type checks) → **4. Debug** (logging, error handling, debug tools) → **5. Unit** (unit tests) → **6. Integration** (tests across modules, API or database) → **7. E2E** (end-to-end tests in a browser or device) → **8. Coverage** (coverage threshold)

| Project | 1. Features | 2. Scheduled | 3. Lint & types | 4. Debug | 5. Unit | 6. Integration | 7. E2E | 8. Coverage |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | 🟡 | ✅ | ✅ | ✅ | ✅ | 🟡 | ⬜ |
| Singularity | ✅ | ➖ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Wellbeing | ✅ | 🟡 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Binko | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⬜ | ✅ |
| Wordy | ✅ | ➖ | 🟡 | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Electron | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Playbook | 🟡 | 🟡 | ✅ | 🟡 | 🟡 | ⬜ | ⬜ | ⬜ |
| Medium | 92% | 100% | 75% | 0% | 100% | 100% | 0% | 8% |
| Small | 100% | ➖ | 67% | 0% | 83% | 67% | 17% | 0% |

**2. Scheduled, sync by sync.** What runs by itself in each project, checked in the code on 1 January 2027. The others have nothing to keep in sync yet.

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

Steps, in order: **1. Performance** (loads fast, even on a phone) → **2. Refactoring** (clean-up passes on the code) → **3. SEO** (title, description and other search basics) → **4. AI features** (AI that helps the user) → **5. Offline** (the main part works without a connection) → **6. Lite version** (a lighter mode for slow phones and networks)

| Project | 1. Performance | 2. Refactoring | 3. SEO | 4. AI features | 5. Offline | 6. Lite version |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ⬜ | ✅ | ✅ | ✅ | 🟡 | ⬜ |
| Singularity | ⬜ | ✅ | ✅ | 🟡 | ⬜ | 🟡 |
| Wellbeing | 🟡 | 🟡 | ✅ | ✅ | ⬜ | ⬜ |
| Binko | 🟡 | ✅ | ➖ | 🟡 | 🟡 | ⬜ |
| Wordy | 🟡 | ⬜ | 🟡 | ⬜ | ✅ | ⬜ |
| Electron | ⬜ | ⬜ | ➖ | ⬜ | ⬜ | ⬜ |
| Playbook | ⬜ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| Medium | 42% | 50% | 60% | 17% | 0% | 0% |
| Small | 50% | 54% | 50% | 0% | 29% | 0% |

</details>

<details>
<summary><b>🗄️ Database</b>: Model, change and protect the data.</summary>

Steps, in order: **1. Schema** (data model) → **2. Migrations** (versioned changes) → **3. Seeds** (demo or starter data) → **4. Access rules** (roles, RLS, auth checks) → **5. Hosted** (managed database online) → **6. Populate** (filled with real content)

| Project | 1. Schema | 2. Migrations | 3. Seeds | 4. Access rules | 5. Hosted | 6. Populate |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ✅ | ✅ | 🟡 | ✅ | ⬜ |
| Singularity | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ |
| Wellbeing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Binko | ✅ | ✅ | 🟡 | ✅ | ✅ | 🟡 |
| Wordy | 🟡 | ➖ | 🟡 | ➖ | ➖ | ✅ |
| Electron | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |
| Playbook | ✅ | ✅ | ⬜ | ✅ | ✅ | ⬜ |
| Medium | 75% | 17% | 58% | 50% | 50% | 50% |
| Small | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ |

</details>

<details>
<summary><b>🚀 Deploy</b>: Ship it and keep it running.</summary>

Steps, in order: **1. Build** (production build) → **2. CI** (tests run on every push) → **3. Hosting** (live online) → **4. Domain** (custom domain) → **5. Monitoring** (errors and analytics) → **6. Stores** (App Store / Play Store)

| Project | 1. Build | 2. CI | 3. Hosting | 4. Domain | 5. Monitoring | 6. Stores |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Recursive | ✅ | ❌ | ✅ | ✅ | 🟡 | 🟡 |
| Singularity | ✅ | ❌ | ✅ | ✅ | 🟡 | ➖ |
| Wellbeing | ✅ | ❌ | ✅ | ✅ | ✅ | 🟡 |
| Binko | ✅ | ❌ | ➖ | ➖ | ⬜ | 🟡 |
| Wordy | ✅ | ⬜ | ✅ | ⬜ | ⬜ | 🟡 |
| Electron | ⬜ | ⬜ | ➖ | ➖ | ⬜ | ➖ |
| Playbook | ✅ | ⬜ | 🟡 | ⬜ | ⬜ | ⬜ |
| Medium | 100% | 50% | 100% | 17% | 0% | 0% |
| Small | 100% | 67% | 92% | 0% | 0% | 0% |

</details>

_Filled in from what each repository contains (docs, tests, CI workflows, migrations, deploy config) and from the live sites, as of 1 January 2027._
