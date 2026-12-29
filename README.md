# 3almoftah · على المفتاح

A free, non-profit web app that guides people in Egypt through finishing and furnishing a flat, step by step.

This repository presents the product and its design. The source code is in a private repository. The pictures use a made-up flat and sample goods. The app is online at [3almoftah.com](https://3almoftah.com) since 29/12/2026, with accounts, and still growing.

## Pictures

[![The home page: every room of the house opens a section](images/home.webp)](https://3almoftah.com)

| The flat with its furniture, drawn to scale | Corner sofas, drawn with their sizes |
|:-:|:-:|
| ![Floor plan of a sample flat with the chosen furniture in it](images/plan.webp) | ![Four kinds of corner sofa with their sizes](images/corner.webp) |
| **What is chosen, room by room** | **In English: what is the flat missing?** |
| ![The rooms with the chosen goods in them](images/flat.webp) | ![Cards with drawings of furniture](images/needs-en.webp) |
| **A picture of a plan becomes a flat** | |
| ![Rooms found on an uploaded sample plan](images/upload.webp) | |

**On the phone**

<p>
<img src="images/ph-home.webp" width="30%" alt="Home page on a phone">
<img src="images/ph-corner.webp" width="30%" alt="Kinds of corner sofa on a phone">
<img src="images/ph-plan.webp" width="30%" alt="Floor plan with furniture on a phone">
</p>

## What It Does

- Starts from the state of the flat (bare brick, plastered, finished, or finished and missing furniture and appliances) and shows only the steps it still needs.
- Draws the flat to scale from the lengths the user types, or from an uploaded picture or PDF of its plan: the site suggests the rooms, the user corrects them and gives the length of one wall. The plan is read on the user's device only.
- Puts each chosen piece in the plan at its real size, where it can be dragged and turned, and warns when the way past it is narrow.
- Covers 32 kinds of furniture and 35 kinds of appliances, with a drawing and the usual sizes of each kind before any product or price.
- Suggests goods by free space, size, colour, use, family size and budget, and gives the reason for each suggestion.
- Shows each price with the store's name, the date it was read and a link to the store. Prices are read again at least every 7 days.
- Finishes one room before it goes on to the next, so nobody is asked twice for the same thing.
- Prepares a sheet for a carpenter when a piece is made to order: size, look, price, deposit and delivery.
- Explains the order of the work in a short blog.
- Saves the flat in an account (e-mail or Google), always with two-step sign-in through an authenticator app.
- Saves the shopping list as a PDF or Excel file ready to print, by room or by store, in colour or black and white.
- Works in Egyptian Arabic (right to left) and English, on phones and computers.

## How It Works

```mermaid
flowchart LR
  A[Store pages] -->|weekly, on the server| B[Price reader]
  B --> C[Checked, uniform offers]
  C --> D[Next.js app]
  D --> E[Guide, plan, suggestions, shopping list]
```

## Design Decisions

| Decision | Reason |
|:--|:--|
| Drawings come before prices | People choose the right kind and size first, then compare prices. |
| Every offer passes a schema check | A store page that changes must not put a wrong size or price on the site. |
| A size that is only the usual one is marked as an estimate | The user knows what still has to be measured. |
| An uploaded plan never leaves the device | A home's plan is private, and reading it needs no server. |
| Prices carry their date | A price without a date can mislead. |
| Every fixed bug keeps its own check | The check must fail when the old bug is put back, so it cannot return unnoticed. |

## Technologies

| Part | Built with |
|:--|:--|
| **Web app** | Next.js, React, TypeScript, Tailwind CSS |
| **Data checks** | Zod |
| **Quality** | Vitest, Playwright at 6 screen widths, a script that walks the site as a user in both languages, GitHub Actions |
| **Operations** | Docker, Linux |

## Who Builds It

Ahmed Ibrahim, founder and developer. I decide what the app does, set its rules, and choose and test its design. The code is written with an AI coding tool (Claude Code) under my direction.

---

<sub>Store names and prices belong to their stores. 3almoftah sells nothing and takes no commission. © 2026 Ahmed Ibrahim. All rights reserved.</sub>
