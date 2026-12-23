# AnoMech Dancing Mad

Practice all five phases of Dancing Mad. Pick **one** of the two options below. Both work without installing the original AnoMech or running PowerShell.

## Offline on Windows

1. [Download the offline simulator for Windows x64](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/download/offline-v0.5.3.4/AnoMechDancingMadOffline.exe).
2. You'll need an updated FFXIV installation, XIVLauncher with Dalamud and a saved combat gearset. Run the regular game through XIVLauncher once after a patch.
3. Open `AnoMechDancingMadOffline.exe`. The simulator opens in an inn without a game login. Use **Switch job / character** to change gearsets.

The offline app is unsigned and updates manually. [Release notes, setup guide and offline source](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/tag/offline-v0.5.3.4).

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

**P5 Full phase** rolls new patterns on Start and Restart. Your individual debuff can repeat. Look for different Flood waves, Fell Forces targets, Holy spreads, tower assignments, exaflare lanes and Forsaken tiles. The second Holy wave targets the three closest players. Exaflares start northwest and alternate sides, as in the five recorded openings. The exact server odds are unknown.

- For healing or tank practice, play the matching job, turn on **Resolve your own actions** and **Practice damage (tanks and healers)**, and turn off **God mode**.
- Leave **Missed mitigation kills me** off to take damage based on your HP and mitigation. You can still die. Turn it on for strict checks.
- Turn on **Show pass/fail results** to see mistakes even with **God mode** on.

In single-player practice, the bots cover only the other seats. As H1, you handle your own button presses while H2, MT and OT use their assigned mitigation. Play H2 or either tank and that seat is yours instead. The party list shows buffs, debuffs and shields. Heal amounts are shown before overhealing.

Turn off **Suppress scenario BGM** in AnoMech to hear the music. If your game music is muted, check **Play music in full phases when BGM is muted**. P1 and P5 have about ten seconds of silence at the start. Keep sound effects and voices enabled in FFXIV to hear them.

For timings, [download the mitigation guide](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/raw/refs/heads/main/Mitigation.html) and open it in a browser. The simulator uses a recorded timeline. P5 rolls new assignments and bot routes each pull. Level 100 bots use estimated item level 790 HP. Damage and co-healing are estimates.

## P5 checkpoints

Select **Dancing Mad → P5 Full phase** and turn on **P5 checkpoints**. Keep **God mode** off. A death in single-player practice returns the party to the last checkpoint automatically, even with Auto-restart off. Turn on **Practice damage** as a healer or tank for healing and mitigation practice.

There are 12 checkpoints after the start, from the opener through Forsaken. After a wipe, a three-second countdown leads back into the same pattern. Party HP, shields, active effects, mitigation checks and bot actions resume from that point. Personal cooldowns and job gauges start fresh. The final enrage ends the attempt. Press **Restart** to roll a new pull from the beginning.

## Death recap

Click **Death recap**, click the link in the death message or type `/ano recap`. Select a party member and a death, then hover an event for HP changes, mitigation, absorbs, overhealing and statuses. **Copy recap** copies the last ten visible events. God mode records lethal mistakes without forcing a reset.

The last 64 simulated deaths stay in memory across restarts until the plugin closes. Full damage numbers require Practice damage. A mechanic that kills directly shows its cause.

## Switching from another version

If you already have another version of AnoMech, disable it in `/xlplugins` before enabling this one. You can leave it installed. The two versions share commands and have separate settings. For multiplayer, everyone needs the same build.

The old `AnoMech-Dancing-Mad.zip` is the legacy manual patch for AnoMech 0.5.3.0. Keep your original backup if you used it. The new Dalamud installation is independent.

## Source and credits

This is an independent community build of [AnoMech by Anomek](https://github.com/anomek/AnoMech) based on revision `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Version 0.5.3.4 includes full phase practice, role-based damage, healing, mitigation, feedback and a separate Dalamud plugin ID.

[Source for 0.5.3.4](./AnoMechDancingMad-0.5.3.4-source.zip) Â· [AGPL-3.0-or-later](./LICENSE.md) Â· [Third-party notices](./NOTICE.txt)

To build from source, extract the source archive and use the .NET 10 SDK with the Dalamud API 15 development files installed.

```text
dotnet build AnoMech/AnoMech.csproj -c Release -p:DebugType=None -p:DebugSymbols=false
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~DeathRecap|FullyQualifiedName~FullPhase|FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~SupportTimelineTests|FullyQualifiedName~PracticeHud|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```
