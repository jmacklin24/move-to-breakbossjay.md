# Moving 3 tasks from BBFC2 to BreakBossJay

Written 12/22 (evening, ET). Moves:

1. **Break Boss CS sweep (every 2 hours)**: a local task on BBFC2
2. **Bailee owner board refresh (daily 10:00 AM ET)**: a local task on BBFC2
3. **Daily Break Pull**: a scheduled task in the Claude app that requires BBFC2

Nothing has been changed yet. The cloud session can't reach BBFC2 or BreakBossJay: BBFC2's sessions don't accept messages from other sessions, and BreakBossJay's folder isn't offered to cloud sessions. So the two local tasks have to be packaged on BBFC2 and set up on BreakBossJay, the same way as the TikTok audit.

**Do it in one sitting, in this order.** The CS sweep keeps records of what it has already handled. If BBFC2 keeps sweeping after the files are copied, BreakBossJay's copy falls behind and could handle the same customers again.

---

## Step 1: on BBFC2, package the two local tasks (about 10 min)

In the Claude app on BBFC2, open the **Code** tab, choose `C:\Users\break\.claude` as the project folder and paste:

```text
Package two of my scheduled tasks so they can move to my office PC, BreakBossJay. Don't pause, change, run or delete anything on this computer.

1. Read these in full: scheduled-tasks\break-boss-cs-sweep\SKILL.md, break-boss\cs\SKILL-cs-sweep.md, break-boss\cs\POLICY.md, scheduled-tasks\bailee-owner-board-refresh\SKILL.md and its tools\board.mjs. List every file, folder, MCP server and browser each task uses. For the Bailee board, include the working folder it runs in and where "board.mjs commit" keeps its good copies.

2. Copy these into a new folder, then zip it as OneDrive\Break Boss Move\break-boss-cs-bailee-move-<today's date>.zip:
   - break-boss\cs\ (the whole folder, including policy.json and any record or ledger files)
   - scheduled-tasks\break-boss-cs-sweep\
   - scheduled-tasks\bailee-owner-board-refresh\ (including tools\)
   - the Bailee board's working files from step 1
   - mcp-servers.json, holding only the playwright-cs entry from .claude.json and any other MCP server either task needs
   Leave out browser profiles (edge-profile-cs and any other profile folder), .playwright-mcp output and snapshots, cookies, tokens, .env files, and anything holding a password or key. Before zipping, scan the copy for passwords, tokens and keys. If you find one, leave that file out and tell me which file it was.

3. Write OneDrive\Break Boss Move\MOVE-CS-AND-BAILEE-TO-BREAKBOSSJAY.md with: what's in the zip; when it was made; what each task needs on the new computer (MCP servers, which browser profile and which shop it must be signed in to, the Chrome profile for Bailee's shop, the Slack DM it posts to); and the setup steps.

4. Tell me the zip's name and size, what you left out and why, and the exact time the CS records were copied.
```

**Right after it finishes:** open **Scheduled** in the app on BBFC2 and turn off **break-boss-cs-sweep**. Don't delete it. This keeps its records the same as the copy you just made.

---

## Step 2: on BreakBossJay, set up both tasks (about 20 min)

Wait until OneDrive shows the new zip on BreakBossJay. Then, in the Claude app there, open the **Code** tab, choose `C:\Users\break\.claude` as the project folder and paste:

```text
Set up two Break Boss scheduled tasks that are moving here from my other computer, BBFC2. The files are in OneDrive\Break Boss Move\: the newest break-boss-cs-bailee-move-*.zip and MOVE-CS-AND-BAILEE-TO-BREAKBOSSJAY.md. Read the guide first.

1. Unzip to a temporary folder. Copy break-boss\cs\ to %USERPROFILE%\.claude\break-boss\cs\. If that folder already exists, stop and ask me.

2. MCP: show me the playwright-cs entry you would add to %USERPROFILE%\.claude.json, and add it only after I say yes. Its Edge profile (edge-profile-cs) starts empty on this computer. Open it once so I can sign in myself. Never type a password or code. Make sure it doesn't share an Edge profile with the TikTok audit or the Juice bridge and executor.

3. Recreate both scheduled tasks with the same names, prompts and schedules as their SKILL.md files: break-boss-cs-sweep every 2 hours, and bailee-owner-board-refresh daily at 10:00 AM ET. Set both to run on this computer and leave both turned OFF.

4. Bailee board: list the connected Chrome browsers and find the one on THIS computer whose TikTok Seller Center header shows BreakBossBailee. If there isn't one, tell me to sign in to Bailee's shop in a Chrome profile here with Claude in Chrome connected, and wait. Then show me the change to the task's browser deviceId (now d9071ed8-c9a9-4982-9f9b-cfd79f9fa2d8, which is on BBFC2) and make it only after I say yes.

5. Don't run either task yet and don't post anywhere. Tell me what's ready and what's still waiting on me.
```

What you'll need to do yourself during this step:
- Sign in to the shop the CS sweep checks, in the Edge window it opens. Don't let Edge save the password.
- Sign in to Bailee's shop (BreakBossBailee) in a Chrome profile on BreakBossJay that has Claude in Chrome connected.

---

## Step 3: switch over

1. **On BBFC2:** in **Scheduled**, turn off **bailee-owner-board-refresh** (the CS sweep is already off from Step 1). Don't delete either one.
2. **On BreakBossJay:** in **Scheduled**, turn both tasks on and click **Run now** on each once while you're at the PC.
   - When a permission prompt appears, choose **always allow**. BreakBossJay's Juice runs keep stopping at "Approve or deny Bash" prompts, and these tasks will stop the same way if nobody is there.
3. Check the results:
   - The CS sweep posts only to Jessica's Slack DM, and only when its mode allows it.
   - The Bailee owner board shows today's refresh time.

If either one fails on BreakBossJay, turn it off there and back on at BBFC2 until it's fixed.

---

## Step 4: Daily Break Pull (2 min, any time)

This one has no files to move. It's a scheduled task in the Claude app that's set to require BBFC2. Yesterday it ran 5 hours late (12:40 PM instead of 7:45 AM) because BBFC2 was off.

1. In the Claude app, open the **Daily Break Pull** scheduled task's settings.
2. Change the computer it requires from **BBFC2** to **BreakBossJay**.
3. Make sure the browsers it reads on BreakBossJay are signed in to the same shops it used on BBFC2. If you're not sure which ones, its last run lists them.

I can't make this change from the cloud session. The tools there can change a task's name, schedule, prompt and on/off state, but not which computer it requires.

---

## After the move

- On BBFC2, keep the turned-off copies for a week, then delete them once BreakBossJay's have run cleanly.
- The DYMO price stickers stay on BBFC2 because they need the printer.
- If the TikTok audit is also working on BreakBossJay by then, turn off the BBFC2 copy of that too.
