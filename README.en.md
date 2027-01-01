<p align="center"><img src="images/icone.png" width="96" alt=""></p>
<h1 align="center">Suivi de saison</h1>
<p align="center"><b>All your characters, your week and your season in one Windows app.</b><br>For World of Warcraft Retail. Free, in English and French.</p>
<p align="center"><b><a href="https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest">Download the latest version</a></b> · <a href="https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases">Release notes</a> · <a href="README.md">Français</a></p>

![Home: what to do first, time before the reset, weekly progress and each character’s score](images/accueil-en.png)

## The app at a glance

<table>
  <tr>
    <td width="50%"><b>What’s next</b><br>The next thing to do, based on your time and mood, with the reason.<br><img src="images/que-faire-en.png" alt="What’s next"></td>
    <td width="50%"><b>Week</b><br>The Great Vault, quests and goals of each character.<br><img src="images/semaine-en.png" alt="Week"></td>
  </tr>
  <tr>
    <td width="50%"><b>Dungeons › Keys</b><br>The affixes and your best key in each dungeon.<br><img src="images/cles-en.png" alt="Dungeons › Keys"></td>
    <td width="50%"><b>Dungeons › Score</b><br>Your rank in Europe and a score goal to follow.<br><img src="images/score-en.png" alt="Dungeons › Score"></td>
  </tr>
  <tr>
    <td width="50%"><b>Dungeons › Journal *</b><br>All your keys, sorted by level, deaths or damage.<br><img src="images/journal-en.png" alt="Dungeons › Journal *"></td>
    <td width="50%"><b>Dungeons › Performance *</b><br>Your progress, key after key, based on your role.<br><img src="images/performance-en.png" alt="Dungeons › Performance *"></td>
  </tr>
  <tr>
    <td width="50%"><b>Raid › Bosses *</b><br>Your pulls, kills and deaths, boss by boss.<br><img src="images/raid-en.png" alt="Raid › Bosses *"></td>
    <td width="50%"><b>Raid › Logs</b><br>Your Warcraft Logs parses, your strong point and what to work on.<br><img src="images/logs-en.png" alt="Raid › Logs"></td>
  </tr>
  <tr>
    <td width="50%"><b>Statistics › Season *</b><br>Your numbers, your records and the season recap.<br><img src="images/saison-en.png" alt="Statistics › Season *"></td>
    <td width="50%"><b>Statistics › Play time *</b><br>Your hours per week, per activity and since creation.<br><img src="images/temps-en.png" alt="Statistics › Play time *"></td>
  </tr>
  <tr>
    <td width="50%"><b>Patches</b><br>What changes for your specs, without reading everything.<br><img src="images/patchs-en.png" alt="Patches"></td>
    <td width="50%"><b>Settings</b><br>Four styles, light or dark, and a choice of backgrounds.<br><img src="images/apparence-en.png" alt="Settings"></td>
  </tr>
</table>

\* With the app’s own addon, optional. The characters, numbers and patch notes in the pictures are made-up examples.

**And also:**

- **Windows notifications:** when your data changes, before the reset if something is left to do, and for a new version.
- **Discreet:** it can stay near the clock and start with Windows.
- **From one season to the next:** your past seasons, and the recap of each season kept.
- **Backup:** your data in one file, to restore on another PC.

## Install

1. Open the [latest version](https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest) page and download the file ending in `-installateur.exe`.
2. Run it. If a blue Windows screen shows up, click **More info**, then **Run anyway**. Windows shows this message because the app is still little known and has no paid certificate.
3. Add your characters: their name and realm are enough.

After that, the app offers new versions on its own and installs them in one click.

**You need:** Windows 10 or 11, 64-bit (tested on Windows 11), an Internet connection and characters on a European realm. WoW Classic is not supported.

<details>
<summary><b>Check the downloaded file</b> (optional)</summary>

GitHub shows a fingerprint, `sha256`, next to each file of the [latest version](https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest). If your file has the same one, it has not been modified.

Open PowerShell in the file’s folder, then type:

```powershell
Get-FileHash .\Suivi-de-saison-*-installateur.exe
```

After that, there is nothing to do: the app checks the signature of each update on its own before installing it.

</details>

## The addon, if you want more

The app works without an addon. If you turn its addon on in **Settings › Connections**, the app installs it in the game and keeps it up to date. It is in beta and adds:

- the Great Vault and goals filled in on their own, delves included;
- the journal of your keys, with your deaths and damage;
- your performance by role, compared with your own keys;
- raid bosses and your time played.

WoW only saves this information when you log out or after a `/reload`. A button in the game does it in one click after a key, a delve or a raid boss.

## Your data

- Your characters, notes and settings stay on your PC. No account to create, no ads.
- The app reads public information from Raider.IO and the patch notes. The Blizzard and Warcraft Logs connections are optional: you use your own keys, kept by Windows.
- The addon sends nothing over the Internet: it writes a file that the app reads.
- Your data is copied before each update.

## A problem, an idea?

In the app, open **Settings › About**, then **Report a problem**. It takes two minutes, no account needed.

---

Test version. Independent project, not affiliated with Blizzard, Raider.IO, Warcraft Logs or Wowhead.
