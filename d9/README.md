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

Each step is split into tickets: 264 in all. A step is ✅ when every ticket that applies to the project is ticked, and 🟡 when only some are. To tick them for a project, copy the [list of tickets](tickets.md) into a GitHub issue: the boxes can be clicked there.

### 🧭 Drive

Steer the project with its business and technical documents.

**Understand**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>1. Market analysis</b></td>
<td valign="top">Who needs it and who else is there: market size, trends, customer groups, competitors, rules to follow</td>
<td valign="top">

The main customers and competitors are named, with sources.

- [ ] Describe the main groups of customers
- [ ] List the main competitors, with what they offer
- [ ] Estimate the size of the market
- [ ] List the rules to follow
- [ ] Give the source of each number

</td>
</tr>
<tr>
<td valign="top"><b>2. Product review</b></td>
<td valign="top">What to build first: users and their needs, what works, gaps, measures of success</td>
<td valign="top">

The next things to build are listed in order of priority.

- [ ] Describe the users and what they need
- [ ] List what works and what is missing
- [ ] Sort the next things to build by priority
- [ ] Choose how success is measured

</td>
</tr>
<tr>
<td valign="top"><b>3. Technical review</b></td>
<td valign="top">How it is built and what to fix: architecture, data, API, security, tests, speed</td>
<td valign="top">

It is written, with its UML and other diagrams.

- [ ] Describe the architecture, the data and the API
- [ ] Draw the UML and other diagrams
- [ ] Review the security, the tests and the speed
- [ ] List what to fix, in order

</td>
</tr>
</table>

**Plan**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>4. Business plan</b></td>
<td valign="top">How the project earns money: problem, offer, prices, costs, team, funding</td>
<td valign="top">

Prices, costs and next steps are written down.

- [ ] Describe the problem and the offer
- [ ] Set the prices
- [ ] List the costs
- [ ] Describe the team and the funding
- [ ] Write the next steps

</td>
</tr>
<tr>
<td valign="top"><b>5. Launch plan</b></td>
<td valign="top">When it opens and where the first users come from: channels, messages, budget</td>
<td valign="top">

There is a date, and a channel for the first users.

- [ ] Set a date
- [ ] Choose the channel for the first users
- [ ] Write the messages
- [ ] Set a budget

</td>
</tr>
<tr>
<td valign="top"><b>6. Financial forecast</b></td>
<td valign="top">The next three years: sales, costs, cash and break-even</td>
<td valign="top">

It has a careful case and a hopeful case.

- [ ] Forecast three years of sales and costs
- [ ] Follow the cash month by month for the first year
- [ ] Find the break-even point
- [ ] Make a careful case and a hopeful case

</td>
</tr>
<tr>
<td valign="top"><b>7. Pitch deck</b> ✏️</td>
<td valign="top">The project in a few slides</td>
<td valign="top">

It is ready to show to a partner or an investor.

- [ ] Tell the problem, the solution and the market
- [ ] Show the product
- [ ] Give the numbers and what is asked for
- [ ] Try it on someone who doesn't know the project

</td>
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
<td valign="top">

A newcomer understands it in a minute.

- [ ] Say what the project is in the first lines
- [ ] Show a picture or a link to see it
- [ ] Link to the setup and the other documents
- [ ] Check that a newcomer understands it in a minute

</td>
</tr>
<tr>
<td valign="top"><b>2. Setup</b></td>
<td valign="top">How to run it locally</td>
<td valign="top">

Someone else can start it by following the steps.

- [ ] List the tools and versions needed
- [ ] List every setting in an example file, without secrets
- [ ] Give the commands to start it
- [ ] Try the steps on a clean copy

</td>
</tr>
<tr>
<td valign="top"><b>3. Architecture</b></td>
<td valign="top">How the code is organised</td>
<td valign="top">

The folders and main parts are described.

- [ ] Describe the folders and the main parts
- [ ] Show how they talk to each other
- [ ] Explain the important choices

</td>
</tr>
<tr>
<td valign="top"><b>4. Linear</b></td>
<td valign="top">Backlog and changelog together</td>
<td valign="top">

Both exist and are up to date; only one counts as partial.

- [ ] Write the backlog, sorted by priority
- [ ] Write the changelog
- [ ] Bring both up to date after each release

</td>
</tr>
<tr>
<td valign="top"><b>5. License</b></td>
<td valign="top">What others may do with the code</td>
<td valign="top">

A licence file says it.

- [ ] Choose the licence
- [ ] Add the licence file
- [ ] Check the licences of the packages and pictures used

</td>
</tr>
</table>

**Legal**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Legal notice</b></td>
<td valign="top">Who publishes the project and who hosts it</td>
<td valign="top">

The publisher and the host are named, with their contact details.

- [ ] Name the publisher, with contact details
- [ ] Name the host, with contact details
- [ ] Add the registration number, when there is one
- [ ] Link the page from every page

</td>
</tr>
<tr>
<td valign="top"><b>7. Privacy policy</b></td>
<td valign="top">Which personal data is collected, why and for how long</td>
<td valign="top">

It matches what the project really collects; a project that collects nothing gets ➖.

- [ ] List the personal data collected
- [ ] Say why, for how long and who receives it
- [ ] Say how to see, correct or erase it
- [ ] Compare the text with what the code really does
- [ ] Link the page from every page

</td>
</tr>
<tr>
<td valign="top"><b>8. Terms</b></td>
<td valign="top">Rules for using it, and for buying</td>
<td valign="top">

They cover accounts, payments and cancelling, when the project has them.

- [ ] Write the rules for using the project
- [ ] Cover accounts and how to close them
- [ ] Cover payments, cancelling and refunds, if there are any
- [ ] Show the date of the last change

</td>
</tr>
<tr>
<td valign="top"><b>9. Cookie policy</b></td>
<td valign="top">Cookies and other trackers</td>
<td valign="top">

Each one is listed with its purpose, and refusing the optional ones is as easy as accepting; no cookies gets ➖.

- [ ] List each cookie and tracker, with its purpose
- [ ] Ask before using the optional ones
- [ ] Make refusing as easy as accepting
- [ ] Let people change their choice at any time

</td>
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
<td valign="top">

It is drawn, with each screen and each choice.

- [ ] Draw the path from the first screen to the goal
- [ ] Show each choice and each way back
- [ ] Mark where people could give up

</td>
</tr>
<tr>
<td valign="top"><b>2. Mockups</b> ✏️</td>
<td valign="top">Figma or wireframes</td>
<td valign="top">

The main screens are drawn.

- [ ] Draw the main screens
- [ ] Draw them for phone and desktop
- [ ] Use realistic content
- [ ] Have them approved before the code starts

</td>
</tr>
<tr>
<td valign="top"><b>3. Tokens</b></td>
<td valign="top">Colours, type, spacing</td>
<td valign="top">

They are defined in one place and used everywhere.

- [ ] Define the colours
- [ ] Define the type sizes and the fonts
- [ ] Define the spacing and the corners
- [ ] Use them everywhere, with no value written by hand

</td>
</tr>
<tr>
<td valign="top"><b>4. Theming</b></td>
<td valign="top">Light and dark modes</td>
<td valign="top">

Both modes are readable on every page.

- [ ] Make the light mode
- [ ] Make the dark mode
- [ ] Check the contrast in both
- [ ] Follow the setting of the device

</td>
</tr>
<tr>
<td valign="top"><b>5. Design system</b></td>
<td valign="top">Tokens, components and rules together</td>
<td valign="top">

It is documented in one place; pieces without documentation count as partial.

- [ ] List the components and when to use each
- [ ] Show each one in all its states
- [ ] Write the rules that go with them
- [ ] Keep everything in one documented place

</td>
</tr>
</table>

**Screens**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Responsive</b></td>
<td valign="top">Phone to desktop</td>
<td valign="top">

The main pages are checked on every screen size it targets.

- [ ] Check the main pages on a phone
- [ ] Check them on a tablet
- [ ] Check them on a desktop
- [ ] Make sure nothing scrolls sideways

</td>
</tr>
<tr>
<td valign="top"><b>7. Empty states</b></td>
<td valign="top">Empty, loading and error screens</td>
<td valign="top">

Each main screen has the three; some of them count as partial.

- [ ] Design the empty screens, with what to do next
- [ ] Design the loading screens
- [ ] Design the error screens, with a way out
- [ ] Add a page for addresses that don't exist

</td>
</tr>
<tr>
<td valign="top"><b>8. Animations</b></td>
<td valign="top">Motion and transitions</td>
<td valign="top">

The main actions and page changes are animated.

- [ ] Animate the main actions
- [ ] Animate the changes of page
- [ ] Keep them short and smooth
- [ ] Use the same timing everywhere

</td>
</tr>
<tr>
<td valign="top"><b>9. Store visuals</b></td>
<td valign="top">Icon, sharing image, store screenshots</td>
<td valign="top">

They are ready for each place where the project is shown; the icon alone counts as partial.

- [ ] Make the icon in every size
- [ ] Make the sharing image
- [ ] Make the store screenshots, if there is a store
- [ ] Check how a shared link looks

</td>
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
<td valign="top">

At least two languages are complete.

- [ ] Move every text into translation files
- [ ] Complete a second language
- [ ] Let the user choose the language
- [ ] Translate the emails and error messages too

</td>
</tr>
<tr>
<td valign="top"><b>2. Local formats</b></td>
<td valign="top">Dates, numbers and prices</td>
<td valign="top">

They follow the language of the visitor.

- [ ] Show dates the local way
- [ ] Show numbers and prices the local way
- [ ] Use the right time zone

</td>
</tr>
<tr>
<td valign="top"><b>3. RTL</b></td>
<td valign="top">Right-to-left languages, such as Arabic</td>
<td valign="top">

The whole layout mirrors correctly.

- [ ] Mirror the layout
- [ ] Mirror the icons that show a direction
- [ ] Check the main pages in Arabic

</td>
</tr>
</table>

**People**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>4. A11y</b></td>
<td valign="top">Accessibility</td>
<td valign="top">

Keyboard, screen reader and contrast are checked.

- [ ] Do everything with the keyboard alone
- [ ] Try the main journey with a screen reader
- [ ] Check the contrast of texts and buttons
- [ ] Describe the pictures and name the fields
- [ ] Run an automatic check with no serious error

</td>
</tr>
<tr>
<td valign="top"><b>5. Large text</b></td>
<td valign="top">Readable when the text is twice as big</td>
<td valign="top">

The text follows the size set on the device, and nothing overflows or is cut.

- [ ] Follow the text size set on the device
- [ ] Check the main pages with text twice as big
- [ ] Fix what overflows or is cut

</td>
</tr>
<tr>
<td valign="top"><b>6. Reduced motion</b></td>
<td valign="top">Fewer animations for people who ask for it</td>
<td valign="top">

Animations follow the system setting.

- [ ] Read the setting of the device
- [ ] Remove or shorten the animations when it is on
- [ ] Keep every piece of information visible without motion

</td>
</tr>
</table>

**Devices**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>7. Compatibility</b></td>
<td valign="top">Earlier versions of iOS, Android, macOS, Windows and the browsers</td>
<td valign="top">

The oldest supported version of each is written down and has been tested; a minimum without a test, or a test on recent versions only, counts as partial.

- [ ] Write the oldest versions of iOS, Android, macOS and Windows supported
- [ ] Write the oldest browsers supported
- [ ] Test the main journey on each of them
- [ ] Show a clear message on versions that are too old

</td>
</tr>
<tr>
<td valign="top"><b>8. Low connection</b></td>
<td valign="top">Usable on a slow network</td>
<td valign="top">

The main content shows in about 2.5 seconds on a simulated slow 4G, or works on the device.

- [ ] Measure the main pages on a simulated slow 4G
- [ ] Show the main content in about 2.5 seconds
- [ ] Load pictures only when they are needed
- [ ] Let people try again when the network drops

</td>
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
<td valign="top">

They run without errors.

- [ ] Set up the linter and the formatter
- [ ] Turn on the type checks
- [ ] Fix every error
- [ ] Run them on each change

</td>
</tr>
<tr>
<td valign="top"><b>2. Features</b> ✏️</td>
<td valign="top">Everything planned is built</td>
<td valign="top">

Every planned feature of this version works.

- [ ] List the features of this version
- [ ] Build each one
- [ ] Try each one like a user
- [ ] Remove or hide what is not finished

</td>
</tr>
<tr>
<td valign="top"><b>3. Scheduled</b></td>
<td valign="top">Syncs and jobs that run by themselves: daily jobs, refreshed data, payments, reminders</td>
<td valign="top">

Each one is listed with how often it runs, and runs without anyone starting it; part of them counts as partial.

- [ ] List the syncs and jobs, with how often they run
- [ ] Make each one run by itself
- [ ] Make it safe to run twice
- [ ] Send an alert when one fails

</td>
</tr>
<tr>
<td valign="top"><b>4. Debug</b></td>
<td valign="top">Logging, error handling, debug tools</td>
<td valign="top">

Errors are caught, logged and easy to trace.

- [ ] Catch the errors
- [ ] Write useful logs, without personal data
- [ ] Show the user a clear message
- [ ] Trace an error back to its cause

</td>
</tr>
</table>

**Tests**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>5. Unit</b></td>
<td valign="top">Unit tests</td>
<td valign="top">

The main rules are tested one by one.

- [ ] List the main rules of the project
- [ ] Test each one alone
- [ ] Test the limits and the wrong values

</td>
</tr>
<tr>
<td valign="top"><b>6. Integration</b></td>
<td valign="top">Tests across modules, API or database</td>
<td valign="top">

The parts are tested together.

- [ ] Test the API with the database
- [ ] Test sign-in and access rights
- [ ] Test the outside services, with a stand-in

</td>
</tr>
<tr>
<td valign="top"><b>7. E2E</b></td>
<td valign="top">End-to-end tests in a browser or device</td>
<td valign="top">

The main journey is tested like a real user.

- [ ] Test the main journey from start to end
- [ ] Run it on a phone size and a desktop size
- [ ] Run it on each change

</td>
</tr>
<tr>
<td valign="top"><b>8. Coverage</b></td>
<td valign="top">Coverage threshold</td>
<td valign="top">

A minimum is set, and a change that goes below it is refused.

- [ ] Measure what the tests cover
- [ ] Set a minimum
- [ ] Refuse a change that goes below it

</td>
</tr>
</table>

**Upkeep**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>9. Security</b></td>
<td valign="top">Secrets, dependencies and access</td>
<td valign="top">

All three are checked and no serious problem is left.

- [ ] Check that no secret is in the code or its history
- [ ] Scan the packages and fix the serious problems
- [ ] Check each access on the server
- [ ] Limit repeated attempts
- [ ] Write how to report a problem

</td>
</tr>
<tr>
<td valign="top"><b>10. Updates</b></td>
<td valign="top">Packages kept recent</td>
<td valign="top">

No package is more than one major version behind; a few late ones count as partial.

- [ ] List the packages that are late
- [ ] Update them one group at a time
- [ ] Get automatic update requests
- [ ] Keep every package within one major version

</td>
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
<td valign="top">

One AI feature is useful in the main journey.

- [ ] Choose one place where AI really helps
- [ ] Build it into the main journey
- [ ] Limit its use and its cost
- [ ] Say clearly that it is AI
- [ ] Plan what happens when it fails

</td>
</tr>
<tr>
<td valign="top"><b>2. Offline</b> ✏️</td>
<td valign="top">Works without a connection</td>
<td valign="top">

The main part still works with the network off.

- [ ] Open the app with the network off
- [ ] Keep the main part working
- [ ] Save changes and send them later
- [ ] Say clearly that the app is offline

</td>
</tr>
<tr>
<td valign="top"><b>3. Shortcuts</b></td>
<td valign="top">Keyboard or home screen shortcuts</td>
<td valign="top">

The most frequent actions have one, and the user can find the list.

- [ ] Choose the most frequent actions
- [ ] Give each one a shortcut
- [ ] Show the list of shortcuts
- [ ] Check that none clashes with the system

</td>
</tr>
</table>

**Speed**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>4. Refactoring</b></td>
<td valign="top">Clean-up passes on the code</td>
<td valign="top">

No large clean-up is left to do.

- [ ] Remove the code that is no longer used
- [ ] Merge what is written twice
- [ ] Split the files that are too long
- [ ] Check that the tests still pass

</td>
</tr>
<tr>
<td valign="top"><b>5. Performance</b></td>
<td valign="top">Loads fast, even on a phone</td>
<td valign="top">

Lighthouse gives 90 or more on mobile; 50 to 89 counts as partial.

- [ ] Measure the main pages with Lighthouse on mobile
- [ ] Reach 90 or more
- [ ] Make the pictures and fonts lighter
- [ ] Measure again after each release

</td>
</tr>
<tr>
<td valign="top"><b>6. Lite version</b></td>
<td valign="top">A lighter mode for slow phones and networks</td>
<td valign="top">

The user can choose it, or it starts by itself.

- [ ] Choose what the lighter version leaves out
- [ ] Start it by itself on slow phones and networks
- [ ] Let the user switch it on or off

</td>
</tr>
</table>

**Audience**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>7. SEO</b></td>
<td valign="top">Title, description and other search basics</td>
<td valign="top">

Each public page has its own, with a sitemap and a sharing image.

- [ ] Write a title and a description for each public page
- [ ] Add the sitemap
- [ ] Add the sharing image
- [ ] Check that search engines can read the pages

</td>
</tr>
<tr>
<td valign="top"><b>8. Newsletter</b></td>
<td valign="top">News by email for those who want it</td>
<td valign="top">

People can subscribe and unsubscribe, and one issue has been sent.

- [ ] Let people subscribe, with a confirmation
- [ ] Put an unsubscribe link in each email
- [ ] Keep the list in the database
- [ ] Send a first issue

</td>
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
<td valign="top">

Tables and their relations are defined in the code.

- [ ] List the data to keep
- [ ] Define the tables and their relations in the code
- [ ] Set the required fields and the limits
- [ ] Add indexes for the frequent searches

</td>
</tr>
<tr>
<td valign="top"><b>2. Migrations</b></td>
<td valign="top">Versioned changes</td>
<td valign="top">

Every change to the schema is a file in the repository.

- [ ] Write each change as a file
- [ ] Run them automatically when deploying
- [ ] Try them on a copy first

</td>
</tr>
<tr>
<td valign="top"><b>3. Database rules</b></td>
<td valign="top">Roles, RLS, auth checks</td>
<td valign="top">

The server checks who can read and write each table.

- [ ] Say who can read and write each table
- [ ] Check it on the server
- [ ] Test that another user is refused

</td>
</tr>
<tr>
<td valign="top"><b>4. Seeds</b></td>
<td valign="top">Demo or starter data</td>
<td valign="top">

One command fills an empty database.

- [ ] Write realistic demo data
- [ ] Fill an empty database with one command
- [ ] Make it safe to run twice
- [ ] Never run it on real data

</td>
</tr>
</table>

**Live data**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>5. Hosted</b> ✏️</td>
<td valign="top">Managed database online</td>
<td valign="top">

The live project uses it.

- [ ] Create the online database
- [ ] Connect the live project to it
- [ ] Keep a separate one for tests
- [ ] Choose a region close to the users

</td>
</tr>
<tr>
<td valign="top"><b>6. Populate</b></td>
<td valign="top">Real content</td>
<td valign="top">

It holds real content, not only demo data.

- [ ] Import the real content
- [ ] Check it on the live pages
- [ ] Remove the demo data

</td>
</tr>
<tr>
<td valign="top"><b>7. Backups</b></td>
<td valign="top">Automatic copies of the data</td>
<td valign="top">

A backup has really been restored once; automatic copies alone count as partial.

- [ ] Turn on automatic copies
- [ ] Keep them long enough
- [ ] Restore one for real
- [ ] Write the steps to follow

</td>
</tr>
<tr>
<td valign="top"><b>8. Export &amp; delete</b></td>
<td valign="top">Users can take or erase their data</td>
<td valign="top">

Both work from the account; only one counts as partial.

- [ ] Let users download their data
- [ ] Let users delete their account from the app
- [ ] Erase the data everywhere, files included
- [ ] Confirm it by email

</td>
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
<td valign="top">

It succeeds with one command.

- [ ] Build with one command
- [ ] Fix every error
- [ ] Check the size of what is sent to the user

</td>
</tr>
<tr>
<td valign="top"><b>2. CI</b></td>
<td valign="top">Tests run on every push</td>
<td valign="top">

It is set up and passing.

- [ ] Run the checks and tests on every push
- [ ] Refuse a change when one fails
- [ ] Keep it under ten minutes

</td>
</tr>
<tr>
<td valign="top"><b>3. Hosting</b></td>
<td valign="top">Live online</td>
<td valign="top">

Anyone can open it.

- [ ] Put the project online
- [ ] Serve it over HTTPS
- [ ] Get a preview for each change

</td>
</tr>
<tr>
<td valign="top"><b>4. Domain</b></td>
<td valign="top">Custom domain</td>
<td valign="top">

The project has its own address.

- [ ] Buy the domain
- [ ] Connect it to the project
- [ ] Redirect the other addresses
- [ ] Turn on automatic renewal

</td>
</tr>
<tr>
<td valign="top"><b>5. Stores</b> ✏️</td>
<td valign="top">App Store or Play Store</td>
<td valign="top">

It can be installed from the store.

- [ ] Create the store pages
- [ ] Fill in the privacy answers
- [ ] Test with TestFlight or a closed test
- [ ] Pass the review
- [ ] Publish the app

</td>
</tr>
</table>

**Operations**

<table>
<tr><th align="left">Step</th><th align="left">What it covers</th><th align="left">Done when</th></tr>
<tr>
<td valign="top"><b>6. Monitoring</b></td>
<td valign="top">Errors and alerts</td>
<td valign="top">

A failure in production sends an alert.

- [ ] Collect the errors of the live project
- [ ] Send an alert for the serious ones
- [ ] Leave personal data out
- [ ] Cause an error to test it

</td>
</tr>
<tr>
<td valign="top"><b>7. Status</b></td>
<td valign="top">Know when the site is down</td>
<td valign="top">

An alert arrives within minutes; a health address alone counts as partial.

- [ ] Add a health address that also checks the database
- [ ] Check it every few minutes
- [ ] Send an alert when it stops answering
- [ ] Try it once

</td>
</tr>
<tr>
<td valign="top"><b>8. Rollback</b></td>
<td valign="top">Back to the previous version</td>
<td valign="top">

It takes minutes and has been tried; possible but never tried counts as partial.

- [ ] Write the steps
- [ ] Go back to a previous version for real
- [ ] Check that the database still fits
- [ ] Do it in a few minutes

</td>
</tr>
<tr>
<td valign="top"><b>9. Maintenance</b></td>
<td valign="top">A clear page during planned work</td>
<td valign="top">

It can be switched on in minutes, and says when the project is back.

- [ ] Write the maintenance page
- [ ] Switch it on and off in minutes
- [ ] Say when the project will be back
- [ ] Try it once

</td>
</tr>
<tr>
<td valign="top"><b>10. Feedback</b></td>
<td valign="top">Users can write from inside the project</td>
<td valign="top">

The message really reaches someone.

- [ ] Add a way to write from inside the project
- [ ] Make sure the message reaches someone
- [ ] Confirm to the user that it was sent
- [ ] Limit spam

</td>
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
