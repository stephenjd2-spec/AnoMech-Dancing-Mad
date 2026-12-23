# AnoMech Dancing Mad

Practice all five phases of Dancing Mad. Pick **one** of the two options below. Both work without installing the original AnoMech or running PowerShell.

## Offline on Windows

1. [Download the offline simulator for Windows x64](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/download/offline-v0.5.3.5/AnoMechDancingMadOffline.exe).
2. You'll need an updated FFXIV installation, XIVLauncher with Dalamud and a saved combat gearset. Run the regular game through XIVLauncher once after a patch.
3. Open `AnoMechDancingMadOffline.exe`. The simulator opens in an inn without a game login. Use **Switch job / character** to change gearsets.

The offline app is unsigned and updates manually. [Release notes, setup guide and offline source](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/tag/offline-v0.5.3.5).

## Install in Dalamud

1. Type `/xlsettings` in game and open **Experimental**.
2. Paste this URL under **Custom Plugin Repositories**.

   ```text
   https://raw.githubusercontent.com/stephenjd2-spec/AnoMech-Dancing-Mad/main/pluginmaster.json
   ```

3. Click **+**, make sure the repository is enabled and save.
4. Type `/xlplugins`, search for **AnoMech Dancing Mad** and click **Install**.

## Practice

If you installed through Dalamud, go to an inn room and type `/anomech`. In either version, choose **Dancing Mad**, pick a phase from P1 to P5, select **Full phase**, choose your role and start.

### Solo practice

Match your job to your selected role. In Settings, turn on **Resolve your own actions** before starting. You can use both **Mitigation assist** and **DPS pace** in the full-phase window with practice damage off.

- **Mitigation assist** shows the ability, target and countdown for your role. Press the button yourself when it says **NOW**. The other seven seats handle their own assignments.
- **Practice damage (tanks and healers)** lets you practice healing and staying alive. Turn **God mode** off. Leave **Missed mitigation kills me** off to let HP, shields and mitigation determine survival. Turn it on for strict checks.
- **Show pass/fail results** reports unexpected overlaps, including which botâ€™s AoE hit you. Assigned stacks are allowed. Feedback works in God mode and with damage off.

### Tank order and bot mitigation

The simulator uses the Ikuya v6.4 plan. If you play H1, the H2 bot covers H2. The same rule applies to the other roles. Check the party list for buffs, debuffs and shields. Healing numbers show the amount before overhealing.

For P3 through P5, **Use sheet tank order** gives first invulnerability priority to WAR, then DRK, GNB and PLD. This also sets the opening Reprisal in P4. Turn it off to choose the order manually. Dark Knightâ€™s plan includes The Blackest Night, Oblation, Dark Mind and Living Dead. In P5, the tank taking the second invulnerability uses **Provoke on Kefka at 2:39.92â€“2:44.92** (159.92â€“164.92 seconds on the phase timer).

### DPS pace

Enable **DPS pace** and start attacking when the boss becomes targetable. Hover the estimate to see your goal, the party pace and the DPS needed for the time left. **On pace** and **Behind** compare your damage to a job-specific estimate. Lost casts count against your pace.

Only the party has a clear requirement. For all 21 level 100 combat jobs, the simulator estimates your share using the party composition and [FF Logs nDPS statistics](https://www.fflogs.com/zone/statistics/76/?class=Any&dpstype=ndps&kills=2). Damage uses replay averages and potency estimates. Buffs and pets are approximate. The meter never changes the boss timeline or kills you.

#### Example DPS goals for all 21 jobs

These are practice targets with the default party, rounded to the nearest 100 DPS. The meter recalculates for the jobs actually seated. P3 combines damage to both bosses. The phase timers use the available practice windows, so an early transition in a recording can raise the target. You can still clear if another player makes up a shortfall.

| Job | P1 | P2 | P3 | P4 | P5 |
|---|---:|---:|---:|---:|---:|
| **Party** | 242,500 | 254,900 | 255,300 | 259,000 | 258,400 |
| WAR | 27,400 | 28,800 | 28,900 | 29,300 | 29,200 |
| DRK | 26,900 | 28,300 | 28,300 | 28,700 | 28,600 |
| GNB | 27,400 | 28,800 | 28,800 | 29,200 | 29,200 |
| PLD | 26,800 | 28,200 | 28,300 | 28,700 | 28,600 |
| WHM | 21,800 | 22,900 | 22,900 | 23,300 | 23,200 |
| AST | 16,200 | 17,000 | 17,000 | 17,300 | 17,200 |
| SCH | 16,900 | 17,800 | 17,800 | 18,100 | 18,000 |
| SGE | 20,800 | 21,900 | 21,900 | 22,200 | 22,200 |
| MNK | 38,400 | 40,300 | 40,400 | 41,000 | 40,900 |
| DRG | 38,500 | 40,500 | 40,500 | 41,100 | 41,000 |
| NIN | 38,000 | 39,900 | 40,000 | 40,600 | 40,500 |
| RPR | 40,800 | 42,800 | 42,900 | 43,500 | 43,400 |
| VPR | 41,200 | 43,300 | 43,400 | 44,000 | 43,900 |
| SAM | 41,400 | 43,500 | 43,600 | 44,200 | 44,200 |
| BRD | 30,600 | 32,200 | 32,200 | 32,700 | 32,600 |
| DNC | 30,800 | 32,300 | 32,400 | 32,900 | 32,800 |
| MCH | 37,700 | 39,600 | 39,700 | 40,300 | 40,200 |
| BLM | 42,000 | 44,200 | 44,300 | 44,900 | 44,800 |
| SMN | 38,800 | 40,700 | 40,800 | 41,400 | 41,300 |
| RDM | 38,400 | 40,400 | 40,500 | 41,100 | 41,000 |
| PCT | 38,400 | 40,300 | 40,400 | 41,000 | 40,900 |

### Music and fight timings

Turn off **Suppress scenario BGM** in AnoMech to hear the music. If your game music is muted, check **Play music in full phases when BGM is muted**. P1 and P5 have about ten seconds of silence at the start. Keep sound effects and voices enabled in FFXIV to hear them.

For timings, [download the mitigation guide](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/raw/refs/heads/main/Mitigation.html) and open it in a browser. The simulator uses a recorded timeline. P5 rolls new assignments and bot routes each pull. Level 100 bots use estimated item level 790 HP. Damage and co-healing are estimates.

## P5 checkpoints

Select **Dancing Mad â†’ P5 Full phase** and turn on **P5 checkpoints**. Keep **God mode** off. A death in single-player practice returns the party to the last checkpoint automatically, even with Auto-restart off. Turn on **Practice damage** as a healer or tank for healing and mitigation practice.

There are 12 checkpoints after the start, up to Forsaken. A three-second countdown leads back to the saved section. The party resumes with its HP, shields, effects, mitigation checks, bot actions and DPS progress. Personal cooldowns and job gauges start fresh. The final enrage ends the attempt.

**Exaflares** always start northwest, then alternate sides. The lane pairs vary. A retry from the Exaflares checkpoint or earlier rolls new lanes while preserving the other assignments. A fixed seed keeps the same lanes. Each wall has six orders, giving 36 combinations. Individual waves can repeat.

Press **Restart** to roll a fresh pull from the beginning. Flood, Fell Forces, both Maddening Orchestras, Celestriad and Forsaken also vary. The second Holy wave targets the three closest players. Individual debuffs can repeat.

## Death recap

Click **Death recap**, click the link in the death message or type `/ano recap`. Select a party member and a death, then hover an event for HP changes, mitigation, absorbs, overhealing and statuses. **Copy recap** copies the last ten visible events. God mode records lethal mistakes without forcing a reset.

The last 64 simulated deaths stay in memory across restarts until the plugin closes. Full damage numbers require Practice damage. A mechanic that kills directly shows its cause.

## Switching from another version

If you already have another version of AnoMech, disable it in `/xlplugins` before enabling this one. You can leave it installed. The two versions share commands and have separate settings. For multiplayer, everyone needs the same build.

The old `AnoMech-Dancing-Mad.zip` is the legacy manual patch for AnoMech 0.5.3.0. Keep your original backup if you used it. The new Dalamud installation is independent.

## Source and credits

This is an independent community build of [AnoMech by Anomek](https://github.com/anomek/AnoMech) based on revision `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Version 0.5.3.5 includes full phase practice, role-based damage, healing, mitigation, feedback and a separate Dalamud plugin ID.

[Source for 0.5.3.5](./AnoMechDancingMad-0.5.3.5-source.zip) Ã‚Â· [AGPL-3.0-or-later](./LICENSE.md) Ã‚Â· [Third-party notices](./NOTICE.txt)

To build from source, extract the source archive and use the .NET 10 SDK with the Dalamud API 15 development files installed.

```text
dotnet build AnoMech/AnoMech.csproj -c Release -p:DebugType=None -p:DebugSymbols=false
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~IkuyaMit|FullyQualifiedName~MitigationAssist|FullyQualifiedName~DeathRecap|FullyQualifiedName~FullPhase|FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~SupportTimelineTests|FullyQualifiedName~PracticeHud|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```
