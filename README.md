# AnoMech • Dancing Mad Practice

This is a community modification of [Anomek’s AnoMech](https://github.com/anomek/AnoMech) 0.5.3.0 for Dalamud API 15. The December 22, 2026 build adds full P1–P5 practice, role-based damage, healing and mitigation, and pass/fail feedback.

## Download

[Download AnoMech-Dancing-Mad.zip](https://github.com/stephenjd2-spec/AnoMech-Dancing-Mad/raw/refs/heads/main/AnoMech-Dancing-Mad.zip) without signing in. If GitHub shows a file page, use **Download raw file**. This is a manual update for the original plugin. Only the stock repository URL goes in Dalamud.

## Install

1. If you already have this practice build installed, keep it. For a fresh installation, first install the original **AnoMech 0.5.3.0** using the original repository so its dependencies are present. To add it, go to `/xlsettings`, open **Experimental**, paste this URL under **Custom Plugin Repositories**, press **+**, enable it and save. Then install AnoMech from `/xlplugins`.

   ```text
   https://raw.githubusercontent.com/anomek/MyDalamudPlugins/master/pluginmaster.json
   ```

2. Close FFXIV completely, extract this ZIP and open PowerShell in the extracted folder.
3. Run `.\Install.ps1`. Keep this folder with the original DLL backup created by the script. To revert, close FFXIV and run `.\Install.ps1 -Restore`. The installer stops if it encounters an unknown build. A plugin update can replace the modified DLL.

## Practice

In an inn, type `/anomech`, choose **Dancing Mad**, select **Full phase** under P1 through P5 and pick your role. Set these options before starting a pull.

- For healing or tank practice, play the matching job and enable **Resolve your own actions** and **Practice damage (tanks and healers)**.
- Leave **God mode** and **Missed mitigation kills me** unchecked for survival based on actual simulated HP. Check **Missed mitigation kills me** for strict assignment checks.
- Enable **Show pass/fail results** for banners and the timestamped result history. **God mode** lets you keep practicing after mistakes.
- Open **Mitigation.html** in a browser for the job and phase timing guide.

Level 100 party bots use estimated item level 790 HP with food and party bonus. Your own character uses client HP. Damage, co-healing and late fight shared hits are estimates based on recorded pulls. Movement is graded for supported mechanics. The other seven roles follow the recording and damage targets are predetermined.

## Source and license

The modified source is included inside the download in **Source.zip** under AGPL-3.0-or-later. See **LICENSE.md**. The upstream revision is `d3a0bdf68f92c47ea03a8d2e4aebaefb7790e6d5`. Build in the extracted source folder with the .NET 10 SDK and Dalamud API 15 installed.

```powershell
dotnet build AnoMech/AnoMech.csproj -c Release
dotnet test tests/AnoMech.Tests -c Release --filter "FullyQualifiedName~RecordedPhaseTests|FullyQualifiedName~Umad|FullyQualifiedName~ScenarioSessionTests"
```

## Download verification

SHA-256 for the manual ZIP is `8bd74939600b449d7a560f356bccc46243dcfa53728050437acd2d790747864b`.
