[README-terminology-trainer.md](https://github.com/user-attachments/files/30715082/README-terminology-trainer.md)
# Helpdesk Terminology Trainer

A single-file study and exam app for learning core IT helpdesk vocabulary — built as a home-lab project alongside a ticketing system simulation to practice for entry-level IT support roles.

## Live demo

https://ogleh232.github.io/helpdesk-terminology-trainer/

## Why this project

Helpdesk and IT support interviews expect familiarity with everyday terminology — tickets, SLAs, Active Directory, networking basics, and common security terms. This app is a self-testing tool to build and check that vocabulary before walking into an interview or a first day on the job.

## Features

**Study mode**
- All 35 questions in random order, one at a time
- Immediate feedback after each answer, with a short explanation
- No time limit — meant for actually learning the material

**Exam mode**
- 20 random questions, 12-minute timer
- No feedback until the end
- Final score, percentage, and a full review of every question — including what you answered, the correct answer, and an explanation for anything missed

**Glossary**
- All 36 terms and definitions in one searchable, alphabetical reference list
- No quiz — just a quick lookup or read-through

## Topics covered

- Ticketing concepts: tickets, SLAs, incidents vs. requests, escalation, support tiers
- Active Directory: domain controllers, OUs, GPOs
- Networking: DNS, DHCP, VPN, RDP, IP addresses, MAC addresses, latency, bandwidth
- Security: phishing, malware, MFA, firewalls, patches
- Everyday troubleshooting: BSODs, safe mode, print spoolers, slow computers, root cause analysis

## How to use it

1. Open the [live demo](https://ogleh232.github.io/helpdesk-terminology-trainer/)
2. Choose **Study mode** to learn at your own pace, **Exam mode** to test yourself under time pressure, or **Glossary** to browse definitions
3. In exam mode, review your missed questions at the end before retaking it

## Tech details

- Single HTML file — no build tools, frameworks, or server required
- Vanilla HTML, CSS, and JavaScript
- No data is saved between sessions; each run is a fresh session

## Possible next steps

- Track score history across attempts to measure improvement over time
- Group the glossary by category (Active Directory / Networking / Security)
- Add more advanced questions for intermediate/Tier 2 topics
- Add a "flashcard" mode for quick spaced-repetition review

## Related project

Pairs with the [Helpdesk Ticket Tracker](https://github.com/ogleh232/helpdesk-ticket-tracker) — a companion app simulating a real ticket queue, also built for helpdesk role practice.

## License

Personal / educational project — free to use or adapt.
