# AnoMech Dancing Mad

Play Dancing Mad **P5 Full phase** with friends, or practice any phase or the entire fight solo. Pick **one** of the two options below. Both work without installing the original AnoMech or running PowerShell.

## Offline on Windows

1. [Download the offline simulator for Windows x64](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/download/offline-v0.5.3.14/AnoMechDancingMadOffline.exe).
2. You'll need an updated FFXIV installation, XIVLauncher with Dalamud and a saved combat gearset. Run the regular game through XIVLauncher once after a patch.
3. Open `AnoMechDancingMadOffline.exe`. The simulator opens in an inn without a game login. Use **Switch job / character** to change gearsets.

The offline app is unsigned and updates manually. [Release notes, setup guide and offline source](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/tag/offline-v0.5.3.14).

## Install in Dalamud

1. Type `/xlsettings` in game and open **Experimental**.
2. Paste this URL under **Custom Plugin Repositories**.

   ```text
   https://raw.githubusercontent.com/stephenjd2-spec/AnoMech-Dancing-Mad/main/pluginmaster.json
   ```

3. Click **+**, make sure the repository is enabled and save.
4. Type `/xlplugins`, search for **AnoMech Dancing Mad** and click **Install**.

## Practice

If you installed through Dalamud, go to an inn room and type `/anomech`. In either version, open **Dancing Mad**.

- For one solo pull, choose **Full fight · P1–P5**. The simulator moves through all five phases automatically. **Restart** always returns to P1, and P5 checkpoints are skipped.
- To work on one phase, choose P1 through P5 and select **Full phase**. Pick P5 this way in solo practice to use checkpoints.

For solo practice, choose your role and press **Start**.

### P5 multiplayer

1. Everyone should use the same 0.5.3.14 build. Use the offline app together or use the Dalamud plugin together.
2. One player opens **Multiplayer**, clicks **Host** and shares the session code.
3. Friends open **Multiplayer**, enter the code and click **Join**.
4. In **Party**, each player clicks **Take** beside their role. Bots fill the open seats.
5. The host picks **Dancing Mad → P5 Full phase** and clicks **Start**.

**Full fight · P1–P5**, checkpoints, coaching and **Practice damage** are solo options. Starting P5 again in multiplayer takes the group back to the start of P5.

### Solo practice

Match your job to your selected role. In Settings, turn on **Resolve your own actions** before starting. You can use both **Mitigation assist** and **DPS pace** in the full-phase window with practice damage off.

- **Mitigation assist** shows the ability, target and countdown for your role. Press the button yourself when it says **NOW**. The other seven seats handle their own assignments.
- **Practice damage (tanks and healers)** lets you practice healing and staying alive. Turn **God mode** off. Leave **Missed mitigation kills me** off to let HP, shields and mitigation determine survival. Turn it on for strict checks.
- **Show pass/fail results** reports unexpected overlaps, including which bot’s AoE hit you. Assigned stacks are allowed. Feedback works in God mode and with damage off.

### Tank order and bot mitigation

The simulator uses the Ikuya v6.4 plan. If you play H1, the H2 bot covers H2. The same rule applies to the other roles. Check the party list for buffs, debuffs and shields. Healing numbers show the amount before overhealing.

**Use sheet tank order** gives first invulnerability priority to WAR, then DRK, GNB and PLD. This sets the P3 order and the opening Reprisal in P4. Turn it off to choose manually. Dark Knight’s plan includes The Blackest Night, Oblation, Dark Mind and Living Dead.

### Kefkabin P5 Full phase

Bots follow the [Kefkabin P5 raidplan](https://raidplan.io/plan/3wODYtApXBtYAdu0#28). Select **Diamond Waymarks** to follow the calls below.

- **Fell Forces** groups tanks north, healers southwest and DPS southeast.
- **Maddening Orchestra** puts D1 and D3 west, D2 and D4 east. H1 and H2 start south. After the first Holy wave, the three players who missed it move in to bait the next one.
- **Kefkabin tank order (OT first Holy)** is on by default and overrides the sheet order only in P5. MT starts with Kefka. OT takes the first Surprise Holy with an invulnerability, then MT takes the second. The second Holy tank uses **Provoke from 2:39.92 to 2:44.92**. Turn off Kefkabin tank order to use the sheet or choose manually.
- **Stray Entropy** puts tanks and melee close to the boss. Healers and ranged spread near the wall.
- **Forsaken** always starts south at C. Follow **C → 4 → 1 → 2 → 3** clockwise. Hold each stack until the next orange marker appears. The targets and disappearing tiles still vary. If east falls early, the simulator allows a narrow crossing halfway between the holes from 2 to 3. This is a practice allowance and may be blocked in the live fight.

### DPS pace

Enable **Resolve your own actions** in Settings and turn on **DPS pace** in a full phase. The clock starts when you can target the boss. Waiting to attack counts against your pace.

All five phases use job targets based on rDPS for that phase. [FF Logs rDPS](https://www.fflogs.com/help/rdps) credits you for damage your buffs add to teammates and subtracts damage you gain from their buffs. The simulator estimates your personal damage using replay averages and action potencies. It approximates pets and buffs and cannot assign raid buff credit precisely. Treat the comparison as a practice guide, especially on jobs that buff the party. The meter never changes the timeline or kills you.

For **Dancing Mad → P5 → Full phase**, expand **Minute targets** and choose a goal.

- **Average** (default) estimates the average P5 rDPS for your job in the FF Logs sample.
- **Median** uses the middle result. **Best** uses the highest recorded result in that sample.
- **Party share** uses your job's share of the party requirement, weighted by P5 median rDPS.

At 1, 2 and 3 minutes and at the end of P5, compare your DPS since Kefka became targetable with your target over the same time. During the phase, the meter also shows the DPS needed for the time left. A checkpoint retry restores your progress up to that checkpoint.

Only the party has a clear requirement. Kefka has 56,943,803 HP and the simulator gives you 220.36 seconds to deal that damage, or about **258,400 party DPS**. The eight clears used for timing averaged 263,724 party DPS. The fastest of those eight reached 268,456. A job's minimum is the lowest rDPS observed in the sample. You can clear below your personal goal if the party makes up the difference.

#### Example DPS goals for all 21 jobs

These **Party share** targets use each job's median rDPS for that phase divided by the sum of the eight medians, multiplied by the party DPS requirement. Each row uses the default party with that job in its automatic slot. This can duplicate a melee job. The meter recalculates for the actual lineup. Values are rounded to the nearest 100. P3 combines both bosses. Early transitions in recordings can raise practice targets.

| Job | P1 | P2 | P3 | P4 | P5 |
|---|---:|---:|---:|---:|---:|
| **Party** | 242,500 | 254,900 | 255,300 | 259,000 | 258,400 |
| WAR | 24,900 | 26,500 | 27,000 | 27,600 | 28,100 |
| DRK | 24,600 | 25,500 | 26,200 | 27,700 | 27,700 |
| GNB | 25,000 | 25,900 | 27,500 | 26,700 | 28,000 |
| PLD | 25,000 | 25,500 | 26,900 | 26,600 | 27,300 |
| WHM | 21,000 | 22,700 | 20,700 | 20,300 | 18,600 |
| AST | 20,900 | 22,100 | 19,600 | 20,800 | 18,300 |
| SCH | 20,100 | 20,800 | 18,600 | 18,500 | 17,600 |
| SGE | 20,300 | 21,200 | 20,800 | 19,200 | 18,000 |
| MNK | 39,100 | 40,100 | 40,900 | 41,600 | 42,000 |
| DRG | 39,500 | 39,800 | 41,200 | 42,400 | 42,200 |
| NIN | 38,800 | 39,900 | 39,800 | 40,900 | 41,700 |
| RPR | 38,300 | 41,700 | 42,700 | 42,500 | 44,600 |
| VPR | 36,800 | 41,200 | 42,000 | 41,400 | 43,200 |
| SAM | 38,000 | 41,900 | 40,900 | 41,600 | 43,100 |
| BRD | 35,100 | 38,200 | 38,000 | 41,800 | 39,400 |
| DNC | 35,500 | 37,900 | 36,700 | 40,100 | 39,000 |
| MCH | 34,700 | 37,900 | 39,500 | 39,000 | 40,100 |
| BLM | 37,800 | 41,300 | 42,100 | 40,100 | 43,200 |
| SMN | 38,200 | 40,400 | 41,000 | 41,800 | 41,800 |
| RDM | 37,100 | 40,500 | 40,800 | 41,400 | 41,600 |
| PCT | 37,700 | 40,100 | 40,600 | 41,000 | 42,100 |

#### rDPS data sources

FF Logs phase statistics for all jobs in the two weeks ending December 23, 2026 (7.51 Standard) · [P1](https://www.fflogs.com/zone/statistics/76?boss=1085&phase=1&class=Any&kills=2&dpstype=rdps&dataset=50) · [P2](https://www.fflogs.com/zone/statistics/76?boss=1085&phase=2&class=Any&kills=2&dpstype=rdps&dataset=50) · [P3](https://www.fflogs.com/zone/statistics/76?boss=1085&phase=3&class=Any&kills=2&dpstype=rdps&dataset=50) · [P4](https://www.fflogs.com/zone/statistics/76?boss=1085&phase=4&class=Any&kills=2&dpstype=rdps&dataset=50) · [P5](https://www.fflogs.com/zone/statistics/76?boss=1085&phase=5&class=Any&kills=2&dpstype=rdps&dataset=50)

The P5 sample covered 7,563 parses. Average uses trapezoidal interpolation across the published percentiles (0, 10, 20, 25, 30, 40, 50, 60, 70, 75, 80, 90, 95, 99 and 100).

Minute targets use eight P5 clears lasting 212–219 seconds, with 2–8 samples per job. At each minute, we divided each player's cumulative rDPS by their full P5 rDPS, excluding limit breaks. The simulator averages these ratios by job and interpolates cumulative damage between targets. These small samples approximate when each job contributes damage.

[Clear 1](https://www.fflogs.com/reports/hFP1dwYxHvqc7zpV?fight=7&phase=5&type=damage-done) · [Clear 2](https://www.fflogs.com/reports/MbwCqJQaB3fgVPyY?fight=last&phase=5&type=damage-done) · [Clear 3](https://www.fflogs.com/reports/JHVRWamjFtKL6vAq?fight=last&phase=5&type=damage-done) · [Clear 4](https://www.fflogs.com/reports/MHymFB6j34WnaLRk?fight=3&phase=5&type=damage-done) · [Clear 5](https://www.fflogs.com/reports/mTCfbgWN7k3Z4HjY?fight=5&phase=5&type=damage-done) · [Clear 6](https://www.fflogs.com/reports/KHY2nGdhRv4PmkXc?fight=8&phase=5&type=damage-done) · [Clear 7](https://www.fflogs.com/reports/Btdbr9DvA6HWNhyC?fight=50&phase=5&type=damage-done) · [Clear 8](https://www.fflogs.com/reports/PzFCvfQmMgKVWBAX?fight=17&phase=5&type=damage-done)

### Music and fight timings

Turn off **Suppress scenario BGM** in AnoMech to hear the music. If your game music is muted, check **Play music in full phases when BGM is muted**. P1 and P5 have about ten seconds of silence at the start. Keep sound effects and voices enabled in FFXIV to hear them.

For timings, [download the mitigation guide](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/raw/refs/heads/main/Mitigation.html) and open it in a browser. The simulator uses a recorded timeline. P5 bots adapt to the assignments each pull. Level 100 bots use estimated item level 790 HP. Damage and co-healing are estimates.

## P5 checkpoints

Select **Dancing Mad → P5 Full phase** and turn on **P5 checkpoints**. Keep **God mode** off. A death in single-player practice returns the party to the last checkpoint automatically, even with Auto-restart off. Turn on **Practice damage** as a healer or tank for healing and mitigation practice.

There are 12 checkpoints after the start, up to Forsaken. A three-second countdown leads back to the saved section. The party resumes with its HP, shields, effects, mitigation checks, bot actions and DPS progress. Personal cooldowns and job gauges start fresh. The final enrage ends the attempt.

**Exaflares** always start northwest, then alternate sides. The lane pairs vary. A retry from the Exaflares checkpoint or earlier rolls new lanes while preserving the other assignments. A fixed seed keeps the same lanes. Each wall has six orders, giving 36 combinations. Individual waves can repeat.

Press **Restart** to roll a fresh pull from the beginning. Flood, Fell Forces targets, both Orchestra draws, Celestriad and Forsaken hazards can vary. The second Holy wave targets the three closest players. Individual debuffs can repeat.

## Death recap

Click **Death recap**, click the link in the death message or type `/ano recap`. Select a party member and a death, then hover an event for HP changes, mitigation, absorbs, overhealing and statuses. **Copy recap** copies the last ten visible events. God mode records lethal mistakes without forcing a reset.

The last 64 simulated deaths stay in memory across restarts until the plugin closes. Full damage numbers require Practice damage. A mechanic that kills directly shows its cause.

## Switching from another version

If you already have another version of AnoMech, disable it in `/xlplugins` before enabling this one. You can leave it installed. The two versions share commands and have separate settings. For multiplayer, everyone needs the same build.

The old `AnoMech-Dancing-Mad.zip` is the legacy manual patch for AnoMech 0.5.3.0. Keep your original backup if you used it. The new Dalamud installation is independent.

## Source and credits

This is an independent community build of [AnoMech by Anomek](https://github.com/anomek/AnoMech) based on revision `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Version 0.5.3.14 includes multiplayer P5, solo full fight and individual phase practice, role-based damage, healing, mitigation, feedback and a separate Dalamud plugin ID.

[Source for 0.5.3.14](./AnoMechDancingMad-0.5.3.14-source.zip) · [AGPL-3.0-or-later](./LICENSE.md) · [Third-party notices](./NOTICE.txt)

To build from source, extract the source archive and use the .NET 10 SDK with the Dalamud API 15 development files installed.

```text
dotnet build AnoMech/AnoMech.csproj -c Release -p:DebugType=None -p:DebugSymbols=false
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~IkuyaMit|FullyQualifiedName~MitigationAssist|FullyQualifiedName~DeathRecap|FullyQualifiedName~FullPhase|FullyQualifiedName~FullFight|FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~SupportTimelineTests|FullyQualifiedName~PracticeHud|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```

## Dancing Mad practice guide

In either app, open **Dancing Mad** and choose how to practice with bots.

- **Full fight · P1–P5** runs all five phases in one solo pull. **Restart** takes you back to P1. The simulator skips P5 checkpoints for this run.
- To repeat one phase, pick P1 through P5 and choose **Full phase**. Choose P5 this way to use checkpoints.

For solo practice, select your role and open **Practice tools**. For multiplayer, the host selects **P5 Full phase** and everyone takes a seat in **Party**. Coaching, practice damage and checkpoints are solo options.

Match your job to your seat. Turn on **Resolve your own actions** so the sim can track casts. Tanks and healers should also enable **Practice damage**. Leave **Missed mitigation kills me** unchecked to feel the damage from a missed cooldown without forcing a death.

### Move the DPS meter and rotation coach

Select **Pop out DPS** or **Pop out rotation** in the main panel. You can use either window or both. Drag a title bar to move a window and drag a corner to resize it. Click **X**, **Dock DPS** or **Dock rotation** to return that section to the main panel. The sim remembers which sections you pop out.

### Hotbar timers

In a solo **Full phase**, turn on either timer or both.

- Under **Rotation coach**, check **Highlight rotation on hotbar** to follow the next action in your cast reference.
- Under **Mitigation assist**, check **Highlight mitigation on hotbar** to follow your own assignments on the mitigation sheet.

Blue marks the next rotation action. Gold marks mitigation. With both enabled, the sheet takes priority for your assigned actions. The timer appears on the visible action button. Macros are skipped. Press the button yourself when it says **NOW**. Timers work with the rotation panel docked or popped out. Both are off by default and disabled in **Exam mode**.

### Your ability effects

In **Settings**, leave **Resolve your own actions** on. **Show my ground effects** adds a colored outline and countdown where you place Asylum, Sacred Soil, Earthly Star and other lasting fields. The timer follows the practice clock, including pauses and slow motion.

**Show all my battle effects in practice** temporarily enables your own battle visuals during each pull. Stop the pull to restore your previous setting. Both display options start enabled. You can turn the outlines off separately.

### Good boy coach

In a solo **Full phase**, enable **Resolve your own actions**, then turn on **Mitigation assist** and **Good boy coach**. Before starting a pull, select **Preview banner** to see the message. By default, a pink **Good boy!** banner with hearts appears at the center of your screen when you land an assigned mitigation on the correct target in time for its next use. Follow the on-screen timer for the exact press. Practice damage adds setup checks for abilities such as Deployment Tactics.

The banner is silent by default. Turn on **Play praise voice** for a short, AI-generated female voice saying “Good boy!” and use **Preview praise** to hear it before a pull. Enable **Call out upcoming mits** separately for reminders using the Windows voice. Use **Test callout** to check the volume. Set **Coach volume** to zero for captions only. This optional mode is off by default and stays silent in Exam mode.

Each **Good boy!** earns **10 points**, even with the voice muted. Previews, reminders and Exam mode award no points.

Open **Good boy coach** > **Reward shop** to preview 20 unlockable items. Choose **Buy and equip** to spend points. You keep your balance and previous unlocks after updating, and you can switch between owned items for free.

- Under **Colors**, pick from 13 options, including the original pink. The nine new colors are sky blue, cherry red, peach, lime, aqua, midnight blue, hot pink, snow and rainbow.
- Under **Charms**, try **Cat paws** (20 points) or **Kitty face** (50 points). You can still choose hearts, paw prints, stars or crowns.
- Under **Effects**, pick **Paw parade** (80 points) for walking cat prints, or choose rising hearts or shooting stars.

Rewards only change the banner. They leave damage, timing and grades unchanged. Standalone and Dalamud each save your balance, purchases and equipped items in their own local settings.

### Learn a mechanic

- **Sim speed** lets you run at 50%, 75% or 100%. Try the movement at half speed, then practice your cooldown timing at full speed. Native animations, music and player inputs continue at normal speed.
- **Ghost player** shows your role’s projected route and next movements for this pull.
- Turn on **Practice tools → Safe spot overlay**. An outlined bright green ring and countdown mark your estimated spot up to 4.5 seconds before a supported hit. If the spot is off screen, look for its compass direction and distance. The estimate uses predicted AoEs and floor breaks. Baits can move, so check your debuff and the actual positions.
- **P5 patterns and assignments** lets you repeat a specific roll. For example, pick Fire under Celestriad or set the lane order for each Exaflares wall. You can also choose Holy waves, Flood rotation, stack targets and which tiles break. Unset choices and ineligible targets stay random. Start a fresh pull to apply changes. Use **Reset all to random** when you’re ready.

### Practice support

- **Cooldown planner** estimates when each assignment will be ready. Hold means using it now could leave you short for the next hit.
- **Mitigation report** shows what you covered or missed. Check the timing, target and any missing setup. Extra mitigations are flagged for review without a separate penalty.
- **Healing efficiency** breaks down HP restored, overheal, damage absorbed, wasted shields and GCD heals. A fully overhealed direct GCD can be worth reviewing. Shields and regens get separate treatment.
- **Recovery mode** makes a DPS bot go down or a bot miss a party mitigation. As a healer, raise and heal the downed bot. If targeting fails, **Simulate raise** skips the cast and MP cost. As a tank, expect a healer bot to raise them after eight seconds.

### Compare your casts

Open **Rotation, burst and uptime**. **Rotation coach** tracks the next cast, late actions and misses. Open **Rotation details** to compare timings. The allowance is 2.5 seconds either side of the reference. The DPS gap is an estimate against pace. Buff attribution differs from FF Logs.

P5 includes all 21 jobs from FF Logs speed clears ranked [1](https://www.fflogs.com/reports/KxGm43CkayzW9DZX?fight=13&type=casts&phase=5&view=events), [3](https://www.fflogs.com/reports/3KCNG78qzPVTWmhA?fight=8&type=casts&phase=5&view=events), [4](https://www.fflogs.com/reports/MJFfvcmVxTwb49ph?fight=7&type=casts&phase=5&view=events), [6](https://www.fflogs.com/reports/MHymFB6j34WnaLRk?fight=3&type=casts&phase=5&view=events) and [17](https://www.fflogs.com/reports/vb6J49mwLjMtH8qh?fight=8&type=casts&phase=5&view=events) when sampled. Times are rounded to the nearest half second from the first party cast. These clears ended earlier than the sim. Cast reminders stop when the reference ends. Use **Copy log link** to inspect your job’s source.

For P1–4 or a different P5 rotation, copy one job’s casts, one time and action per line, such as `00:02.500 Fast Blade`. Open **Cast reference**, set **Start (s)** to the boss’s targetable time in the log, then choose **Paste casts** and **Use these casts**. Use zero for times already relative to that point.

- **Burst tracking** measures damage and GCDs over 20 seconds from your job’s key cooldown.
- **GCD uptime** counts completed spells and weaponskills, including heals. Base recasts make this approximate when haste or gear changes your speed. Expand the lost GCD count to see idle time by P5 mechanic and its estimated cost at your party-share pace.

### Review the pull

- **Report card** shows available grades for mechanics, DPS, uptime, mitigation and healing.
- **Mistake replay** replays the previous ten seconds on an overhead map. White is you, blue is your assigned route. Scrub through the clip or play it at half speed. Reviewing a clip leaves a live pull running. During a checkpoint retry, open **Previous pull replay**.
- **Consistency** tracks passes and attempts by mechanic for your phase, job and seat.
- **Personal best ghost** compares you with your highest estimated DPS on a clean, fresh 100% run without God mode. A different roll may require a different path.

### Test yourself

Start **Exam mode** with all eight seats filled. Use your own actions and deal damage. Finish the phase without recorded mistakes or missed assignments to pass. Exams use fresh rolls where the phase supports them. God mode, checkpoints, speed changes and coaching prompts are disabled. Tanks and healers get strict checks. P5 scoring ends at the enrage hit. The simulator does not enforce a personal DPS minimum.

**Clear readiness** in **Consistency** appears after three valid exams and averages your last ten at most. A clean pass earns 100. Other attempts earn up to 50 based on how far you got and your mechanic pass rate.
