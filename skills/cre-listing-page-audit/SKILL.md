---
name: cre-listing-page-audit
description: Audit a commercial property or suite listing web page for the facts a tenant, broker or AI search tool needs, then write a prioritized fix list. Use when asked to review, critique or improve a property website page, a suite page, an availability page or a landing page for a space that is for lease.
---

# Listing page audit

Review one listing page, find what is missing or broken, and hand back a short fix list in priority order. This is an audit, not a ranking. Do not give scores, grades or points.

All examples are fictional.

## Inputs

- The page URL (one suite or one property, not a whole site).
- Property type: industrial, office, retail or other.
- Who the page should serve: tenants, tenant-rep brokers, or both.
- Permission to test any form on the page. If you do not own the listing, do not submit forms or call numbers. Audit read-only.

## How to look at the page

1. Open it on a phone-width screen and on desktop.
2. View it a second time with JavaScript off, or read the page source. Whatever you cannot see there, many crawlers and AI tools cannot see either.
3. Open `/robots.txt` and `/llms.txt` on the same domain. Note what you find. A missing `llms.txt` is common and is not a failure by itself.
4. Look for structured data (schema.org JSON-LD) in the source. Note the types used.
5. Write down what the page claims, then compare it with the owner's fact sheet if you have one.

## What to check

Mark each item `Yes`, `No` or `Could not tell`. Only mark `Yes` if the fact is written as text on this page for this suite. A fact that lives only in a PDF, an image or a different page does not count yet.

**Cost**
- Asking rate as text, with its basis (NNN, modified gross, full service or all-in) in the same sentence.
- NNN or CAM estimate per SF per year, with the year.
- An estimated all-in monthly number, and a note on what is not included.

**Space**
- Total SF, and the split (office, warehouse, retail) where relevant.
- Industrial: clear height, door types and counts, power (amps, volts, phase), column spacing, truck court.
- Office: floor plate, ceiling height, parking ratio, building hours.
- Retail: frontage, parking, co-tenants, traffic count with source.

**Availability and terms**
- A date or "available now" for this suite. A status without a date ("limited availability") does not count.
- Minimum term, deposit, and concessions or TI if the owner will state them.

**Next step**
- A tour or contact path on the first screen, on mobile too.
- A named person or team, not only a generic form.
- A direct phone number that is tappable on mobile.
- A promise on response time near the form, if the team can keep it.

**Findability**
- One URL per suite or property, with a title and description that include the property type, city and size.
- Robots rules do not block the page from search or from the AI crawlers the owner wants.
- Structured data matches the visible page. Do not add data the page does not show.
- Images have alt text that describes the space.
- The page loads in a few seconds on mobile. Use a free page speed test and report the result without interpreting it as a score.

**Trust**
- A floor plan or site plan with a scale.
- Photos of the real space, including the specs a tenant checks (dock, panel, ceiling).
- A "last updated" date.

## Output format

Return four parts, each short.

1. **What the page does well.** Two or three items. Be specific. Say what is right before you say what is wrong.
2. **Fix list in priority order.** For each fix: the exact thing, why it matters in one clause, the fix, and the effort (minutes, hours, needs a developer).
3. **Could not verify.** Anything you could not see or test, and why.
4. **Suggested rewrite of the top block.** The first screen of the page, rewritten as plain text using the facts available. Placeholders for anything missing.

Order the fixes by what decides a lease first: cost with basis, key specs, availability date, then contact path, then findability, then polish.

## Example fix list (fictional page)

Page: example.com/listings/the-alder-building-suite-300 (The Alder Building, a fictional office property).

1. **Rate has no basis.** The page says "$32/SF." A tenant rep cannot compare it to a full-service quote. Add "full service" or "NNN with $9.40 estimated opex" next to the rate. Effort: 5 minutes.
2. **Availability is "Soon."** Replace with a date, or "Available now." Effort: 5 minutes.
3. **Floor plan is a PDF only.** Add a 5-line text summary (size, layout, window lines, ceiling height) above the download link. Effort: 20 minutes.
4. **Phone is plain text on mobile.** Make it a tap-to-call link. Effort: 10 minutes, needs web access.
5. **No `llms.txt`.** Optional. Publish one only after the page itself carries the facts. Pointing an agent at an empty page does not help.

(All values above are made up.)

## Pitfalls

- **Scoring.** A score gives false precision and starts arguments about the score. List what is present and what is missing.
- **Judging by the design.** A plain page with every fact beats a beautiful page with none. Say so.
- **Assuming a blocked fetch means a crawler is blocked.** A 403 on your tool is not evidence about Googlebot or any AI crawler. Report what you saw and what you could not see.
- **Recommending schema first.** Structured data that repeats missing facts is empty. Fix the visible page first.
- **Submitting forms on listings you do not control.** Do not. It wastes someone's time and creates a lead that is not real.
- **Auditing the building page and calling it the suite page.** Tenants decide on suites. Audit the page they land on.
- **Claiming an AI tool will or will not recommend a space.** You cannot prove that. You can show which facts a person or tool could find on the page.

## Filling Spaces point of view

In a November 2026 Filling Spaces test, five AI tools could not confirm the all-in monthly cost, power or clear height for any specific suite, mostly because those facts were not written on the page. Fixing the page is mostly boring work: put the facts in text. See readfillingspaces.com for the write-up.
