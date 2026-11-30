# TODO

Working task list for **proper-distance-running-training-guidance**. Read this at the start of a work session and keep it current as work completes - check items off with a date, add follow-ups as they surface. Stale TODOs are worse than none. Security debt (if any) is tracked separately in `SECURITY-DEBT.md`.

---

## ✍️ Content refill (loop content-refill; nobler-os docs/LOOPS.md)
- [x] 2026-11-15 Pat: review 1 loop-drafted guide page(s) ("Running form and cadence, and how thin the evidence for form coaching is"), then `cd ~/coding/achilles/frontend-next && npm run sync:guides`; add each /guides/<slug> to prerendered_paths in achilles terraform/cloudfront.tf (prerenderRoutes.drift.test.ts fails otherwise); commit, push; from ~/coding/achilles `./scripts/deploy.sh frontend-next` (no infra apply: that list feeds only the off-by-default Vite rollback router) - pages: concepts/running-form-and-cadence.md ✅ 2026-11-30 refs checked in PubMed/Crossref (Larson, Daoud, Heiderscheit claims corrected, DOIs added); vendored to achilles, deploy on the train.
- [x] 2026-11-15 Pat: review 1 loop-drafted guide page(s) ("Running in heat, humidity and altitude: pace adjustment and acclimatization"), then `cd ~/coding/achilles/frontend-next && npm run sync:guides`; add each /guides/<slug> to prerendered_paths in achilles terraform/cloudfront.tf (prerenderRoutes.drift.test.ts fails otherwise); commit, push; from ~/coding/achilles `./scripts/deploy.sh frontend-next` (no infra apply: that list feeds only the off-by-default Vite rollback router) - pages: fundamentals/heat-humidity-altitude.md ✏️ 2026-11-08 re-dated in triage. ✅ 2026-11-30 refs checked (Ely, Wehrlin, Levine figures added, DOIs added); vendored to achilles, deploy on the train.
- [x] 2026-10-31 Pat: `systems/hansons.md` reviewed + landed 2026-10-31; re-vendor: `cd ~/coding/achilles/frontend-next && npm run sync:guides`, add its /guides path to `prerendered_paths` (terraform/cloudfront.tf), push, `./scripts/deploy.sh frontend-next`. ✅ 2026-11-08 already vendored and live: achilles.fit/guides/hansons returns 200, in prerendered_paths.
- [x] ~~2026-10-30 review + vendor `systems/pfitzinger.md`~~ ✅ live at achilles.fit/guides/pfitzinger (achilles 9db2931; checked 200 on 2026-10-31).

## Open

### 🟠 Discoverability (added 2026-08-31)

- [ ] **Upload the social preview image.** A 1280x640 card is rendered at
      `/tmp/claude-1000/-home-plw-coding/4ffb6de8-198a-4962-8a8b-1f54e9ab4159/scratchpad/social/proper-distance-running-training-guidance-social-1280x640-31AUG2026.png`.
      Upload via **Settings → General → Social preview** (not exposed by the GitHub API).
- [x] ✅ 2026-10-17 (already pushed, commit 3ae26b2) **Commit and push the new `LICENSE` (CC BY 4.0) and the README header.** Until they land,
      GitHub shows the repo as unlicensed and the README carries no badges or branding. CC BY
      rather than MIT because this repo is 97k words of prose and zero code files.
- [x] ~~Set GitHub topics~~ ✅ done 2026-08-31 (14 topics: running, marathon, vdot, heart-rate-zones, ...)

### 🔴 Needs Patrick

- [x] ~~Sign off on the Boston 2013 note in `ABOUT.md`~~ ✅ done 2026-07-14 (Patrick wrote it: he and his brother finished before the bombs; learned of it on an airport TV; #BostonStrong)
- [ ] **Fill in the three unnamed marathons.** `plw-portfolio`'s `manualData.ts` lists five marathons but only names Boston 2013. Names, dates, and times would let `ABOUT.md` show the full progression.
- [ ] **Consider back-porting the corrected data to `plw-portfolio`.** The 15K/20K entries in `manualData.ts` sit in a `PERSONAL_RECORDS` array but are not all-out efforts. The portfolio presents them as PRs with no caveat; `ABOUT.md` now footnotes them.

### 🟠 Content

- [ ] Add a **masters/aging** page (training past 40: recovery, strength, realistic expectations).
- [x] ✅ 2026-11-24 Add a **heat, humidity, and altitude** page - drafted (fundamentals/heat-humidity-altitude.md); review tracked under Content refill above.
- [x] ✅ 2026-11-24 Add a **running form and cadence** page - drafted (concepts/running-form-and-cadence.md); review tracked under Content refill above.
- [ ] Consider a **women's-specific** section (menstrual cycle and training, RED-S, bone health). Needs real sourcing or it should not ship.
- [x] ✅ 2026-11-24 (done 2026-10-31) **Pfitzinger** and **Hansons** added to `systems/` and live at achilles.fit/guides.

### 🟡 Polish

- [ ] Single-source-of-truth problem: the author's VDOT figures now appear in `ABOUT.md`, `fundamentals/aerobic-system.md`, `concepts/easy-hard.md`, `systems/jack-daniels.md`, and `reference/vdot-and-pace-tables.md`. If one changes they all must. Consider a script that regenerates them.
- [x] ✅ 2026-10-17 Cross-check that every `**Next:**` link resolves now that the file set has grown. `scripts/check_next_links.py`: 32 links, 0 broken. Note: 8 pages (templates 5K/10K/half/marathon intermediate, periodization-guide, heart-rate-zones-table, comparison) have no `**Next:**` line at all; left as is.
- [ ] Decide whether the "Companion YouTube Series" is real. It was promised in the old README with no links for the life of the repo; the promise has been removed rather than left dangling. Re-add only if the videos exist.

---

## Done

- [x] ~~Cite the author's credentials: `ABOUT.md` with Boston splits, PR ladder, and the VDOT-gap thesis; byline in `README.md`; worked examples woven into the aerobic-system, easy/hard, and Jack Daniels pages~~ ✅ done 2026-07-14
- [x] ~~Add missing core topics: strength training, injury prevention, fueling and nutrition, race-day execution~~ ✅ done 2026-07-14
- [x] ~~Add inline VDOT and pace tables so the guide is self-contained (computed from Daniels-Gilbert, verified against published anchors, not copied from the book)~~ ✅ done 2026-07-14
- [x] ~~Add beginner and advanced variants of all four training plans~~ ✅ done 2026-07-14
- [x] ~~Add glossary, FAQ, and a training-log template; rewrite README as a real index~~ ✅ done 2026-07-14
- [x] ~~**Fix the plan-mileage bug.** All four original plans stated weekly totals that did not match the workouts under them, always understating (18-wk marathon Week 16 was labelled "55 miles - PEAK" and prescribed 68). Corrected 54 week headings, regenerated every Weekly Mileage Progression table and `**Weekly Mileage:**` header, and added an "If This Is More Volume Than You Want" scaling section to each of the four. All 12 plans now pass an automated day-sum check.~~ ✅ done 2026-07-14
- [x] ~~Footnote the 15K and 20K on the PR ladder as non-all-out efforts (Patrick does not race those distances often), so the VDOT dip is not read as a fitness gap~~ ✅ done 2026-07-14
