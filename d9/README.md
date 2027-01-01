# The D9 system

D9 is how I follow a project from the first idea to the store: **nine blocks that all start with D**. The first one, Draft, is the substance of the project. The eight others go into detail, in 81 steps.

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
| 🧭 **Drive** | Is it worth building, and how? | 9 | Pitch deck |
| 📚 **Docs** | Can someone else understand it? | 11 | README |
| 🎨 **Design** | What does it look and feel like? | 10 | Design mockup |
| 🌍 **Diversity** | Who could be left out? | 10 | i18n |
| 🛠️ **Develop** | Does it work, and keep working? | 11 | Features |
| ✨ **Differentiate** | Why choose this one? | 10 | Offline |
| 🗄️ **Database** | Is the data sound and safe? | 9 | Hosted database |
| 🚀 **Deploy** | Can people use it today? | 11 | Store deployment |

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
- **Overall** is the average of all the steps together, not the average of the blocks: a block with eleven steps weighs more than a block with nine.
- **Draft** has its own percentage. It is not added to Overall, because its steps are already counted in their blocks.
- **A group of small projects** can share one row: the average of all its projects.

## How to use it

1. **Start with Draft.** Its eight steps are enough to show an idea, build it and put it in people's hands.
2. **Then go block by block.** The order is a guide: several blocks can move at the same time.
3. **Write ➖ when a step doesn't apply.** A website needs no store, and a game may need no database.
4. **Mark what can be checked.** A mark comes from the code, a document, a test or the live site, never from memory.
5. **Date the status** each time it is updated.

## Every step, block by block

Each step is split into tickets: 309 in all. A step is ✅ when every ticket that applies to the project is ticked, and 🟡 when only some are. They are folded under each step: click on the number of tickets to open them. To tick them for a project, copy the [list of tickets](tickets.md) into an issue, on GitHub or in Linear: the boxes can be clicked there.

### 🧭 Drive

Steer the project with its business and technical documents.

**Understand**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. Market analysis</b></td>
<td valign="top">Who needs it and who else is there: market size, trends, customer groups, competitors, rules to follow</td>
<td valign="top">The main customers and competitors are named, with sources.
<details><summary>5 tickets</summary>

- [ ] Describe the main groups of customers
- [ ] List the main competitors, with what they offer
- [ ] Estimate the size of the market
- [ ] List the rules to follow
- [ ] Give the source of each number

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Product review</b></td>
<td valign="top">What to build first: users and their needs, what works, gaps, measures of success</td>
<td valign="top">The next things to build are listed in order of priority.
<details><summary>4 tickets</summary>

- [ ] Describe the users and what they need
- [ ] List what works and what is missing
- [ ] Sort the next things to build by priority
- [ ] Choose how success is measured

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Technical review</b></td>
<td valign="top">How it is built and what to fix: architecture, data, API, security, tests, speed</td>
<td valign="top">It is written, with its UML and other diagrams.
<details><summary>4 tickets</summary>

- [ ] Describe the architecture, the data and the API
- [ ] Draw the UML and other diagrams
- [ ] Review the security, the tests and the speed
- [ ] List what to fix, in order

</details></td>
</tr>
</table>

**Validate**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>4. Name check</b></td>
<td valign="top">The name is free: domain, stores and trademarks</td>
<td valign="top">The domain is taken, and the name has been searched in the stores and the trademark registers; a domain alone counts as partial.
<details><summary>4 tickets</summary>

- [ ] Search the name on the web and in the stores
- [ ] Search the trademark registers of the countries targeted
- [ ] Reserve the domain and the main accounts
- [ ] Write down what was found

</details></td>
</tr>
<tr>
<td valign="top"><b>5. User tests</b></td>
<td valign="top">Real people who try it</td>
<td valign="top">Five people outside the project have tried it, and what they said is written down.
<details><summary>4 tickets</summary>

- [ ] Choose five people who look like the future users
- [ ] Watch them try it without helping
- [ ] Write down what they said and where they got stuck
- [ ] Change what blocked them

</details></td>
</tr>
</table>

**Plan**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Business plan</b></td>
<td valign="top">How the project earns money: problem, offer, prices, costs, team, funding</td>
<td valign="top">Prices, costs and next steps are written down.
<details><summary>5 tickets</summary>

- [ ] Describe the problem and the offer
- [ ] Set the prices
- [ ] List the costs
- [ ] Describe the team and the funding
- [ ] Write the next steps

</details></td>
</tr>
<tr>
<td valign="top"><b>7. Launch plan</b></td>
<td valign="top">When it opens and where the first users come from: channels, messages, budget</td>
<td valign="top">There is a date, and a channel for the first users.
<details><summary>4 tickets</summary>

- [ ] Set a date
- [ ] Choose the channel for the first users
- [ ] Write the messages
- [ ] Set a budget

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Financial forecast</b></td>
<td valign="top">The next three years: sales, costs, cash and break-even</td>
<td valign="top">It has a careful case and a hopeful case.
<details><summary>4 tickets</summary>

- [ ] Forecast three years of sales and costs
- [ ] Follow the cash month by month for the first year
- [ ] Find the break-even point
- [ ] Make a careful case and a hopeful case

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Pitch deck</b> ✏️</td>
<td valign="top">The project in a few slides</td>
<td valign="top">It is ready to show to a partner or an investor.
<details><summary>4 tickets</summary>

- [ ] Tell the problem, the solution and the market
- [ ] Show the product
- [ ] Give the numbers and what is asked for
- [ ] Try it on someone who doesn't know the project

</details></td>
</tr>
</table>

### 📚 Docs

Explain the project, what is planned and what has changed.

**Project**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. README</b> ✏️</td>
<td valign="top">What the project is</td>
<td valign="top">A newcomer understands it in a minute.
<details><summary>4 tickets</summary>

- [ ] Say what the project is in the first lines
- [ ] Show a picture or a link to see it
- [ ] Link to the setup and the other documents
- [ ] Check that a newcomer understands it in a minute

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Setup</b></td>
<td valign="top">How to run it locally</td>
<td valign="top">Someone else can start it by following the steps.
<details><summary>4 tickets</summary>

- [ ] List the tools and versions needed
- [ ] List every setting in an example file, without secrets
- [ ] Give the commands to start it
- [ ] Have someone else follow them

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Architecture</b></td>
<td valign="top">How the code is organised</td>
<td valign="top">The folders and main parts are described.
<details><summary>3 tickets</summary>

- [ ] Describe the folders and the main parts
- [ ] Show how they talk to each other
- [ ] Say where to add something new

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Decisions</b></td>
<td valign="top">Why it is built this way</td>
<td valign="top">The important choices are written with their reasons; a few of them count as partial.
<details><summary>4 tickets</summary>

- [ ] List the choices that would be hard to change
- [ ] Write why each one was made
- [ ] Write what was refused, and why
- [ ] Add a line for each new choice

</details></td>
</tr>
<tr>
<td valign="top"><b>5. Linear</b></td>
<td valign="top">Backlog and changelog together</td>
<td valign="top">Both exist and are up to date; only one counts as partial.
<details><summary>3 tickets</summary>

- [ ] Write the backlog, sorted by priority
- [ ] Write the changelog
- [ ] Bring both up to date after each release

</details></td>
</tr>
<tr>
<td valign="top"><b>6. License</b></td>
<td valign="top">What others may do with the code</td>
<td valign="top">A licence file says it.
<details><summary>3 tickets</summary>

- [ ] Choose the licence
- [ ] Add the licence file
- [ ] Check the licences of the packages and pictures used

</details></td>
</tr>
</table>

**Users and legal**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>7. User help</b></td>
<td valign="top">Answers for the people who use it</td>
<td valign="top">The common questions have an answer on the site or in the app.
<details><summary>4 tickets</summary>

- [ ] List the questions people ask most
- [ ] Answer each one in a few lines
- [ ] Link the answers from the screens where people get stuck
- [ ] Update them when a screen changes

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Legal notice</b></td>
<td valign="top">Who publishes the project and who hosts it</td>
<td valign="top">The publisher and the host are named, with their contact details.
<details><summary>4 tickets</summary>

- [ ] Name the publisher, with contact details
- [ ] Name the host, with contact details
- [ ] Add the registration number, when there is one
- [ ] Link the page from every page

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Privacy policy</b></td>
<td valign="top">Which personal data is collected, why and for how long</td>
<td valign="top">It matches what the project really collects; a project that collects nothing gets ➖.
<details><summary>5 tickets</summary>

- [ ] List the personal data collected
- [ ] Say why, for how long and who receives it
- [ ] Say how to see, correct or erase it
- [ ] Compare the text with what the code really does
- [ ] Link the page from every page

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Terms</b></td>
<td valign="top">Rules for using it, and for buying</td>
<td valign="top">They cover accounts, payments and cancelling, when the project has them.
<details><summary>4 tickets</summary>

- [ ] Write the rules for using the project
- [ ] Cover accounts and how to close them
- [ ] Cover payments, cancelling and refunds, if there are any
- [ ] Show the date of the last change

</details></td>
</tr>
<tr>
<td valign="top"><b>11. Cookie policy</b></td>
<td valign="top">Cookies and other trackers</td>
<td valign="top">Each one is listed with its purpose, and refusing the optional ones is as easy as accepting; no cookies gets ➖.
<details><summary>4 tickets</summary>

- [ ] List each cookie and tracker, with its purpose
- [ ] Ask before using the optional ones
- [ ] Make refusing as easy as accepting
- [ ] Let people change their choice at any time

</details></td>
</tr>
</table>

### 🎨 Design

Decide how it looks and feels, before and while it is built.

**Foundations**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. User flow</b></td>
<td valign="top">The path from the first screen to the goal</td>
<td valign="top">It is drawn, with each screen and each choice.
<details><summary>3 tickets</summary>

- [ ] Draw the path from the first screen to the goal
- [ ] Show each choice and each way back
- [ ] Mark where people could give up

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Mockups</b> ✏️</td>
<td valign="top">Figma or wireframes</td>
<td valign="top">The main screens are drawn.
<details><summary>4 tickets</summary>

- [ ] Draw the main screens
- [ ] Draw them for phone and desktop
- [ ] Use realistic content
- [ ] Have them approved before the code starts

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Tokens</b></td>
<td valign="top">Colours, type, spacing</td>
<td valign="top">They are defined in one place and used everywhere.
<details><summary>4 tickets</summary>

- [ ] Define the colours
- [ ] Define the type sizes and the fonts
- [ ] Define the spacing and the corners
- [ ] Use them everywhere, with no value written by hand

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Theming</b></td>
<td valign="top">Light and dark modes</td>
<td valign="top">Both modes are readable on every page.
<details><summary>4 tickets</summary>

- [ ] Make the light mode
- [ ] Make the dark mode
- [ ] Check the contrast in both
- [ ] Follow the setting of the device

</details></td>
</tr>
<tr>
<td valign="top"><b>5. Design system</b></td>
<td valign="top">Tokens, components and rules together</td>
<td valign="top">It is documented in one place; pieces without documentation count as partial.
<details><summary>4 tickets</summary>

- [ ] List the components and when to use each
- [ ] Show each one in all its states
- [ ] Write the rules that go with them
- [ ] Keep everything in one documented place

</details></td>
</tr>
</table>

**Screens**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Responsive</b></td>
<td valign="top">Phone to desktop</td>
<td valign="top">The main pages are checked on every screen size it targets.
<details><summary>4 tickets</summary>

- [ ] Check the main pages on a phone
- [ ] Check them on a tablet
- [ ] Check them on a desktop
- [ ] Make sure nothing scrolls sideways

</details></td>
</tr>
<tr>
<td valign="top"><b>7. Navigation</b></td>
<td valign="top">Menus, links and ways back</td>
<td valign="top">People always see where they are and can go back from every screen; only one of the two counts as partial.
<details><summary>4 tickets</summary>

- [ ] Put the main places in one menu
- [ ] Show which page is open
- [ ] Give every screen a way back
- [ ] Reach any page in three taps or less

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Empty states</b></td>
<td valign="top">Empty, loading and error screens</td>
<td valign="top">Each main screen has the three; some of them count as partial.
<details><summary>4 tickets</summary>

- [ ] Design the empty screens, with what to do next
- [ ] Design the loading screens
- [ ] Design the error screens, with a way out
- [ ] Add a page for addresses that don't exist

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Animations</b></td>
<td valign="top">Motion and transitions</td>
<td valign="top">The main actions and page changes are animated.
<details><summary>4 tickets</summary>

- [ ] Animate the main actions
- [ ] Animate the changes of page
- [ ] Keep them short and smooth
- [ ] Use the same timing everywhere

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Store visuals</b></td>
<td valign="top">Icon, sharing image, store screenshots</td>
<td valign="top">They are ready for each place where the project is shown; the icon alone counts as partial.
<details><summary>4 tickets</summary>

- [ ] Make the icon in every size
- [ ] Make the sharing image
- [ ] Make the store screenshots, if there is a store
- [ ] Check how a shared link looks

</details></td>
</tr>
</table>

### 🌍 Diversity

Open the project to everyone, whatever their abilities or language.

**Languages**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. i18n</b> ✏️</td>
<td valign="top">Several languages</td>
<td valign="top">At least two languages are complete.
<details><summary>4 tickets</summary>

- [ ] Move every text into translation files
- [ ] Complete a second language
- [ ] Let the user choose the language
- [ ] Translate the emails and error messages too

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Local formats</b></td>
<td valign="top">Dates, numbers and prices</td>
<td valign="top">They follow the language of the visitor.
<details><summary>3 tickets</summary>

- [ ] Show dates the local way
- [ ] Show numbers and prices the local way
- [ ] Use the right time zone

</details></td>
</tr>
<tr>
<td valign="top"><b>3. RTL</b></td>
<td valign="top">Right-to-left languages, such as Arabic</td>
<td valign="top">The whole layout mirrors correctly.
<details><summary>3 tickets</summary>

- [ ] Mirror the layout
- [ ] Mirror the icons that show a direction
- [ ] Check the main pages in Arabic

</details></td>
</tr>
</table>

**People**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>4. A11y</b></td>
<td valign="top">Accessibility</td>
<td valign="top">Keyboard, screen reader and contrast are checked.
<details><summary>5 tickets</summary>

- [ ] Do everything with the keyboard alone
- [ ] Try the main journey with a screen reader
- [ ] Check the contrast of texts and buttons
- [ ] Describe the pictures and name the fields
- [ ] Run an automatic check with no serious error

</details></td>
</tr>
<tr>
<td valign="top"><b>5. Large text</b></td>
<td valign="top">Readable when the text is twice as big</td>
<td valign="top">The text follows the size set on the device, and nothing overflows or is cut.
<details><summary>3 tickets</summary>

- [ ] Follow the text size set on the device
- [ ] Check the main pages with text twice as big
- [ ] Fix what overflows or is cut

</details></td>
</tr>
<tr>
<td valign="top"><b>6. Easy to tap</b></td>
<td valign="top">Buttons big enough for every finger</td>
<td valign="top">Buttons and links are at least 44 pixels high and wide on a phone; 24 pixels, or enough space around them, counts as partial.
<details><summary>4 tickets</summary>

- [ ] Measure the buttons and links on a phone
- [ ] Make them at least 44 pixels
- [ ] Leave space between two of them
- [ ] Put the main actions within reach of the thumb

</details></td>
</tr>
<tr>
<td valign="top"><b>7. Reduced motion</b></td>
<td valign="top">Fewer animations for people who ask for it</td>
<td valign="top">Animations follow the system setting.
<details><summary>3 tickets</summary>

- [ ] Read the setting of the device
- [ ] Remove or shorten the animations when it is on
- [ ] Keep every piece of information visible without motion

</details></td>
</tr>
</table>

**Devices**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>8. Compatibility</b></td>
<td valign="top">Earlier versions of iOS, Android, macOS, Windows and the browsers</td>
<td valign="top">The oldest supported version of each is written down and has been tested; a minimum without a test, or a test on recent versions only, counts as partial.
<details><summary>4 tickets</summary>

- [ ] Write the oldest versions of iOS, Android, macOS and Windows supported
- [ ] Write the oldest browsers supported
- [ ] Test the main journey on each of them
- [ ] Show a clear message on versions that are too old

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Orientation</b></td>
<td valign="top">Phone held upright or on its side</td>
<td valign="top">The main pages work both ways, on the site and in the app; one of the two counts as partial.
<details><summary>3 tickets</summary>

- [ ] Check the main pages with the phone on its side
- [ ] Keep what was typed when it turns
- [ ] Don't lock one direction without a reason

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Low connection</b></td>
<td valign="top">Usable on a slow network</td>
<td valign="top">The main content shows in about 2.5 seconds on a simulated slow 4G, or works on the device.
<details><summary>4 tickets</summary>

- [ ] Measure the main pages on a simulated slow 4G
- [ ] Show the main content in about 2.5 seconds
- [ ] Load pictures only when they are needed
- [ ] Let people try again when the network drops

</details></td>
</tr>
</table>

### 🛠️ Develop

Write the code, then make it reliable.

**Code**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. Lint &amp; types</b></td>
<td valign="top">Linter, formatter, type checks</td>
<td valign="top">They run without errors.
<details><summary>4 tickets</summary>

- [ ] Set up the linter and the formatter
- [ ] Turn on the type checks
- [ ] Fix every error
- [ ] Run them on each change

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Features</b> ✏️</td>
<td valign="top">Everything planned is built</td>
<td valign="top">Every planned feature of this version works.
<details><summary>4 tickets</summary>

- [ ] List the features of this version
- [ ] Build each one
- [ ] Try each one like a user
- [ ] Remove or hide what is not finished

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Scheduled</b></td>
<td valign="top">Syncs and jobs that run by themselves: daily jobs, refreshed data, payments, reminders</td>
<td valign="top">Each one is listed with how often it runs, and runs without anyone starting it; part of them counts as partial.
<details><summary>4 tickets</summary>

- [ ] List the syncs and jobs, with how often they run
- [ ] Make each one run by itself
- [ ] Make it safe to run twice
- [ ] Send an alert when one fails

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Debug</b></td>
<td valign="top">Logging, error handling, debug tools</td>
<td valign="top">Errors are caught, logged and easy to trace.
<details><summary>4 tickets</summary>

- [ ] Catch the errors
- [ ] Write useful logs, without personal data
- [ ] Show the user a clear message
- [ ] Trace an error back to its cause

</details></td>
</tr>
</table>

**Tests**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>5. Unit</b></td>
<td valign="top">Unit tests</td>
<td valign="top">The main rules are tested one by one.
<details><summary>3 tickets</summary>

- [ ] List the main rules of the project
- [ ] Test each one alone
- [ ] Test the limits and the wrong values

</details></td>
</tr>
<tr>
<td valign="top"><b>6. Integration</b></td>
<td valign="top">Tests across modules, API or database</td>
<td valign="top">The parts are tested together.
<details><summary>3 tickets</summary>

- [ ] Test the API with the database
- [ ] Test sign-in and access rights
- [ ] Test the outside services, with a stand-in

</details></td>
</tr>
<tr>
<td valign="top"><b>7. E2E</b></td>
<td valign="top">End-to-end tests in a browser or device</td>
<td valign="top">The main journey is tested like a real user.
<details><summary>3 tickets</summary>

- [ ] Test the main journey from start to end
- [ ] Run it on a phone size and a desktop size
- [ ] Run it on each change

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Coverage</b></td>
<td valign="top">Coverage threshold</td>
<td valign="top">A minimum is set, and a change that goes below it is refused.
<details><summary>3 tickets</summary>

- [ ] Measure what the tests cover
- [ ] Set a minimum
- [ ] Refuse a change that goes below it

</details></td>
</tr>
</table>

**Upkeep**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>9. Clean install</b></td>
<td valign="top">Starts from nothing, with the same versions</td>
<td valign="top">A fresh copy installs and builds without an error; locked versions that nobody has tried from an empty folder count as partial.
<details><summary>4 tickets</summary>

- [ ] Lock the versions of the tools and the packages
- [ ] Install everything with one command
- [ ] Build it from an empty folder
- [ ] Repeat it on another computer

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Security</b></td>
<td valign="top">Secrets, dependencies and access</td>
<td valign="top">All three are checked and no serious problem is left.
<details><summary>5 tickets</summary>

- [ ] Check that no secret is in the code or its history
- [ ] Scan the packages and fix the serious problems
- [ ] Check each access on the server
- [ ] Limit repeated attempts
- [ ] Write how to report a problem

</details></td>
</tr>
<tr>
<td valign="top"><b>11. Updates</b></td>
<td valign="top">Packages kept recent</td>
<td valign="top">No package is more than one major version behind; a few late ones count as partial.
<details><summary>4 tickets</summary>

- [ ] List the packages that are late
- [ ] Update them one group at a time
- [ ] Get automatic update requests
- [ ] Keep every package within one major version

</details></td>
</tr>
</table>

### ✨ Differentiate

Go further than a project that simply works.

**Extras**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. AI features</b></td>
<td valign="top">AI that helps the user</td>
<td valign="top">One AI feature is useful in the main journey.
<details><summary>5 tickets</summary>

- [ ] Choose one place where AI really helps
- [ ] Build it into the main journey
- [ ] Limit its use and its cost
- [ ] Say clearly that it is AI
- [ ] Plan what happens when it fails

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Offline</b> ✏️</td>
<td valign="top">Works without a connection</td>
<td valign="top">The main part still works with the network off.
<details><summary>4 tickets</summary>

- [ ] Open the app with the network off
- [ ] Keep the main part working
- [ ] Save changes and send them later
- [ ] Say clearly that the app is offline

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Shortcuts</b></td>
<td valign="top">Keyboard or home screen shortcuts</td>
<td valign="top">The most frequent actions have one, and the user can find the list.
<details><summary>4 tickets</summary>

- [ ] Choose the most frequent actions
- [ ] Give each one a shortcut
- [ ] Show the list of shortcuts
- [ ] Check that none clashes with the system

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Undo</b></td>
<td valign="top">Take back a mistake</td>
<td valign="top">What is deleted or changed by mistake can be brought back; a question before deleting counts as partial, and nothing to lose gets ➖.
<details><summary>4 tickets</summary>

- [ ] List the actions that lose something
- [ ] Ask before the ones that can't be taken back
- [ ] Offer Undo after the others
- [ ] Keep what was deleted for a while

</details></td>
</tr>
</table>

**Speed**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>5. Refactoring</b></td>
<td valign="top">Clean-up passes on the code</td>
<td valign="top">No large clean-up is left to do.
<details><summary>4 tickets</summary>

- [ ] Remove the code that is no longer used
- [ ] Merge what is written twice
- [ ] Split the files that are too long
- [ ] Check that the tests still pass

</details></td>
</tr>
<tr>
<td valign="top"><b>6. Performance</b></td>
<td valign="top">Loads fast, even on a phone</td>
<td valign="top">Lighthouse gives 90 or more on mobile; 50 to 89 counts as partial.
<details><summary>4 tickets</summary>

- [ ] Measure the main pages with Lighthouse on mobile
- [ ] Reach 90 or more
- [ ] Make the pictures and fonts lighter
- [ ] Measure again after each release

</details></td>
</tr>
<tr>
<td valign="top"><b>7. Lite version</b></td>
<td valign="top">A lighter mode for slow phones and networks</td>
<td valign="top">The user can choose it, or it starts by itself.
<details><summary>3 tickets</summary>

- [ ] Choose what the lighter version leaves out
- [ ] Start it by itself on slow phones and networks
- [ ] Let the user switch it on or off

</details></td>
</tr>
</table>

**Audience**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>8. SEO</b></td>
<td valign="top">Title, description and other search basics</td>
<td valign="top">Each public page has its own, with a sitemap and a sharing image.
<details><summary>4 tickets</summary>

- [ ] Write a title and a description for each public page
- [ ] Add the sitemap
- [ ] Add the sharing image
- [ ] Check that search engines can read the pages

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Sharing</b></td>
<td valign="top">Show a page or a result to a friend</td>
<td valign="top">A user can share in one tap, and the link opens on the right page; a link to copy, or only a part of the project, counts as partial.
<details><summary>4 tickets</summary>

- [ ] Choose what is worth sharing
- [ ] Add a share button that opens the one of the device
- [ ] Open the shared link on the right page
- [ ] Check it without being signed in

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Newsletter</b></td>
<td valign="top">News by email for those who want it</td>
<td valign="top">People can subscribe and unsubscribe, and one issue has been sent.
<details><summary>4 tickets</summary>

- [ ] Let people subscribe, with a confirmation
- [ ] Put an unsubscribe link in each email
- [ ] Keep the list in the database
- [ ] Send a first issue

</details></td>
</tr>
</table>

### 🗄️ Database

Model, change and protect the data.

**Structure**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. Schema</b></td>
<td valign="top">Data model</td>
<td valign="top">Tables and their relations are defined in the code.
<details><summary>3 tickets</summary>

- [ ] List the data to keep
- [ ] Define the tables and their relations in the code
- [ ] Set the required fields and the limits

</details></td>
</tr>
<tr>
<td valign="top"><b>2. Migrations</b></td>
<td valign="top">Versioned changes</td>
<td valign="top">Every change to the schema is a file in the repository.
<details><summary>3 tickets</summary>

- [ ] Write each change as a file
- [ ] Run them automatically when deploying
- [ ] Try them on a copy first

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Database rules</b></td>
<td valign="top">Roles, RLS, auth checks</td>
<td valign="top">The server checks who can read and write each table.
<details><summary>3 tickets</summary>

- [ ] Say who can read and write each table
- [ ] Check it on the server
- [ ] Test that another user is refused

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Fast queries</b></td>
<td valign="top">No slow search, even with a lot of data</td>
<td valign="top">The frequent searches have been measured with a lot of data, and none is slow; indexes alone count as partial.
<details><summary>4 tickets</summary>

- [ ] List the frequent searches
- [ ] Add the indexes they need
- [ ] Fill a test database with a lot of data
- [ ] Measure them and fix the slow ones

</details></td>
</tr>
<tr>
<td valign="top"><b>5. Seeds</b></td>
<td valign="top">Demo or starter data</td>
<td valign="top">One command fills an empty database.
<details><summary>4 tickets</summary>

- [ ] Write realistic demo data
- [ ] Fill an empty database with one command
- [ ] Make it safe to run twice
- [ ] Never run it on real data

</details></td>
</tr>
</table>

**Live data**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Hosted</b> ✏️</td>
<td valign="top">Managed database online</td>
<td valign="top">The live project uses it.
<details><summary>4 tickets</summary>

- [ ] Create the online database
- [ ] Connect the live project to it
- [ ] Keep a separate one for tests
- [ ] Choose a region close to the users

</details></td>
</tr>
<tr>
<td valign="top"><b>7. Populate</b></td>
<td valign="top">Real content</td>
<td valign="top">It holds real content, not only demo data.
<details><summary>3 tickets</summary>

- [ ] Import the real content
- [ ] Check it on the live pages
- [ ] Remove the demo data

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Backups</b></td>
<td valign="top">Automatic copies of the data</td>
<td valign="top">A backup has really been restored once; automatic copies alone count as partial.
<details><summary>4 tickets</summary>

- [ ] Turn on automatic copies
- [ ] Keep them long enough
- [ ] Restore one for real
- [ ] Write the steps to follow

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Export &amp; delete</b></td>
<td valign="top">Users can take or erase their data</td>
<td valign="top">Both work from the account; only one counts as partial.
<details><summary>4 tickets</summary>

- [ ] Let users download their data
- [ ] Let users delete their account from the app
- [ ] Erase the data everywhere, files included
- [ ] Confirm it by email

</details></td>
</tr>
</table>

### 🚀 Deploy

Ship it and keep it running.

**Release**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. Build</b></td>
<td valign="top">Production build</td>
<td valign="top">It succeeds with one command.
<details><summary>3 tickets</summary>

- [ ] Build with one command
- [ ] Fix every error
- [ ] Check the size of what is sent to the user

</details></td>
</tr>
<tr>
<td valign="top"><b>2. CI</b></td>
<td valign="top">Tests run on every push</td>
<td valign="top">It is set up and passing.
<details><summary>3 tickets</summary>

- [ ] Run the checks and tests on every push
- [ ] Refuse a change when one fails
- [ ] Keep it under ten minutes

</details></td>
</tr>
<tr>
<td valign="top"><b>3. Hosting</b></td>
<td valign="top">Live online</td>
<td valign="top">Anyone can open it.
<details><summary>3 tickets</summary>

- [ ] Put the project online
- [ ] Serve it over HTTPS
- [ ] Get a preview for each change

</details></td>
</tr>
<tr>
<td valign="top"><b>4. Spending limit</b></td>
<td valign="top">No surprise on the bill</td>
<td valign="top">Each paid service has a limit and an alert; a project that only uses free plans gets ➖.
<details><summary>3 tickets</summary>

- [ ] List the services and what each costs per month
- [ ] Set a limit and an alert on each
- [ ] Look at the bill each month

</details></td>
</tr>
<tr>
<td valign="top"><b>5. Domain</b></td>
<td valign="top">Custom domain</td>
<td valign="top">The project has its own address.
<details><summary>4 tickets</summary>

- [ ] Buy the domain
- [ ] Connect it to the project
- [ ] Redirect the other addresses
- [ ] Turn on automatic renewal

</details></td>
</tr>
<tr>
<td valign="top"><b>6. Stores</b> ✏️</td>
<td valign="top">App Store or Play Store</td>
<td valign="top">It can be installed from the store.
<details><summary>5 tickets</summary>

- [ ] Create the store pages
- [ ] Fill in the privacy answers
- [ ] Test with TestFlight or a closed test
- [ ] Pass the review
- [ ] Publish the app

</details></td>
</tr>
</table>

**Operations**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>7. Monitoring</b></td>
<td valign="top">Errors and alerts</td>
<td valign="top">A failure in production sends an alert.
<details><summary>4 tickets</summary>

- [ ] Collect the errors of the live project
- [ ] Send an alert for the serious ones
- [ ] Leave personal data out
- [ ] Cause an error to test it

</details></td>
</tr>
<tr>
<td valign="top"><b>8. Status</b></td>
<td valign="top">Know when the site is down</td>
<td valign="top">An alert arrives within minutes; a health address alone counts as partial.
<details><summary>4 tickets</summary>

- [ ] Add a health address that also checks the database
- [ ] Check it every few minutes
- [ ] Send an alert when it stops answering
- [ ] Try it once

</details></td>
</tr>
<tr>
<td valign="top"><b>9. Rollback</b></td>
<td valign="top">Back to the previous version</td>
<td valign="top">It takes minutes and has been tried; possible but never tried counts as partial.
<details><summary>4 tickets</summary>

- [ ] Write the steps
- [ ] Go back to a previous version for real
- [ ] Check that the database still fits
- [ ] Do it in a few minutes

</details></td>
</tr>
<tr>
<td valign="top"><b>10. Maintenance</b></td>
<td valign="top">A clear page during planned work</td>
<td valign="top">It can be switched on in minutes, and says when the project is back.
<details><summary>4 tickets</summary>

- [ ] Write the maintenance page
- [ ] Switch it on and off in minutes
- [ ] Say when the project will be back
- [ ] Try it once

</details></td>
</tr>
<tr>
<td valign="top"><b>11. Feedback</b></td>
<td valign="top">Users can write from inside the project</td>
<td valign="top">The message really reaches someone.
<details><summary>4 tickets</summary>

- [ ] Add a way to write from inside the project
- [ ] Make sure the message reaches someone
- [ ] Confirm to the user that it was sent
- [ ] Limit spam

</details></td>
</tr>
</table>

✏️ marks the step that is also in Draft.

## Template to copy

For one project. Replace each ⬜ as the project moves forward.

```markdown
## D9 status

✅ done · 🟡 partly done · ❌ set up but failing · ⬜ not yet · ➖ doesn't apply

| Block | Steps |
| --- | --- |
| ✏️ Draft | ⬜ Pitch deck · ⬜ README · ⬜ Design mockup · ⬜ i18n · ⬜ Features · ⬜ Offline · ⬜ Hosted database · ⬜ Store deployment |
| 🧭 Drive | Understand: ⬜ Market analysis · ⬜ Product review · ⬜ Technical review<br>Validate: ⬜ Name check · ⬜ User tests<br>Plan: ⬜ Business plan · ⬜ Launch plan · ⬜ Financial forecast · ⬜ Pitch deck |
| 📚 Docs | Project: ⬜ README · ⬜ Setup · ⬜ Architecture · ⬜ Decisions · ⬜ Linear · ⬜ License<br>Users and legal: ⬜ User help · ⬜ Legal notice · ⬜ Privacy policy · ⬜ Terms · ⬜ Cookie policy |
| 🎨 Design | Foundations: ⬜ User flow · ⬜ Mockups · ⬜ Tokens · ⬜ Theming · ⬜ Design system<br>Screens: ⬜ Responsive · ⬜ Navigation · ⬜ Empty states · ⬜ Animations · ⬜ Store visuals |
| 🌍 Diversity | Languages: ⬜ i18n · ⬜ Local formats · ⬜ RTL<br>People: ⬜ A11y · ⬜ Large text · ⬜ Easy to tap · ⬜ Reduced motion<br>Devices: ⬜ Compatibility · ⬜ Orientation · ⬜ Low connection |
| 🛠️ Develop | Code: ⬜ Lint & types · ⬜ Features · ⬜ Scheduled · ⬜ Debug<br>Tests: ⬜ Unit · ⬜ Integration · ⬜ E2E · ⬜ Coverage<br>Upkeep: ⬜ Clean install · ⬜ Security · ⬜ Updates |
| ✨ Differentiate | Extras: ⬜ AI features · ⬜ Offline · ⬜ Shortcuts · ⬜ Undo<br>Speed: ⬜ Refactoring · ⬜ Performance · ⬜ Lite version<br>Audience: ⬜ SEO · ⬜ Sharing · ⬜ Newsletter |
| 🗄️ Database | Structure: ⬜ Schema · ⬜ Migrations · ⬜ Database rules · ⬜ Fast queries · ⬜ Seeds<br>Live data: ⬜ Hosted · ⬜ Populate · ⬜ Backups · ⬜ Export & delete |
| 🚀 Deploy | Release: ⬜ Build · ⬜ CI · ⬜ Hosting · ⬜ Spending limit · ⬜ Domain · ⬜ Stores<br>Operations: ⬜ Monitoring · ⬜ Status · ⬜ Rollback · ⬜ Maintenance · ⬜ Feedback |

_Updated on (date)._
```
