<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.svg">
    <img src="assets/logo-on-light.svg" alt="VeriTrafo" width="360">
  </picture>
</p>

<p align="center">
  <b>Every clause checked before the core is stacked.</b><br>
  Specification-to-design verification for power transformers.
</p>

<p align="center">
  <a href="https://veritrafo.vercel.app">Website</a> &nbsp;|&nbsp;
  <a href="https://veritrafo.vercel.app/app.html?case=case-1">Live check</a> &nbsp;|&nbsp;
  <a href="https://youtu.be/Tj-BSuFVCwE">Demo video</a>
</p>

<p align="center">
  <a href="https://youtu.be/Tj-BSuFVCwE">
    <img src="assets/demo-video.png" alt="Demo video: the customer asked for YNd1, the design says YNd11" width="720">
  </a>
</p>

## The problem

A transformer design has to be verified against a customer specification that can run to hundreds of pages. A missed clause costs an email if it is caught at design review. Caught at the factory test, it costs copper, steel and weeks.

## What VeriTrafo does

VeriTrafo reads the customer's specification next to the final design data, checks each requirement against its rule and shows the evidence: the page and line of the specification, and the cell of the design sheet.

![Design check on a sample order: 21 requirements with the evidence for a vector group deviation](assets/design-check-summary.png)

Every line gets one of four verdicts. A line reads *Compliant* only when a design value was found and the rule holds.

| Verdict | Meaning |
|---|---|
| Compliant | The design value was found and satisfies the requirement. |
| Deviation | The design value breaks the requirement. |
| Missing | The specification asks for it and the design data does not answer. |
| Needs review | The tool is not sure, so an engineer decides. |

The responsible engineer confirms or flags each exception, signs off and exports the report. The tool prepares the decision. The engineer makes it.

### Two modules

**Design Check.** 21 core parameters from a PDF or Word specification and an Excel or CSV design sheet, with typed comparison rules, value correction with an immediate re-check, a decision log, and Excel and printable reports.

**Catalogue Link.** Reads supplier catalogues and an item master for bushings and Buchholz relays, proposes which supplier item is which company item, sends doubtful matches to review, finds duplicates and produces an ERP import file. It never writes to the ERP.

![Catalogue Link listing the bushings and relay that a checked design needs](assets/catalogue-link.png)

## How it works

1. **Read** the text and table layout of each page, keeping the position of every line.
2. **Extract** each requirement by its label, its value and the words around it.
3. **Normalise** units and notations, so different customers' writing compares directly.
4. **Compare** with typed rules: equal, maximum, minimum, nominal with tolerance, range.
5. **Trace** every verdict to the specification line and the design sheet cell.
6. **Sign off**, with the engineer's name, role and time on record.

Extraction is deterministic. If a value is not on the page, the answer is "not stated", never a guess.

## Measured results

Expected answers were written by hand before each first run.

**Three synthetic specifications** (fictional customers, errors seeded into the design data)

| Measure | Result |
|---|---|
| Values extracted | 63 of 63 |
| Seeded design errors caught | 9 of 9 |
| False "Compliant" verdicts | 0 |

**Four public utility tenders** from Kenya, India and Nepal, 33 to 342 pages, extraction only

| Measure | Result |
|---|---|
| First blind run | 22 of 54 values |
| After general fixes | 53 of 54 values |
| Invented values | 0 |

The second figure was measured on the same documents that exposed the problems. The honest estimate for a document the engine has never seen is the first one.

**Catalogue Link on synthetic data** (96 catalogue items from 3 fictional suppliers, 91 item master rows)

| Measure | Result |
|---|---|
| Proposals that were correct | 51 of 51 (the other 20 items with a match went to review) |
| Top suggestion correct, for items with a match | 69 of 71 |
| Seeded duplicate pairs found | 13 of 13 (5 of 18 flagged pairs were false alarms) |
| Links accepted without a click | 0 |

## Privacy

Customer specifications are often restricted by contract. The prototype reads files inside the browser and uploads nothing.

## Built with

HTML, CSS and JavaScript with no build step and no backend. PDF reading with [pdf.js](https://github.com/mozilla/pdf.js), the 3D transformer on the website with [three.js](https://github.com/mrdoob/three.js), motion with [GSAP](https://gsap.com).

## Status

Prototype 1.0, December 2026. All orders, suppliers and item codes shown in the screenshots are fictional. The source code is not published in this repository.

---

Team VitalGaze, project code 27SUTDP036.
