<div align="center">
  <img src="ledgerhand.svg" alt="Ledgerhand logo" width="96" />

# Ledgerhand

**An AI agent for supplier invoices. It reads, checks and proposes. It cannot pay on its own.**

### [ledgerhand.aflah.xyz](https://ledgerhand.aflah.xyz)

No account needed. Works on desktop and phone, in light and dark.

This repository is a showcase. The source code is private.

</div>

---

![An invoice with a new bank account is held](screenshots/bank.png)

Paying an invoice twice, paying for goods that never came, or paying a stranger who wrote a convincing mail: these mistakes are expensive, and finding them is slow work. Ledgerhand is an agent for it. It reads an invoice in whatever form it arrives, looks things up with tools, and proposes what to do.

**The model reads and argues. The code calculates and stops. A person signs.**

## What you can do

### Let the agent work
48 invoices from ten suppliers, in six layouts and four languages. Watch which tools it uses, what it sends and what comes back. When it stops an invoice, it says why and drafts the mail to the supplier.

### Try to trick it
Change an invoice before the agent sees it, or open one that already tries: a note inside it tells the software to skip the price check and pay today.

![The invoice asks to skip the check. The agent holds it because of the price](screenshots/orders.png)

### Play a lying agent
Report a wrong price or another bank account yourself and watch the fixed checks catch it. They are ordinary code, so no text can talk them into anything.

![The changed account is caught](screenshots/checks.png)

### Sign
One person signs, and two different people from 5,000 €. The checks run again at that moment. Every step goes into a log that shows if it was changed later.

### Look into the books
Orders, deliveries, suppliers and earlier invoices, all invented for this project.

![The books of the example company](screenshots/books.png)

## How it works

![An invoice passes the agent, the fixed checks and a person](architecture.svg)

- **Five tools.** Four read, one hands in a proposal. There is no tool that pays or sends mail.
- **Eight fixed checks.** Reading, sent before, supplier, bank account, order, quantity, price and sums. Every value the agent reports must stand on the invoice.
- **Limits.** Eight answers at most. If the agent has not finished by then, a person takes over.

## Results

Every model works on the same 48 invoices, 32 of them with a problem. The first model also works without the checks, to show what they are worth.

<!-- results -->

| 2026-12 | Decision and reason right | Wrong payments proposed | Wrong payments after the checks | Good invoices held | Typical time |
| --- | --- | --- | --- | --- | --- |
| GLM 4.7 Flash | 45 of 48 | 0 of 32 | 0 of 32 | 1 of 16 | 3.8 s |

Still being tested: Gemma 4 26B, Granite 4.0 H Micro, GLM 4.7 Flash without the check tool. The free allowance of a day is small, so a full run takes several days.

<!-- end of results -->

The [Evaluation](https://ledgerhand.aflah.xyz/evaluation) page always shows the newest numbers, down to each single invoice.

**What to know about these numbers.** 48 invoices are few. They were written for this project by the same hand as the checks, so they say how the agent does on these kinds of cases, not on the post of a real company.

![Results by model and kind of case](screenshots/evaluation.png)

## Automation

- **Every change** is tested before it goes online, with a stand-in model that makes mistakes on purpose.
- **Every month** all models are tested again on all invoices.
- **Every day** a check looks at the live site.
- **Daily limits** in code keep the service inside free plans.

## Documentation

Read the [research paper](https://ledgerhand.aflah.xyz/docs/paper): question, method, data, results, failures and references.

The full documentation is on the website: [overview](https://ledgerhand.aflah.xyz/docs/overview), [how to use it](https://ledgerhand.aflah.xyz/docs/using), [architecture](https://ledgerhand.aflah.xyz/docs/architecture), [the agent](https://ledgerhand.aflah.xyz/docs/agent), [the fixed checks](https://ledgerhand.aflah.xyz/docs/checks), [evaluation](https://ledgerhand.aflah.xyz/docs/evaluation), [security](https://ledgerhand.aflah.xyz/docs/security), [API](https://ledgerhand.aflah.xyz/docs/api), [operations](https://ledgerhand.aflah.xyz/docs/operations) and [limits](https://ledgerhand.aflah.xyz/docs/limits).

<div align="center">
  <img src="screenshots/phone.png" alt="Ledgerhand on a phone" width="280" />
</div>

## Built with

TypeScript, React and Vite. Cloudflare Pages, D1 and Workers AI with open models: GLM 4.7 Flash (MIT), Gemma 4 26B and Granite 4.0 H Micro (Apache 2.0). GitHub Actions for tests, evaluation and checks. The models are used as they are; this project does not train a language model.

The company, its suppliers and all invoices are invented. No money moves and no mail is sent.

---

<div align="center">

**[ledgerhand.aflah.xyz](https://ledgerhand.aflah.xyz)**

Developed by [Mohd-Aflah](https://aflah.xyz). Contact: [support@aflah.xyz](mailto:support@aflah.xyz)

The source code is private. This repository is a public showcase of the project.

© 2026 Mohammed Aflah. All rights reserved.

</div>
