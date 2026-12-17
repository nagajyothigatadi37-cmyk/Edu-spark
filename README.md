# Edu-spark
# Why School Matters

A free, open-source 20-minute classroom session that helps any teacher show students why education is worth their effort. It runs in a browser, needs no login, and can be hosted free on GitHub Pages.

## Problem statement

Many students attend school without knowing why it matters to their own lives. They hear "study hard" from adults but rarely see a clear link between today's lessons and tomorrow's choices. Over time this causes low motivation, irregular attendance and, in the worst cases, dropping out.

Teachers know this is a problem but usually have no ready-made, low-cost way to address it. Existing motivational content is generic, needs internet video, or depends on a guest speaker.

**Core problem:** there is no simple, reusable, teacher-led tool that connects a student's own goals to what they learn at school.

**Who is affected**
- Students (ages 6-18) who cannot see the purpose of schooling.
- Teachers who lack time and material to run a "why education" conversation.
- Schools and NGOs that track attendance and retention but have no low-cost intervention.

**Goal:** every teacher can run a structured, interactive "why education matters" session in 20 minutes with only a screen and a browser.

## Solution

A static web app (`index.html`, no build step) with four parts:

| Tab | What it does |
|---|---|
| Lesson plan | 20-minute timer with five highlighted steps and a hook question per age group |
| Two paths | Compares career income if a student stops at one level vs. continues. Teachers edit the numbers to match local data |
| My goal | Student picks a dream job and sees which subjects build it, then writes one action for the week |
| Class poll | Show-of-hands poll on motivation and barriers; results shown as bars |

**Design choices**
- Works offline once loaded, runs on any phone, tablet or projector.
- No student data is collected or stored.
- Income figures are illustrative placeholders. Replace them with local data before use.

## Business model

The core tool stays free and open source so every teacher can use it. Revenue comes from the organisations around teachers.

| Block | Description |
|---|---|
| Customer segments | Teachers (free users), school chains and private schools, NGOs and CSR programmes, state education departments |
| Value proposition | A ready-to-run motivation session that costs nothing to start, saves prep time, and gives measurable engagement data to schools and funders |
| Channels | GitHub, teacher communities and WhatsApp groups, teacher-training workshops, NGO partners |
| Revenue streams | 1) **School plan**: paid tier with class dashboards, multi-class poll history and reports. 2) **Sponsored pilots**: CSR or NGO funding to localise content for a district. 3) **Training workshops**: paid teacher-training sessions. 4) **Local content packs**: regional language and career packs for institutions |
| Key activities | Maintain the open-source core, localise content, train teachers, collect feedback |
| Key resources | Open-source community, teacher advisors, local career and income data |
| Key partners | NGOs, school associations, local universities, government education bodies |
| Cost structure | Developer time, translation, teacher-training travel, hosting for the paid dashboard |
| Impact metrics | Teachers using it, sessions run, student reflections completed, attendance change in pilot schools |

**Why this works:** teachers adopt it for free, which builds trust and reach. Institutions that want reporting and scale pay for it.

## Run it

Open `index.html` in any browser. Nothing to install.

## Publish on GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: Why School Matters"
git branch -M main
git remote add origin https://github.com/<your-username>/why-school-matters.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**. After a minute the site is live at `https://<your-username>.github.io/why-school-matters/`. Share that link with teachers.

## Contribute

- Edit the `jobs`, `levels` and `polls` lists at the top of the script in `index.html` to localise careers, income and questions.
- Translate the text into your language and open a pull request.
- Report problems or ideas under **Issues**.

## Roadmap

1. v1: this session tool (done).
2. v1.1: language switcher and printable student worksheet.
3. v1.2: local career and income data packs by state.
4. v2: optional school dashboard (paid tier) with anonymous class-level results.

## Licence

MIT. Add a `LICENSE` file when you create the repository (GitHub offers one in the new-repo form).
