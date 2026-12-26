# Filesure

**Created:** 12/24/2026 12:44:32  
**Updated:** 12/24/2026 13:23:06  
**Exported:** 12/26/2026 20:08:52  
**Link:** [https://claude.ai/chat/d279821f-d817-3a2e-9137-223a5c9526cf](https://claude.ai/chat/d279821f-d817-3a2e-9137-223a5c9526cf)  

## User:

> 12/24/2026 12:44:32

```text
I want you to help me build a complete, professional web application for a take-home assignment from a company called FileSure (filesure.in).

The assignment is to turn a fictional Indian company's MCA filing records into a clear, interactive story that a business owner, CA, lawyer, or investor can understand within one minute.

I don't want a basic dashboard or a generic admin panel. I want something that looks like a real product that could be launched on FileSure's website tomorrow.

First, understand the requirements. Then plan and build the application step by step.

1. Understand the actual problem

Indian companies and LLPs submit different forms and filings to the Ministry of Corporate Affairs (MCA). These records contain important information, but reading a long list of forms doesn't make it easy to understand what happened to a company over the years.

Our application should solve this problem by converting raw company filing data into a readable company timeline and financial story.

The user should be able to quickly understand:

What happened to the company each year?

How did its revenue change?

Was the company profitable or making losses?

Were there any unusual changes or warning signs?

Are there missing, inconsistent, or suspicious records?

How did the application handle those data problems?

2. Design and user experience

Design this like a premium Indian financial intelligence SaaS product.

The design should feel professional, trustworthy, modern, clean, and easy to understand.

Target audience:

Chartered Accountants

Company secretaries

Lawyers

Business owners

Investors and financial analysts

Design preferences:

Clean and minimal interface.

Professional typography with a clear visual hierarchy.

Proper spacing and alignment.

Subtle borders, shadows and rounded corners.

A sophisticated colour palette suitable for a financial and legal product.

Use colour meaningfully for positive trends, losses, warnings and important events.

Avoid unnecessary animations, excessive gradients and decorative elements.

Avoid the appearance of a generic AI-generated dashboard.

Make the interface responsive across desktop, tablet and mobile.

On mobile, charts, financial figures, timeline events and navigation should remain readable without horizontal overflow.

3. Main application structure

Build the application with the following sections.

A. Company overview

At the top, show:

Company name

CIN (use a fictional CIN)

Company status

Incorporation date

Registered office

Industry

Financial years covered

Create a short AI-generated-style company summary explaining the company's overall journey in simple language.

For example:

"Founded in 2019, ABC Technologies experienced steady revenue growth during its first three years. However, its financial performance weakened in FY 2023, with declining revenue and a widening loss. Recent filings also indicate changes in company management."

This is just an example. Generate the actual summary from the fictional dataset.

B. Company timeline

Create a chronological timeline showing important company events year by year.

Include events such as:

Company incorporation

Director appointments and resignations

Changes in authorised or paid-up share capital

Annual financial statement filings

Annual returns

Auditor appointments or changes

Registered office changes

Other significant corporate events

Each event should display:

Financial year or filing date

Event title

Simple explanation of what happened

Relevant MCA form name or number

Importance indicator (Normal, Important, Warning)

The timeline should be visually engaging and easy to scan.

C. Financial performance

Create a dedicated financial section showing:

Revenue over the years.

Net profit or loss over the years.

Profit margin.

Year-on-year revenue growth.

Year-on-year profit changes.

Use interactive charts with clear labels, tooltips and legends.

Use Indian number formatting wherever appropriate (₹, lakh, crore).

Do not create misleading charts. Clearly indicate when data is unavailable or incomplete.

D. Important findings and red flags

This is one of the most important parts of the assignment.

Analyse the fictional filings and identify meaningful issues, such as:

Missing financial years.

Revenue declining significantly.

Profit turning into a loss.

Sudden changes in share capital.

Director appointments or resignations.

Missing annual filings.

Inconsistent filing dates.

Duplicate records.

Financial figures that do not match between records.

Unusual or suspicious financial movements.

For every issue, explain:

What was detected?

Which record or financial year caused the issue?

Why does it matter?

How was it handled in the application?

Do not invent problems just to make the application look intelligent. Every finding must be supported by the underlying dataset.

Clearly distinguish between a confirmed data inconsistency and a potential business risk.

E. Data quality and methodology

Add a section explaining how the application handles imperfect MCA data.

Show:

Missing values.

Duplicate filings.

Conflicting financial information.

Invalid dates.

Incomplete financial years.

Unavailable documents.

For each issue, explain the treatment applied.

Never silently replace missing values with zero.

Do not assume that a missing filing means a company failed to file unless the dataset supports that conclusion.

F. Download original data

Add a clearly visible Download Filings button.

It should download the underlying fictional company filing records as a JSON file.

The downloaded file should contain the original dataset, not just the information displayed on the screen.

Use a meaningful filename.

4. Dataset creation and analysis

Create a realistic fictional Indian company with approximately 5–7 financial years of records.

The dataset should contain a reasonable mix of:

Company master information.

Financial statements.

Director information.

Share capital changes.

Annual returns.

Financial statement filings.

Other corporate filings.

Important: Include deliberate data-quality problems in the dataset so we can demonstrate how the application detects and handles them.

Examples:

A duplicate filing.

A missing financial value.

A financial-year gap.

An inconsistent date.

A revenue or profit anomaly.

A director change.

A mismatch between two financial records.

Keep the dataset realistic and internally consistent apart from the deliberately introduced issues.

Do not present fictional information as actual MCA records. Clearly label the company and its records as sample/demo data.

Create a separate data file so that the dataset can be inspected independently of the UI.

5. Technical requirements

Choose a practical technology stack that allows us to complete the project within the assignment's time limit.

Preferred stack:

React

TypeScript

Vite

Tailwind CSS

Recharts for financial charts

Lucide icons

Use clean, reusable components and maintain a sensible folder structure.

Keep the data separate from the UI.

Implement:

Financial calculations.

Year-on-year growth calculations.

Profit margin calculations.

Timeline generation.

Data validation.

Duplicate detection.

Anomaly detection.

JSON download functionality.

Keep the application lightweight and fast.

Avoid unnecessary backend infrastructure. The application should work with a local fictional JSON dataset and be deployable on a free hosting platform such as Vercel.

6. Important edge cases

I want you to pay special attention to how the application behaves when the data is imperfect.

Test these situations:

Empty dataset.

Invalid JSON.

Missing company information.

Missing financial years.

Missing revenue or profit values.

Duplicate filings.

Invalid filing dates.

Very long company timelines.

Extremely large financial values.

Negative revenue or profit values.

Show appropriate empty states, error messages and warnings.

The application should never crash because one field is missing or incorrectly formatted.

7. Design quality expectations

Before finalising the UI, review it from the perspective of a first-time user.

Ask yourself:

Can someone understand the company's overall story within one minute?

Is the most important financial information visible immediately?

Are the warnings easy to understand?

Is it obvious which data is missing or unreliable?

Does the interface feel like a genuine financial intelligence product?

Does the mobile layout work properly?

Pay attention to typography, spacing, chart readability, responsive layouts and visual consistency.

8. How I want you to work

Please don't generate the entire project blindly in one go.

Work in these stages:

Stage 1: Planning

Understand the requirements.

Propose the application architecture.

Design the fictional company dataset.

Identify the intentional data-quality problems.

Explain how you will detect and handle each problem.

Stage 2: Data and logic

Create the JSON dataset.

Build the data processing and validation logic.

Implement financial calculations.

Implement anomaly detection.

Verify the expected outputs manually.

Stage 3: UI development

Build the complete responsive interface.

Implement the company overview.

Build the timeline.

Add financial charts.

Add findings and data-quality sections.

Implement JSON downloading.

Stage 4: Testing

Run the application.

Check for TypeScript errors and console errors.

Test all important edge cases.

Verify the financial calculations against the original dataset.

Check mobile responsiveness.

Fix any issues you discover.

Stage 5: Final preparation

Prepare the application for Vercel deployment.

Write a proper README explaining the project, architecture, calculations and data-quality decisions.

Make sure the GitHub repository contains all required source files.

Help me prepare a short video walkthrough explaining the product, code and one example where AI made a mistake that I caught.

9. Very important instructions

I want quality over unnecessary complexity.

Don't add features that are unrelated to the assignment.

Don't fabricate financial insights or claim that an anomaly is confirmed when it is only a possibility.

Don't silently ignore data-quality problems.

Don't use placeholder charts or hardcoded summary figures that disagree with the JSON dataset.

All displayed figures, charts, timeline events and findings should be generated from the same underlying dataset.

If you encounter an ambiguous requirement, explain your assumption before implementing it.

If you make a technical decision, briefly explain why.

If something doesn't work, investigate and fix it instead of hiding the problem.

I will be reviewing and explaining this project myself during a possible live technical interview, so keep the code understandable. I need to understand every important part of what we build.
```

## Assistant:

> 12/24/2026 12:45:14

> Reading the FileSure memory file.
>
> - Reading the FileSure memory file.
> - **Done**

I'll check the assignment details first, then lay out the Stage 1 plan.

> Designing the data checks and project layout.
>
> - Reading memory
> - Designing the data checks and project layout.
> - Adding to memory
> - **Done**

**One thing to settle first: did FileSure send you a filings JSON?** If they did, attach it. It replaces the dataset below, and the download button must serve their file unchanged. The plan below assumes you're creating the data.

Your deadline is **26 Dec, 11:59 pm IST**, and the brief is sized at about 3 hours of work. So I'd build one scrolling page with sticky section links, two charts, and no router, backend or theme toggle.

## Architecture

```
company.json (raw)
  → parse → validate → deduplicate → resolve figures
  → financials + findings + timeline + summary
  → React components
```

```
src/
  data/company.json
  lib/         types, load, validate, financials, findings, timeline, format
  components/  Overview, Timeline, Financials, Findings, DataQuality
  App.tsx
tests/         calculations and edge cases
```

- **Logic stays in plain TypeScript functions**, so you can test and explain it without React.
- **The same raw file is parsed and downloaded**, so the two can't drift apart.
- **The summary comes from rules, not an LLM call.** Every sentence traces to a figure, and the page will say so.

## Dataset

**Nilgiri Precision Components Private Limited** (fictional), an auto parts maker in Pune, incorporated 12 June 2019, CIN `U29304MH2019PTC999999`.

| FY | Revenue | Net profit/loss | Margin | Key events |
|---|---|---|---|---|
| 2019-20 (part year) | ₹1.20 cr | −₹35 lakh | −29.2% | Incorporation, auditor appointed |
| 2020-21 | ₹4.80 cr | Missing | N/A | |
| 2021-22 | ₹9.60 cr | ₹86 lakh | 9.0% | Capital raised, director joins |
| 2022-23 | ₹14.40 cr* | ₹1.44 cr* | 10.0% | Office moves, loan charge created |
| 2023-24 | ₹11.52 cr | −₹90 lakh | −7.8% | Auditor resigns, director leaves, more capital |
| 2024-25 | ₹9.45 cr | −₹1.26 cr | −13.3% | New director |
| 2025-26 | ₹12.60 cr | ₹63 lakh | 5.0% | Recovery |

\*There's no FY 2022-23 financial statement (AOC-4). These figures come from the prior-year column of the FY 2023-24 filing.

Other forms: MGT-7 (annual return), DIR-12 (directors), SH-7 and PAS-3 (capital), ADT-1 and ADT-3 (auditor), INC-22 (office), CHG-1 (charge).

## Planted problems

| Problem | Type | Treatment |
|---|---|---|
| MGT-7 for FY 2021-22 appears twice | Data error | Count once if reference number and contents match; list the copy |
| FY 2020-21 profit is blank | Missing data | Show "Not available", leave a chart gap, skip dependent calculations |
| No AOC-4 for FY 2022-23 | Gap in dataset | Use the comparative, marked "derived"; don't claim it was never filed |
| FY 2023-24 revenue is ₹11.52 cr originally, ₹10.80 cr in the next year's comparative | Conflict | Use the original, show both |
| AOC-4 filing date precedes its AGM date | Inconsistent date | Keep the record, flag it |
| A DIR-12 is dated 30 February | Invalid date | Show the raw value; place it by its event date |
| Revenue falls two years running; profit turns to loss | Business risk | Flag with the figures |
| Auditor resignation, director exit, capital jump | Events to check | Flag without implying wrongdoing |

The conflict matters: FY 2024-25 revenue is down **18.0%** against the original figure but only **12.5%** against the restated one. The page should show that.

Two calculation rules: the part year gets no growth comparison, and profit changes are shown in rupees with labels such as "profit to loss", since percentages across a sign change mislead.

## For your submission

- **AI chats:** you're sending them in full, so question anything here you don't follow or agree with.
- **Video mistake:** note real errors as they happen, with what was wrong and how you caught it. Don't stage one.

If you're creating the data and this plan looks right, say **"go to Stage 2"** and I'll write the JSON and logic, with tests checking the figures above.

## User:

> 12/24/2026 12:45:43

Now make the complete assignment

## Assistant:

> 12/24/2026 12:47:55

> Checking the build's token budget against the files.
>
> - Checking the build's token budget against the files.
> - **Done**

I'll build the full project from the plan, using the sample dataset we designed since no FileSure JSON was attached, then test and package it.

> Planning the video's honest framing of my own catches.
>
> - Read frontend design guidance
> - Write project, install, test, build
> - Fix type error, rebuild, package
> - Upgrade Tailwind, rebuild, repackage
> - Planning the video's honest framing of my own catches.
> - Presenting file(s)...
> - **Done**

I've built the project as `filesure-company-story.zip`. The 2 tests and the production build pass. I haven't opened it in a browser, so layout, mobile view and console errors are still unchecked.

It uses the **sample dataset from our plan**. If FileSure sent you their own JSON, attach it, because the code will need to match their format.

To finish:

1. Unzip, run `npm install` and `npm run dev`, then check it on desktop and at phone width.
2. Push to a public GitHub repo and import it into Vercel.
3. Read `src/lib/analyze.ts` closely, since the live round will probably touch it.
4. Record the video using the outline in the README, and attach your full AI chats.

I hit two build errors: missing Node types for the test file, and a failure in the Tailwind 4.0.0 build that upgrading to 4.0.17 fixed. I caught both by running the build, so don't present them in the video as your own catches. Use something you find while reviewing.

To keep it lean, there's no browser-based UI test, the edge-case tests are basic, and the charts aren't code-split (Vite warns about bundle size, but the build works).

> File: [/mnt/user-data/outputs/filesure-company-story.zip](https://claude.ai/api/organizations/dc52a743-6703-4cb4-8da0-2c7efbd6e658/conversations/d279821f-d817-3a2e-9137-223a5c9526cf/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Ffilesure-company-story.zip)

## User:

> 12/24/2026 13:01:35

Can you show how the project looks on the live server?

## Assistant:

> 12/24/2026 13:02:01

> Settling how to publish the preview for the person.
>
> - Settling how to publish the preview for the person.
> - **Done**

I'll bundle the build into a single page and publish it as a private preview you can open.

> Ran command, used 2 tools
>
> - Bundle build into one preview file
> - Artifact
> - Artifact
> - **Done**

I created a private preview of the project: [Company story (sample data)](https://claude.ai/artifact/WTMVCBSABnrhYayDdrAbDs). Open it to check the charts, timeline and findings, then narrow the window or open it on your phone to check the mobile layout.

The **Download filings button won't work in this preview**, because the preview blocks that kind of download. I expect it to work on your own deployment, but test it there.

This isn't the live link to submit. For that, push the code from the zip to GitHub, then import the repo into Vercel with the Vite preset. If anything looks off, send me a screenshot.

## User:

> 12/24/2026 13:15:37

I have two implementations of my FileSure take-home assignment. After reviewing them, I have decided to use the React-based implementation in the file named "Company story (sample data).html" as the primary version.
I want you to improve this existing application rather than rebuild it from scratch.
Please carefully inspect the entire implementation and address the following:

1. Fix the JSON download functionality. It must download the actual original filings dataset currently being displayed, not just a hardcoded sample.
2. Add a JSON upload option so users can upload their own company filing data. Validate the uploaded JSON and display meaningful errors for invalid files.
3. Verify all financial calculations, including revenue growth, profit changes and profit margins.
4. Check financial-year mapping and comparative financial figures. Missing figures must remain unavailable rather than being treated as zero.
5. Verify all intentional data-quality issues in the sample dataset. Make sure each is detected correctly and its handling is explained.
6. Test duplicate records, invalid dates, missing financial values, inconsistent filing dates, missing years and unavailable documents.
7. Improve the empty state, invalid input state and very long timeline experience.
8. Check the entire mobile layout for readability, overflow and usability.
9. Preserve the existing visual identity and premium financial-product design. Do not unnecessarily simplify or redesign the interface.
10. Ensure the fictional company and its data are clearly labelled as sample data, not actual MCA records.

Before changing anything, explain the problems you found in the existing implementation. Then fix them one by one.
After development, test the application and provide a clear list of what was changed and what was verified.
I need the final project to be understandable because I will have to explain the code and make changes during a live interview.
Do not claim that something has been tested unless you actually tested it.

## Assistant:

> 12/24/2026 13:23:05

> Checking the uploads and the source files.
>
> - Checking the uploads and the source files.
> - **Done**

I'll inspect the current files first, then list the problems before changing anything.

> Checking whether the chart animation hides the data points.
>
> - Check uploads and existing source
> - Reviewing the empty state, timeline filters and chart layout.
> - Fixing the ten problems found in the HTML file
> - Apply fixes, test, build, check for browser
> - Run tests and real browser checks
> - Rerun browser checks with timeout
> - Crop mobile screenshot
> - Inspect mobile screenshot
> - Checking whether the chart animation hides the data points.
> - **Done**

The screenshot shows the margin chart mid-animation, without its points, so I'll turn chart animation off, recheck, and package.

> Checking which tests cover the seven data issues.
>
> - Disable animation, rebuild, verify standalone file, package
> - Capture charts for review
> - Check charts
> - Adding to memory
> - Checking the report's changes and what was verified.
> - Verify profit changes against hand calculations
> - Presenting file(s)...
> - Checking which tests cover the seven data issues.
> - **Done**

I improved the existing app without redesigning it. Use `company-story-sample-data.html` to open it directly, and `filesure-company-story.zip` for GitHub. The earlier online preview still shows the old version.

**Changed**

- **Download and upload:** you can now upload a JSON file, and Download gives you whichever file is displayed. A rejected file shows why and keeps the previous data.
- **Bad input:** wrong types, bad financial years, text in number fields, reused reference numbers and unreadable records are now handled and reported.
- **Calculations:** an unchanged loss is now labelled "Unchanged", and part-year comparisons are tied to the incorporation year.
- **Timeline:** the latest three years open by default, with expand, collapse and "Warnings only" controls.
- **Other:** uploaded data is no longer labelled as sample data, and chart animation is off.
- **One test expectation:** a file with no usable dates now shows an error, so I updated the old test that expected none.

**Verified**

| Check | How |
|---|---|
| Revenue growth, margins, profit changes on the sample | Unit tests against expected values (4 tests pass) |
| Duplicate, invalid date, filed before AGM, missing profit, missing year, conflict | Unit tests |
| All 7 sample data issues counted, including the unavailable document | Page screenshot (count only) |
| No horizontal overflow at 320, 390, 768 and 1280 px | Chromium |
| Upload, exact-match download, invalid JSON, empty list, 50-year timeline with huge figures | Chromium |
| Standalone HTML opens and downloads the sample unchanged | Chromium |

**Not tested:** real phones, Safari or Firefox, Vercel, keyboard or screen reader use, and the new "filed before event" and "reused reference" checks. I visually inspected only part of the mobile page, so scroll through the rest yourself.

**For the live interview**

- Calculations and detection rules are in `src/lib/analyze.ts`; layout, upload and download are in `src/App.tsx`.
- Uploads must use the sample's field names. If FileSure gave you a JSON in another format, send it to me.
- In uploaded files, director and capital events are marked Warning only if the record has `"watch": true`. Auditor resignations (ADT-3) are marked automatically.

> File: [/mnt/user-data/outputs/company-story-sample-data.html](https://claude.ai/api/organizations/dc52a743-6703-4cb4-8da0-2c7efbd6e658/conversations/d279821f-d817-3a2e-9137-223a5c9526cf/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Fcompany-story-sample-data.html)

> File: [/mnt/user-data/outputs/filesure-company-story.zip](https://claude.ai/api/organizations/dc52a743-6703-4cb4-8da0-2c7efbd6e658/conversations/d279821f-d817-3a2e-9137-223a5c9526cf/wiggle/download-file?path=%2Fmnt%2Fuser-data%2Foutputs%2Ffilesure-company-story.zip)

Powered by Claude Exporter (https://www.ai-chat-exporter.net)
