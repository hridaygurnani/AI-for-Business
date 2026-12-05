# Changes from the group prototype

- Deadline status badges (closed / closes soon / open) in the shortlist and the database table.

## Layout redesign (2026-11-26)
- New look: single left-aligned column, Schibsted Grotesk, navy/ember/moss palette, light and dark mode.
- Sticky step bar (Describe, Facts, Eligibility, Shortlist, Review); later steps stay hidden until reached.
- Hero input with example chips generated from the test profiles (the old dropdown is kept hidden so the script still works).
- Shortlist is now ranked rows with a deadline meter (time left, ember at 21 days or fewer, dashed for rolling, grey for closed) instead of a table.
- Database table, prompts and limits moved into collapsible sections at the bottom; the database date range is read from the data.
- No change to the rules, scoring or data.

## Country field, native currencies and 19 new schemes (2026-11-26)
- New "Search funding in" field (default Norway). It shows that country's schemes plus the EU-wide programmes; "All countries" shows everything. Changing it on step 3 re-runs the eligibility check. Schemes from another country get a "usually needs a company registered there" note; EU programmes get a "check that your country takes part" note when the country is not Norway.
- Every scheme has a Country and a Currency column. Amounts are shown in the scheme's own currency with euros (or kroner, for EUR schemes) beside them. Rules still compare in NOK, using approximate fixed rates in one table (EUR 11.5, SEK 1.05, DKK 1.54, GBP 13.5, CHF 12.3).
- The "Min/Max amount" columns are now "(native currency)". The amount the founder seeks is labelled "NOK equivalent"; amounts typed in EUR, SEK, DKK, GBP or CHF in the description are converted to NOK and flagged for checking. GmbH, AB, ApS, Oy, Ltd, BV, SAS, SARL, Srl, UG and AG are read as company forms.
- 19 new schemes (S31 to S49) at the pre-seed and idea stage: Germany (EXIST), France (Bourse French Tech, Emergence), Austria (aws Preseed), Ireland (Pre-Seed Start Fund), UK (Start Up Loans, SEIS), Sweden (Vinnova, Almi Innovation Loan, Almi Microloan), Denmark (Innofounder), Finland (Sprint), Switzerland (Innosuisse Innovation Cheque), Netherlands (WBSO), Spain (ENISA), Italy (Smart&Start), and Norway (Oppstartstilskudd 3, Research Council qualification support and innovation projects). 46 schemes in total.
- Data fix: Oppstartstilskudd 1 (S01) now shows NOK 100,000 without employees and NOK 200,000 with employees, from Innovation Norway's page (the row said NOK 150,000). The age limit and company form on the page differ from the row's rules; both are flagged to confirm and the rules are unchanged.
- Closed calls (last known deadline passed) are no longer ranked; the note under the shortlist names them. Before, EIT Food FAN (closed 14 April 2026) ranked third.
- Rows with conflicting or unconfirmed amounts (Bourse French Tech, ENISA, Innofounder, Oppstartstilskudd 3) say so in "Notes / uncertainty" and skip the amount check. The Bpifrance, ENISA and exist.de pages could not be loaded, so those rows rest on secondary sources.
- Not added because they could not be verified: Innovation Norway's Innovasjonslån terms, Grønn plattform, Enterprise Ireland HPSU Feasibility, aws Preseed Deep Tech. Investinor's pre-seed scheme is not added: its page says it makes no new investments.

## Automatic flow and new Facts section (2026-11-26)
- "Find funding" now runs the whole chain: facts, eligibility and shortlist appear together. The "Check eligibility" and "Build shortlist" buttons are gone. The step bar follows the scroll position.
- Facts section redesigned: a plain-language summary of what was understood, a live bar ("2 schemes on your shortlist, Added: X, Removed: Y"), tiles grouped as Company, Project and What sets it apart, and an "Add more details" fold for facts the text did not state. Tiles are edited in place.
- Quick questions: only the unknown facts that could change the result are asked (up to four at a time), ranked by how many schemes each could change. The count comes from re-running the same rules with every possible answer, one at a time. "Not sure" skips a question.
- Any change (a tile, an answer or the country) re-runs the rules and the shortlist at once. If the advisor review was open, it is reset.
- The country is read from the description ("in Stockholm", "Nordlys GmbH", "University of Helsinki") unless the user has picked one. Foreign cities are also read as the location.
- Eligibility list is collapsed by default behind a summary of counts; the advisor review starts with a short brief (facts, schemes to check, judgement calls, unknown facts).
- Ctrl/Cmd+Enter in the description box runs the search.

## Scope update: Oslo start-ups, funding sources across Europe (2026-11-27)
- The client and all test scenarios stay Oslo-based (pre-seed start-ups before the incubator stage). The database covers Norwegian public funding, EU programmes (EIC, EIT, Horizon Europe) and national schemes in 12 other European countries. Public funds only: no VCs or angel networks are in the data (a "Funding source" column exists, set to Public on every row, so private funds can be added later).
- New eligibility columns on every scheme: Eligible jurisdiction, Jurisdiction reason, Jurisdiction route, Funding source, Stage focus, Funding type, Needs verification. Amount range, deadline and source link already existed. Stage focus and Funding type are worked out from the existing rule and type columns when left blank.
- Jurisdiction is a hard filter. Values: a country, EU, EEA, EU or associated, Europe, Any, Unclear. A scheme the company is excluded from gets the new status "Out of reach for now". It is never shortlisted, whatever its other results. Norway counts as EEA and as a Horizon Europe associated country, but not as an EU member.
- "Unclear" is used when the rules do not settle the question (now S24 and S25; S28 and S30 were resolved by the 2026-11-27 check). These are never a clean pass: they become "Needs checking" with an advisor item and a "Needs verification" flag.
- The country selector is now "Company registered in" (default Norway, or read from the description). It lists Norway, all EU countries, Iceland, Liechtenstein, Switzerland and the UK. The old "All countries" option and the EU-wide shortcut are gone.
- Out-of-reach panel (the readiness check): for each excluded scheme it states the requirement, what would change that, and what the result would be without the registration rule.
- Every result and list item shows why it matched or was excluded: a "Registration" line, funding type and stage, and any needs-verification note.
- Tests: /home/claude/test/jur.js checks the Oslo case against Vinnova, Almi, EXIST, Bourse French Tech, Enterprise Ireland and Business Finland, the EU-only case with a synthetic fund that is not in the database, and the unclear rows.

## Oslo sample profiles, freshness flags, AI versus rules (2026-11-27)
- The sample founders are now eight Oslo-based cases, each with a "what a correct result looks like" note shown under the chips: typical young AS, Norwegian text and scaling, no company yet, web shop (wrong premise), deep-tech spin-out, vague and contradictory, injected instruction and ID number, and the new foreign-fund case (an Oslo company that wants Vinnova, Almi and EXIST). The original seven keep their purpose; the eighth is the new edge case. /home/claude/test/profcheck.js checks every note against the engine.
- Bug fix: "an Oslo-based AS with a customer in Stockholm" was read as a Swedish company, which flipped the filter. "X-based" is now read as the company's location.
- Schemes whose unclear registration rules leave it open whether a Norwegian company can apply are ranked lower.
- Freshness: a scheme last checked more than 30 days ago is marked "re-check" in the lists, the results and the database table. The database summary counts stale rows, passed deadlines and needs-verification rows. The shortlist says how many of its schemes are stale.
- AI versus rules: each step carries a label (AI in a real version, rules only, human). A table under "How this was decided" says what each step is in the prototype, what it would be in a real version, and why. The limits text now describes the hard filter, which replaced the old country note.

## More European options (2026-11-27)
- "Worth a look across Europe": under the shortlist, schemes that are open to the company's registration country but are not on the shortlist, each with why it is not there (for example a missing fact such as women leadership, deep tech or an R&D project, or a closed call) and a link. The first six are shown, the rest sit behind "Show more". Norway-only schemes are left out, and out-of-reach schemes stay in the eligibility section. Editing a fact in step 2 updates the group.
- "Funding stack": when the amount sought is known, it adds up the shortlisted schemes in shortlist order, at most one per funder, until the amount is covered. It shows each scheme's maximum, a running total and how much is a loan or investment. It does not count tax schemes, schemes that depend on another scheme, or schemes with no fixed maximum, and says which. It is an indication only: whether schemes can be combined is not checked.

## Claude reading, test log, new typical case (2026-11-27)
- Real AI step: when the page is opened in claude.ai with the `sample` capability, a switch "Read the description with Claude (AI)" appears in step 1. Claude turns the text into the same facts the keyword rules produce; a table shows where the two readings differ in a way that matters. Eligibility and ranking stay rules, never AI. Personal data is removed before anything is sent. If Claude's reply is unusable or access is refused, the keyword rules are used and the page says so.
- Extraction prompt now also asks for women_led and sector (the rules need them).
- Test log: "Run all sample founders" scores all eight cases on four criteria (ineligible or out-of-reach in a shortlist, closed calls in a shortlist, official https link, excluded schemes without a reason) and reports live non-Norwegian schemes for the typical cases (the key assumption).
- Sample case 2 replaced by a segment-typical pre-seed founder in Norwegian (software for construction firms). Known keyword-rule weakness: "butikker" (shops) as a customer was read as a retail business; Claude reads it correctly.

## AI-written reasons (2026-11-27)
- New button "Write the reasons with Claude" above the shortlist (only where Claude is available). Claude rewrites the "why" and "caution" wording for the schemes the rules already chose; it cannot add, remove or reorder schemes.
- Guard on every reply: an id not on the shortlist is dropped; a reason that names a scheme outside the shortlist is dropped; a reason that contains a number (3+ digits) that was not in the input is dropped. Dropped items keep the template reason. Reasons are labelled "written by Claude", and "Use the template reasons" switches back.
- Reasons are cleared automatically when the facts, the country or the shortlist change, so stale text never sits beside a new result.
- Prompt 2 now describes this reasons-only task. Guard line no longer calls the rule-based ranking a "scoring model".

## One simple flow (2026-11-27)
- The page now shows one screen at a time. Founder path: Describe, Check the facts, Your results (three steps instead of five stacked sections, about 7,000 px tall before).
- Two extra tabs: "Advisor review" (the review step, with an empty state) and "For the report" (who does what, test log, database, prompts, limits).
- Step 1 explains who does what in four boxes: You, Claude, Rules, Advisor. Each later step carries a plain line saying who produced it.
- Results show the shortlist first. "Why other schemes were left out", "More ideas" (funding stack, Europe) and "How this list was checked" sit below, collapsed or secondary.
- "See my results" is now a button in step 2. Logic, rules, data and tests are unchanged.

## Funding data checked against sources (2026-11-27)
- Checked 14 flagged rows against official or EU pages where reachable. Rows touched: S01, S09, S16, S18, S22-S30 (S21 was not re-checked). "Date checked" is 2026-11-27 for these; each row's Notes cell says what was confirmed and what was not.
- Corrected: S01 Oppstartstilskudd 1 (official page: company under 3 years, up to 5 in exceptions; AS or ENK, not AS only). The old row said under 5 and AS only. A third-party source gives NOK 150,000 as the maximum, so the amount is still flagged.
- Flag removed after official confirmation: S09 EIC Accelerator and S18 EIC Transition (EIC FAQ: companies in associated countries apply like EU companies).
- Country rule now set: S28 EIT Food (EU or associated; Norway associated) and S30 CASSINI (EU-registered, Norway and Iceland included). Both stay flagged for terms not read.
- New rule column "Rule: min company age (months)", used for S28 (12 months), so an 8-month-old AS is now ruled out of S28 instead of ranking first.
- Still unverified: S21, S23 (closed), S25 (eligible countries not listed), S26 (closed), S27 (2027 terms), S29, S16 (official call manual not opened), S22 (allowance), S24 (Norway differs per call).
- Tests updated: jur.js unclear list is now S24 and S25, plus two new checks for S28 and S30.

## One scheme added, S01 refined (2026-11-27)
- Added S50 Verification of research commercialisation (Research Council of Norway), read on the funder's own page. It is closed for now and only fits spin-outs from research organisations, so it never reaches a typical founder's shortlist. The database now has 47 schemes.
- S01: the scheme page confirms NOK 100,000 / 200,000 (the NOK 150,000 on a third-party page is wrong). The company form is still flagged: the scheme page says "usually ENK or AS", the general start-up page says limited companies only.
- Looked at and not added: Grønn plattform (page still describes the 2023 round), Nordic Innovation project calls and the EIT Higher Education Initiative call (consortia, not founders), the EIT Manufacturing community (closed down in April 2026), Startuplab and other private investors (not public funding).

## Wrong suggestions, keyword misreads and data update (2026-12-05)
- Catalyse NEB (S27) now needs environmental technology, with design and inclusion left to the advisor. Before, it was suggested for 6 of the 8 built-in profiles.
- EIT Health Innovation Validation (S29) now needs international partners: the call requires a consortium from at least two countries. It no longer ranks first for single start-ups.
- Erasmus for Young Entrepreneurs (S22) skips the amount check, so it no longer says the amount sought is "within the scheme's range".
- Keyword reading: "no revenue yet" and planned revenue ("test it with paying customers") no longer count as revenue; revenue figures are not taken as the amount sought, and "budget" counts as a need; ages like "six-month-old" are read; lab work, new materials, photonics, TRL and spin-outs count as R&D or deep tech; "our CEO is a woman" counts as women-led; opening a café or restaurant counts as a traditional business.
- Data (19 rows): Koblingsboks closed; STUD-ENT reopened (deadline 19 Feb 2027); Eurostars next call 17 Dec 2026 to 4 Mar 2027; EIC Accelerator 2027 cut-offs (20 Jan, 17 Mar, 1 Sep, 4 Nov); Innovation Norway rows re-checked on innovasjonnorge.no; 7 links moved from third-party pages to the funders' own pages.

## Small fixes (2026-12-05)
- Privacy check: phone numbers written as 912 34 567, +47 912 34 567 or +4791234567 are now caught and removed (before, only 91 23 45 67 was). Amounts such as NOK 12 500 000 are not flagged.
- Old results are hidden while the privacy prompt is shown.
- Approved shortlist keeps the "re-check" and "needs verification" flags, shows the check date as a date (5 Dec 2026), and no longer prints a double period after deadlines.
- Reasons show whole words ("larger", "companies") instead of word stems ("larg", "compani"). Scores and rankings are unchanged for all 8 test profiles.
- Mobile: the three tabs share the width instead of the last one being cut off.
- Inside claude.ai, the log and database downloads use the page's downloads permission.
- The built-in database label no longer says "27 schemes"; the count and dates come from the data.
