# 🌱 Seedling Journey

**Every stage of your journey, in one gentle place.**

Seedling Journey is a free, privacy-friendly web app for people who are tracking their periods, trying to conceive, going through IVF or expecting a baby, and for the partners, friends and family supporting them. It brings cycle tracking, fertility and IVF guidance, week-by-week pregnancy help and questions for your doctor into one place, so you don't have to juggle a dozen apps.

> Seedling Journey shares general health information. It is not medical advice. Always follow your own care team's advice, and get urgent care for warning signs.

🌐 **Live site:** [seedlingjourney.net]((http://seedlingjourney.net/) ---

## Why we built this

Seedling Journey was started by a mom-to-be, Kiranmai Mandali, while preparing for her first baby. So much of that season felt overwhelming, and much of it was never talked about openly. That included what each trimester can look like, which warning signs matter, what to eat and avoid, how to track cycles and understand IVF costs, and how a partner can really help.

Along the way, she and her husband pieced it all together with many different apps and tools: one for cycle tracking, one for fertility, one for week-by-week pregnancy, AI for lab results and registry lists, and alerts for marketplace deals on baby gear.

**Seedling Journey brings all of that into one place.** The long-term hope is a community where people trying to conceive, going through fertility treatment, expecting or newly parenting can help and teach each other, and easily connect with doctors and trusted resources.

> "We used so many different apps and tools. I wanted one place, and a community, to put our minds at ease." Kiranmai Mandali, Founder

---

## Features

The app has four stages. Pick yours from the tabs at the top.

### Period tracking
- A **cycle ring** showing your period, fertile window, likely ovulation day and today
- One-tap **daily log** for flow, cramps, mood, energy and more
- **Period history** with your average cycle length and the next three predicted periods
- Plain-language guide to the **four phases** of your cycle
- **When to get care:** signs worth a visit, and signs that need care right away

### Trying to conceive
- Your **best days to try** this cycle, with peak days marked
- A **preconception checklist** (folic acid, checkups, vaccines, habits)
- Food and habit tips for trying
- **When to ask for fertility help** by age (under 35, 35 to 39, 40 and over)
- When to take a pregnancy test, and early warning signs that need urgent care

### IVF journey
- A visual **9-step route** from first consultation to results. Tap your step to see what happens, how it can feel and what to ask.
- A **daily medicine and injection checklist**, plus injection tips
- A **two-week wait countdown** from your transfer date
- Clear **warning signs** (including signs your ovaries have over-responded to the medicines)

### Pregnancy
- **Week by week from 4 to 42:** a fruit-size picture, the baby's length and weight, days to go and your trimester
- What's happening with the baby and your body, plus a **to-do list for this week**
- **Urgent warning signs**, based on the CDC's urgent maternal warning signs
- **Common symptoms** by trimester: what helps and when to call
- **What to prepare and when:** scans, tests, vaccines, classes, car seat
- **What to buy**, marked "Before birth", "Can wait" or "Skip"
- **Hospital bag** checklist
- **Find a doula or nanny:** types of help, typical costs, insurance coverage (Medicaid, private plans, HSA/FSA, dependent care FSA) and interview questions
- **What to eat and what to avoid**

### Across every stage
- **My questions:** add suggested questions or write your own, then copy the list for your next appointment
- **Partner and support** ideas for every stage
- Works on **phones, tablets and laptops**, in light and dark mode

---

## Privacy

- **No account, no sign-up and no server.** Everything you enter (dates, logs, checklists, questions) is saved only in your own browser using `localStorage`.
- Nothing is sent anywhere. Clearing your browser data removes your entries.
- We suggest leaving out names and private lab results.

---

## Getting started

Seedling Journey is a single, self-contained HTML file. It needs no build step and no dependencies.

**Run it locally**

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Safari, Firefox or Edge).

**Deploy it**

Upload `index.html` to any static host, such as GitHub Pages, Netlify or Vercel.

For GitHub Pages: go to **Settings → Pages**, choose your main branch and the root folder, and save. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Project structure

```
Seedling Journey/
├── index.html   # The whole app: HTML, CSS and JavaScript in one file
└── README.md
```

Inside `index.html`:

| Part | What it holds |
|------|---------------|
| `<style>` | All styles, including the colour palette (CSS variables in `:root`), light and dark mode, and phone layouts |
| Static HTML | Header, welcome banner, "Our story", FAQ and footer |
| `<script>` | App logic and content. Health content lives in plain arrays near the top (for example `WEEKS`, `SYMPTOMS`, `IVF`, `SHOP`, `EAT`, `AVOID`, `HELPERS`, `COVER`, `ASK`), so it's easy to edit without touching the layout code |

**Renaming the app:** change `const BRAND = 'Seedling Journey';` at the top of the script. Every place the name appears updates automatically.

**Built with:** plain HTML, CSS and JavaScript, plus [Fraunces](https://fonts.google.com/specimen/Fraunces) and [Nunito Sans](https://fonts.google.com/specimen/Nunito+Sans) from Google Fonts. There are no frameworks.

---

## Roadmap

- [ ] **Parent community:** real questions about family, fertility care and what to buy
- [ ] **Connect with care:** easy access to doctors and specialists for chats and second opinions
- [ ] **Gear finds:** affordable strollers, cribs and baby gear shared by parents nearby
- [ ] **Postpartum stage:** recovery, feeding and emotional well-being in the first months
- [ ] Optional sync across devices

---

## Health content and sources

The guidance is written in plain language and draws on public resources from:

- [CDC Hear Her: urgent maternal warning signs](https://www.cdc.gov/hearher/maternal-warning-signs/index.html)
- [ACOG patient resources](https://www.acog.org/womens-health)
- [NHS pregnancy guide](https://www.nhs.uk/pregnancy/)
- [ReproductiveFacts.org (ASRM)](https://www.reproductivefacts.org/)

Sizes, timings and costs are typical ranges and vary from person to person and place to place. Insurance coverage changes often, so always confirm with your plan. **Before any public launch, the health content should be reviewed by a licensed clinician.**

**In an emergency, call 911 (US) or your local emergency number.**
US support lines: Postpartum Support International, 1-800-944-4773 · 988 Suicide & Crisis Lifeline, call or text 988.

---

## FAQ

**Who is Seedling Journey for?**
Anyone tracking their periods, trying to conceive, going through IVF, expecting or in the early weeks of parenthood, plus the people supporting them.

**Is this medical advice?**
No. It helps you understand what might happen and prepare questions. Always follow your care team's advice.

**Can my partner use it too?**
Yes. Every stage includes simple ways for a partner or friend to help.

**Can I really get a free breast pump?**
Many US health plans cover one. Ask your insurer about coverage and approved suppliers.

---

## Contributing

Ideas, bug reports and content corrections are welcome. Please open an issue or a pull request. For changes to health content, please include a trusted source.

## License

All rights reserved © Seedling Journey. To make it open source, add a license such as MIT here.

---

<p align="center"><b>Seedling Journey</b> · Growing families, together. 🌱</p>
