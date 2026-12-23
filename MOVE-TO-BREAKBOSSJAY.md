# Moving the daily TikTok audit to the breakbossjay computer

Written 2026-12-20 on BBFC2, because BBFC2 is often turned off and the audit only runs while that PC and the Claude app are on. James chose to move it.

Only the **daily TikTok listing audit** moves. The DYMO print watcher, the sticker task and the customer-service checks stay on BBFC2 for now (the DYMO jobs need the printer plugged into whichever PC runs them).

## What's in the zip

`break-boss-audit-move-2026-12-20.zip` (contents refreshed 12/22) holds:
- `break-boss\` with `scripts\`, `rules.json`, `TRACKER.md`, `LESSONS.md`, `audits\` (incl. `history.csv`), `data\`, and this guide. It leaves out `cs\` and `buy-engine\`, which the audit doesn't use.
- `scheduled-task\SKILL.md`: the audit's stored prompt, as it runs on BBFC2.

## Steps on breakbossjay (James, about 15 minutes)

1. Install the **Claude desktop app** and sign in with the same Claude account.
2. Get the zip onto breakbossjay (OneDrive folder `Break Boss Move`, or a USB stick) and unzip it anywhere, e.g. Downloads.
3. Open the Claude app's **Code** tab, pick your user folder's `.claude` folder as the project folder, and paste the prompt below.
4. When Claude opens the audit's own Edge window on the TikTok login page, **sign in to BreakBoss in that window**, press Continue, finish any code or puzzle, and wait for the product list. Don't save the password in that window.
5. Leave that Edge window open. Once the first audit there works, tell Claude on BBFC2 to pause the BBFC2 copy of the task, so the two copies don't each keep their own tracker.

## Prompt to paste into Claude on breakbossjay

> Set up the Break Boss daily TikTok audit on this computer. The files are in the zip I unzipped at <FOLDER>. Read `break-boss\MOVE-TO-BREAKBOSSJAY.md` there first.
> 1. Copy the `break-boss` folder to `%USERPROFILE%\.claude\break-boss`.
> 2. Make sure Node.js is installed (`C:\Program Files\nodejs\node.exe`; if not, tell me to install the LTS from nodejs.org). Install Playwright MCP with `npm.cmd install -g @playwright/mcp` in the Terminal panel.
> 3. Add an MCP server named `playwright` to `%USERPROFILE%\.claude.json`: command = node.exe, args = the global `@playwright\mcp\cli.js`, `--browser msedge --user-data-dir %USERPROFILE%\.playwright-mcp\edge-profile --output-dir %USERPROFILE%\.playwright-mcp\output` (real paths, not variables). Ask me before changing the file, and tell me to restart the app afterwards.
> 4. Recreate the scheduled task `break-boss-tiktok-daily-audit` from `scheduled-task\SKILL.md`, daily at 9:15 AM, with every `C:\Users\break` path changed to this computer's user folder.
> 5. Open https://seller-us.tiktok.com/product/manage?shop_region=US in the `playwright` browser and wait for me to sign in. Don't read or snapshot the login page (Edge autofill puts the password in it); check sign-in only with the product list API. Then confirm the shop is BreakBoss and run the audit once by hand.
> 6. Add a dated line to TRACKER.md (R1) saying the audit now runs on breakbossjay.

## Things to know

- On BBFC2 the audit was blocked every day from 11/25 (still blocked 12/22) because its Edge window was signed out. The last good audit is `audits\2026-11-24-audit.json`, so the first run on breakbossjay diffs against 11/24 and lumps all the changes since then together. Check `created`/`updated` times to say when each change happened.
- The scheduled prompt says to read `scripts\pull-tiktok-details.js` and pass it to `browser_evaluate`; it saves to `.playwright-mcp\output\tiktok-details-<date>.json`, which then gets copied to `break-boss\data\`.
- The breakbossjay sign-in usually lasts about a week or more. When it expires, the run stops at the login page and notes BLOCKED in R1.
