# AnoMech Dancing Mad

Practice all five phases of Dancing Mad in an inn. Install this version directly in Dalamud. You can skip the original AnoMech, ZIP download and PowerShell.

## Install

1. Type `/xlsettings` in game and open **Experimental**.
2. Paste this URL under **Custom Plugin Repositories**.

   ```text
   https://raw.githubusercontent.com/stephenjd2-spec/AnoMech-Dancing-Mad/main/pluginmaster.json
   ```

3. Click **+**, make sure the repository is enabled and save.
4. Type `/xlplugins`, search for **AnoMech Dancing Mad** and click **Install**.

## Practice

Go to an inn room and type `/anomech`. Choose **Dancing Mad**, pick a phase from P1 to P5, select **Full phase**, choose your role and start.

- For healing or tank practice, play the matching job, turn on **Resolve your own actions** and **Practice damage (tanks and healers)**, and turn off **God mode**.
- Leave **Missed mitigation kills me** off to take damage based on your HP and mitigation. You can still die. Turn it on for strict checks.
- Turn on **Show pass/fail results** to see mistakes even with **God mode** on.

For timings, [download the mitigation guide](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/raw/refs/heads/main/Mitigation.html) and open it in a browser. The simulator uses recorded movement and predetermined targets. Level 100 bots use estimated item level 790 HP. Damage and co-healing are estimates.

## Switching from another version

If you already have another version of AnoMech, disable it in `/xlplugins` before enabling this one. You can leave it installed. The two versions share commands and have separate settings. For multiplayer, everyone needs the same build.

The old `AnoMech-Dancing-Mad.zip` is the legacy manual patch for AnoMech 0.5.3.0. Keep your original backup if you used it. The new Dalamud installation is independent.

## Source and credits

This is an independent community build of [AnoMech by Anomek](https://github.com/anomek/AnoMech) based on revision `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Version 0.5.3.1 includes full phase practice, role-based damage, healing, mitigation, feedback and a separate Dalamud plugin ID.

[Source for 0.5.3.1](./AnoMechDancingMad-0.5.3.1-source.zip) · [AGPL-3.0-or-later](./LICENSE.md) · [Third-party notices](./NOTICE.txt)

To build from source, extract the source archive and use the .NET 10 SDK with the Dalamud API 15 development files installed.

```text
dotnet build AnoMech/AnoMech.csproj -c Release -p:DebugType=None -p:DebugSymbols=false
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```
