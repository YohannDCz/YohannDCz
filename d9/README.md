# The D9 system

D9 is how I follow a project from the first idea to the store: **nine blocks that all start with D**. The first one, Draft, is the substance of the project. The eight others go into detail, in 69 steps.

**Draft → Drive → Docs → Design → Diversity → Develop → Differentiate → Database → Deploy**

The D9 status of all my projects is on [my profile](https://github.com/YohannDCz#project-status).

- [The nine blocks](#the-nine-blocks)
- [Marks and percentages](#marks-and-percentages)
- [How to use it](#how-to-use-it)
- [Every step, block by block](#every-step-block-by-block)
- [Template to copy](#template-to-copy)

## The nine blocks

| Block | The question it answers | Steps | Its step in Draft |
| --- | --- | :---: | --- |
| ✏️ **Draft** | What is the substance of the project? | 8 | |
| 🧭 **Drive** | Is it worth building, and how? | 7 | Pitch deck |
| 📚 **Docs** | Can someone else understand it? | 9 | README |
| 🎨 **Design** | What does it look and feel like? | 9 | Design mockup |
| 🌍 **Diversity** | Who could be left out? | 8 | i18n |
| 🛠️ **Develop** | Does it work, and keep working? | 10 | Features |
| ✨ **Differentiate** | Why choose this one? | 8 | Offline |
| 🗄️ **Database** | Is the data sound and safe? | 8 | Hosted database |
| 🚀 **Deploy** | Can people use it today? | 10 | Store deployment |

Inside a block, the steps are grouped by type and follow the order I do them.

Draft has no steps of its own. It takes the essential step of each of the eight other blocks, so it shows at a glance whether a project really exists.

## Marks and percentages

| Mark | Meaning | Counts as |
| :---: | --- | :---: |
| ✅ | Done | 1 |
| 🟡 | Partly done | ½ |
| ❌ | Set up but failing | ½ |
| ⬜ | Not yet | 0 |
| ➖ | Doesn't apply | Left out |

- **A block** is the average of its steps. For example, five steps marked ✅ 🟡 ✅ 🟡 ⬜ make 3 out of 5, so 60%.
- **Overall** is the average of all the steps together, not the average of the blocks: a block with ten steps weighs more than a block with seven.
- **Draft** has its own percentage. It is not added to Overall, because its steps are already counted in their blocks.
- **A group of small projects** can share one row: the average of all its projects.

## How to use it

1. **Start with Draft.** Its eight steps are enough to show an idea, build it and put it in people's hands.
2. **Then go block by block.** The order is a guide: several blocks can move at the same time.
3. **Write ➖ when a step doesn't apply.** A website needs no store, and a game may need no database.
4. **Mark what can be checked.** A mark comes from the code, a document, a test or the live site, never from memory.
5. **Date the status** each time it is updated.

## Every step, block by block

### 🧭 Drive

Steer the project with its business and technical documents.

**Understand**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. Market analysis** | Who needs it and who else is there: market size, trends, customer groups, competitors, rules to follow | The main customers and competitors are named, with sources |
| **2. Product review** | What to build first: users and their needs, what works, gaps, measures of success | The next things to build are listed in order of priority |
| **3. Technical review** | How it is built and what to fix: architecture, data, API, security, tests, speed | It is written, with its UML and other diagrams |

**Plan**

| Step | What it covers | Done when |
| --- | --- | --- |
| **4. Business plan** | How the project earns money: problem, offer, prices, costs, team, funding | Prices, costs and next steps are written down |
| **5. Launch plan** | When it opens and where the first users come from: channels, messages, budget | There is a date, and a channel for the first users |
| **6. Financial forecast** | The next three years: sales, costs, cash and break-even | It has a careful case and a hopeful case |
| **7. Pitch deck** ✏️ | The project in a few slides | It is ready to show to a partner or an investor |

### 📚 Docs

Explain the project, what is planned and what has changed.

**Project**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. README** ✏️ | What the project is | A newcomer understands it in a minute |
| **2. Setup** | How to run it locally | Someone else can start it by following the steps |
| **3. Architecture** | How the code is organised | The folders and main parts are described |
| **4. Linear** | Backlog and changelog together | Both exist and are up to date; only one counts as partial |
| **5. License** | What others may do with the code | A licence file says it |

**Legal**

| Step | What it covers | Done when |
| --- | --- | --- |
| **6. Legal notice** | Who publishes the project and who hosts it | The publisher and the host are named, with their contact details |
| **7. Privacy policy** | Which personal data is collected, why and for how long | It matches what the project really collects; a project that collects nothing gets ➖ |
| **8. Terms** | Rules for using it, and for buying | They cover accounts, payments and cancelling, when the project has them |
| **9. Cookie policy** | Cookies and other trackers | Each one is listed with its purpose, and refusing the optional ones is as easy as accepting; no cookies gets ➖ |

### 🎨 Design

Decide how it looks and feels, before and while it is built.

**Foundations**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. User flow** | The path from the first screen to the goal | It is drawn, with each screen and each choice |
| **2. Mockups** ✏️ | Figma or wireframes | The main screens are drawn |
| **3. Tokens** | Colours, type, spacing | They are defined in one place and used everywhere |
| **4. Theming** | Light and dark modes | Both modes are readable on every page |
| **5. Design system** | Tokens, components and rules together | It is documented in one place; pieces without documentation count as partial |

**Screens**

| Step | What it covers | Done when |
| --- | --- | --- |
| **6. Responsive** | Phone to desktop | The main pages are checked on every screen size it targets |
| **7. Empty states** | Empty, loading and error screens | Each main screen has the three; some of them count as partial |
| **8. Animations** | Motion and transitions | The main actions and page changes are animated |
| **9. Store visuals** | Icon, sharing image, store screenshots | They are ready for each place where the project is shown; the icon alone counts as partial |

### 🌍 Diversity

Open the project to everyone, whatever their abilities or language.

**Languages**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. i18n** ✏️ | Several languages | At least two languages are complete |
| **2. Local formats** | Dates, numbers and prices | They follow the language of the visitor |
| **3. RTL** | Right-to-left languages, such as Arabic | The whole layout mirrors correctly |

**People**

| Step | What it covers | Done when |
| --- | --- | --- |
| **4. A11y** | Accessibility | Keyboard, screen reader and contrast are checked |
| **5. Large text** | Readable when the text is twice as big | The text follows the size set on the device, and nothing overflows or is cut |
| **6. Reduced motion** | Fewer animations for people who ask for it | Animations follow the system setting |

**Devices**

| Step | What it covers | Done when |
| --- | --- | --- |
| **7. Compatibility** | Earlier versions of iOS, Android, macOS, Windows and the browsers | The oldest supported version of each is written down and has been tested; a minimum without a test, or a test on recent versions only, counts as partial |
| **8. Low connection** | Usable on a slow network | The main content shows in about 2.5 seconds on a simulated slow 4G, or works on the device |

### 🛠️ Develop

Write the code, then make it reliable.

**Code**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. Lint & types** | Linter, formatter, type checks | They run without errors |
| **2. Features** ✏️ | Everything planned is built | Every planned feature of this version works |
| **3. Scheduled** | Syncs and jobs that run by themselves: daily jobs, refreshed data, payments, reminders | Each one is listed with how often it runs, and runs without anyone starting it; part of them counts as partial |
| **4. Debug** | Logging, error handling, debug tools | Errors are caught, logged and easy to trace |

**Tests**

| Step | What it covers | Done when |
| --- | --- | --- |
| **5. Unit** | Unit tests | The main rules are tested one by one |
| **6. Integration** | Tests across modules, API or database | The parts are tested together |
| **7. E2E** | End-to-end tests in a browser or device | The main journey is tested like a real user |
| **8. Coverage** | Coverage threshold | A minimum is set, and a change that goes below it is refused |

**Upkeep**

| Step | What it covers | Done when |
| --- | --- | --- |
| **9. Security** | Secrets, dependencies and access | All three are checked and no serious problem is left |
| **10. Updates** | Packages kept recent | No package is more than one major version behind; a few late ones count as partial |

### ✨ Differentiate

Go further than a project that simply works.

**Extras**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. AI features** | AI that helps the user | One AI feature is useful in the main journey |
| **2. Offline** ✏️ | Works without a connection | The main part still works with the network off |
| **3. Shortcuts** | Keyboard or home screen shortcuts | The most frequent actions have one, and the user can find the list |

**Speed**

| Step | What it covers | Done when |
| --- | --- | --- |
| **4. Refactoring** | Clean-up passes on the code | No large clean-up is left to do |
| **5. Performance** | Loads fast, even on a phone | Lighthouse gives 90 or more on mobile; 50 to 89 counts as partial |
| **6. Lite version** | A lighter mode for slow phones and networks | The user can choose it, or it starts by itself |

**Audience**

| Step | What it covers | Done when |
| --- | --- | --- |
| **7. SEO** | Title, description and other search basics | Each public page has its own, with a sitemap and a sharing image |
| **8. Newsletter** | News by email for those who want it | People can subscribe and unsubscribe, and one issue has been sent |

### 🗄️ Database

Model, change and protect the data.

**Structure**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. Schema** | Data model | Tables and their relations are defined in the code |
| **2. Migrations** | Versioned changes | Every change to the schema is a file in the repository |
| **3. Database rules** | Roles, RLS, auth checks | The server checks who can read and write each table |
| **4. Seeds** | Demo or starter data | One command fills an empty database |

**Live data**

| Step | What it covers | Done when |
| --- | --- | --- |
| **5. Hosted** ✏️ | Managed database online | The live project uses it |
| **6. Populate** | Real content | It holds real content, not only demo data |
| **7. Backups** | Automatic copies of the data | A backup has really been restored once; automatic copies alone count as partial |
| **8. Export & delete** | Users can take or erase their data | Both work from the account; only one counts as partial |

### 🚀 Deploy

Ship it and keep it running.

**Release**

| Step | What it covers | Done when |
| --- | --- | --- |
| **1. Build** | Production build | It succeeds with one command |
| **2. CI** | Tests run on every push | It is set up and passing |
| **3. Hosting** | Live online | Anyone can open it |
| **4. Domain** | Custom domain | The project has its own address |
| **5. Stores** ✏️ | App Store or Play Store | It can be installed from the store |

**Operations**

| Step | What it covers | Done when |
| --- | --- | --- |
| **6. Monitoring** | Errors and analytics | A failure in production sends an alert |
| **7. Status** | Know when the site is down | An alert arrives within minutes; a health address alone counts as partial |
| **8. Rollback** | Back to the previous version | It takes minutes and has been tried; possible but never tried counts as partial |
| **9. Maintenance** | A clear page during planned work | It can be switched on in minutes, and says when the project is back |
| **10. Feedback** | Users can write from inside the project | The message really reaches someone |

✏️ marks the step that is also in Draft.

## Template to copy

For one project. Replace each ⬜ as the project moves forward.

```markdown
## D9 status

✅ done · 🟡 partly done · ❌ set up but failing · ⬜ not yet · ➖ doesn't apply

| Block | Steps |
| --- | --- |
| ✏️ Draft | ⬜ Pitch deck · ⬜ README · ⬜ Design mockup · ⬜ i18n · ⬜ Features · ⬜ Offline · ⬜ Hosted database · ⬜ Store deployment |
| 🧭 Drive | Understand: ⬜ Market analysis · ⬜ Product review · ⬜ Technical review<br>Plan: ⬜ Business plan · ⬜ Launch plan · ⬜ Financial forecast · ⬜ Pitch deck |
| 📚 Docs | Project: ⬜ README · ⬜ Setup · ⬜ Architecture · ⬜ Linear · ⬜ License<br>Legal: ⬜ Legal notice · ⬜ Privacy policy · ⬜ Terms · ⬜ Cookie policy |
| 🎨 Design | Foundations: ⬜ User flow · ⬜ Mockups · ⬜ Tokens · ⬜ Theming · ⬜ Design system<br>Screens: ⬜ Responsive · ⬜ Empty states · ⬜ Animations · ⬜ Store visuals |
| 🌍 Diversity | Languages: ⬜ i18n · ⬜ Local formats · ⬜ RTL<br>People: ⬜ A11y · ⬜ Large text · ⬜ Reduced motion<br>Devices: ⬜ Compatibility · ⬜ Low connection |
| 🛠️ Develop | Code: ⬜ Lint & types · ⬜ Features · ⬜ Scheduled · ⬜ Debug<br>Tests: ⬜ Unit · ⬜ Integration · ⬜ E2E · ⬜ Coverage<br>Upkeep: ⬜ Security · ⬜ Updates |
| ✨ Differentiate | Extras: ⬜ AI features · ⬜ Offline · ⬜ Shortcuts<br>Speed: ⬜ Refactoring · ⬜ Performance · ⬜ Lite version<br>Audience: ⬜ SEO · ⬜ Newsletter |
| 🗄️ Database | Structure: ⬜ Schema · ⬜ Migrations · ⬜ Database rules · ⬜ Seeds<br>Live data: ⬜ Hosted · ⬜ Populate · ⬜ Backups · ⬜ Export & delete |
| 🚀 Deploy | Release: ⬜ Build · ⬜ CI · ⬜ Hosting · ⬜ Domain · ⬜ Stores<br>Operations: ⬜ Monitoring · ⬜ Status · ⬜ Rollback · ⬜ Maintenance · ⬜ Feedback |

_Updated on (date)._
```
