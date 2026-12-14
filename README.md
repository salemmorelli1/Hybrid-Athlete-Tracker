# Hybrid Athlete / Training HQ

A self-contained 12-week workout, running, nutrition and recovery tracker based on the supplied Workout Plan.xlsx. No backend, API key, build system, or external JavaScript library is required.

## Publish to GitHub Pages

1. Create a new repository (for example `hybrid-athlete-tracker`). Use a non-identifying name if you prefer privacy.
2. Upload `index.html` and `.nojekyll` to the repository root. You may also upload this README and `.gitignore`. Commit to `main`.
3. Open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, branch `main`, folder `/(root)`, and click **Save**.
4. Open the URL shown in Pages after GitHub finishes deploying.
5. Bookmark the site. Use the same browser profile and site address for daily records.

Only the blank template, reference workouts, baseline/target metrics and nutrition plan are embedded in the HTML. The site code is public if deployed as a public Pages site. Do not commit exported Excel trackers or JSON backups. No records are sent to GitHub by this application. Author metadata has been removed from the embedded workbook copy.

## Daily workflow

- Select your Monday start date, week and day (the default start date matches the workbook).
- Open **Daily log**. Enter actual weight, calories/macros, sleep, resting heart rate, fatigue, soreness, pain, hunger and extra training when available. Enter actual run distance/time, interval splits, terrain, effort and completion. Record the load, repetitions and RIR for working sets. Leave unmeasured values blank.
- Use **Meals & food** to inspect the workbook's ingredient portions, enter weighed portions, and optionally replace your daily macro totals with calculated values. Nutrition values are estimates, not measured laboratory values.
- Click **Publish / save daily log**. This saves the entry to the current browser. Tick **Download updated Excel on save** to generate a cumulative workbook immediately after saving.
- Use **Overview** to monitor the weekly summary and trends; **Training plan** for the 12-week prescriptions and reference information.
- On Sunday, open **Sunday review** and complete its structured feedback. Recommendations are transparent, conservative rules, not an AI diagnosis or a substitute for clinical advice. They never silently change a prescription.
- Under **Export & backup**, download the populated Excel workbook and a JSON backup. Open the Excel file in Excel to recalculate the dashboard. Restore JSON to transfer records to another browser/device.

## Important data limitations

GitHub Pages is static hosting. Publishing the form updates browser-local data, not the repository, an existing Excel file on disk, or a cloud database. Excel export generates a new cumulative copy of the original workbook with saved entries mapped to its existing log cells. It is not a two-way Excel sync: edits made directly in exported Excel do not flow back into the web app. For ongoing use, make the website the data-entry source of truth and keep regular private backups. Local storage can be cleared by browser settings, profile changes or private browsing. Cross-device synchronization would require a separate authenticated backend.

The included workbook copy retains all 21 sheets and the original 2,071 formulas. It has no sample actual entries. The application has been exercised with headless Chromium and mock browser storage, including an all-12-week export fixture, ZIP integrity checks, and formula comparison against the input workbook. Live deployment and native Excel recalculation were not tested here.
