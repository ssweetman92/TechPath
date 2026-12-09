# TechPath 2.0 — deployment
1. Extract the ZIP. Create a public repository at https://github.com/new (suggested name techpath2027).
2. Upload the extracted contents at repository root, including hidden .github and .nojekyll. GitHub web upload may omit hidden files; use git or create the workflow file manually if needed.
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Open https://YOUR-USERNAME.github.io/techpath2027/ after deployment succeeds.
5. On iPhone open in Safari > Share > Add to Home Screen. Desktop: browser install option if available.

## Updates and data
Keep the same URL and export JSON before updates. Data is local, not synced. v1 storage key retained; existing task IDs unchanged. Settings supports merge, replace and previous snapshot. Offline shell requires initial successful online visit; external courses require internet. Update prompt appears when a new service worker is waiting. Increment CACHE in sw.js for future releases.

## Testing
Run npm install, npx playwright install chromium, npm test. GitHub Actions runs the included smoke tests on pushes. Manual regression checklist in TESTING.md. Syntax checks performed; browser tests not run in this environment.

## Limitations
Daily planner uses remaining timed work and current date, not a full calendar of holidays. Unknown durations excluded. Course edits/reordering affect planner, not original baseline schedule. Timer records whole minutes capped at remaining task time. Calendar events are all-day. PDF via browser print. Backup merge is local, not cross-device sync. Official exam booking is manual. Some resource links are search/provider pages. No exam purchases made. 

## Version 2.1 — Schedule manager
Open Schedule manager to remove or skip topics or entire pathways. Restore any excluded topic without losing notes or progress. Active schedule, daily planner and calendar export omit excluded work. Original roadmap and baseline analytics remain reference figures. Qualification targets are not automatically removed. Export a backup before updating; upload files to the same repository and activate the update when offered.
