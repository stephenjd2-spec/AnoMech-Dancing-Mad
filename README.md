# AnoMech Dancing Mad

Practice all five phases of Dancing Mad. Pick **one** of the two options below. Both work without installing the original AnoMech or running PowerShell.

## Offline on Windows

1. [Download the offline simulator for Windows x64](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/download/offline-v0.5.3.3/AnoMechDancingMadOffline.exe).
2. You'll need an updated FFXIV installation, XIVLauncher with Dalamud and a saved combat gearset. Run the regular game through XIVLauncher once after a patch.
3. Open `AnoMechDancingMadOffline.exe`. The simulator opens in an inn without a game login. Use **Switch job / character** to change gearsets.

The offline app is unsigned and updates manually. [Release notes, setup guide and offline source](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/releases/tag/offline-v0.5.3.3).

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

## Switching from another version

If you already have another version of AnoMech, disable it in `/xlplugins` before enabling this one. You can leave it installed. The two versions share commands and have separate settings. For multiplayer, everyone needs the same build.

The old `AnoMech-Dancing-Mad.zip` is the legacy manual patch for AnoMech 0.5.3.0. Keep your original backup if you used it. The new Dalamud installation is independent.

## Source and credits

This is an independent community build of [AnoMech by Anomek](https://github.com/anomek/AnoMech) based on revision `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Version 0.5.3.3 includes full phase practice, role-based damage, healing, mitigation, feedback and a separate Dalamud plugin ID.

[Source for 0.5.3.3](./AnoMechDancingMad-0.5.3.3-source.zip) · [AGPL-3.0-or-later](./LICENSE.md) · [Third-party notices](./NOTICE.txt)

To build from source, extract the source archive and use the .NET 10 SDK with the Dalamud API 15 development files installed.

```text
dotnet build AnoMech/AnoMech.csproj -c Release -p:DebugType=None -p:DebugSymbols=false
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~FullPhase|FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~SupportTimelineTests|FullyQualifiedName~PracticeHud|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```
