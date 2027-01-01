<p align="center"><img src="images/icone.png" width="96" alt=""></p>
<h1 align="center">Suivi de saison</h1>
<p align="center"><b>Tous tes persos, ta semaine et ta saison dans une seule appli Windows.</b><br>Pour World of Warcraft Retail. Gratuite, en français et en anglais.</p>
<p align="center"><b><a href="https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest">Télécharger la dernière version</a></b> · <a href="https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases">Notes de version</a> · <a href="README.en.md">English</a></p>

![Accueil : quoi faire en premier, temps avant le reset, avancée de la semaine et score de chaque perso](images/accueil-fr.png)

## L’appli en un coup d’œil

<table>
  <tr>
    <td width="50%"><b>Que faire ?</b><br>La prochaine chose à faire, selon ton temps et ton envie, avec l’explication.<br><img src="images/que-faire-fr.png" alt="Que faire ?"></td>
    <td width="50%"><b>Semaine</b><br>Le Grand Coffre, les quêtes et les objectifs de chaque perso.<br><img src="images/semaine-fr.png" alt="Semaine"></td>
  </tr>
  <tr>
    <td width="50%"><b>Donjons › Clés</b><br>Les affixes et ta meilleure clé dans chaque donjon.<br><img src="images/cles-fr.png" alt="Donjons › Clés"></td>
    <td width="50%"><b>Donjons › Score</b><br>Ta place en Europe et un objectif de score à suivre.<br><img src="images/score-fr.png" alt="Donjons › Score"></td>
  </tr>
  <tr>
    <td width="50%"><b>Donjons › Journal *</b><br>Toutes tes clés, à trier par niveau, morts ou dégâts.<br><img src="images/journal-fr.png" alt="Donjons › Journal *"></td>
    <td width="50%"><b>Donjons › Performance *</b><br>Tes progrès, clé après clé, selon ton rôle.<br><img src="images/performance-fr.png" alt="Donjons › Performance *"></td>
  </tr>
  <tr>
    <td width="50%"><b>Raid › Boss *</b><br>Tes essais, tes kills et tes morts, boss par boss.<br><img src="images/raid-fr.png" alt="Raid › Boss *"></td>
    <td width="50%"><b>Raid › Logs</b><br>Tes parses Warcraft Logs, ton point fort et ce qui reste à travailler.<br><img src="images/logs-fr.png" alt="Raid › Logs"></td>
  </tr>
  <tr>
    <td width="50%"><b>Statistiques › Saison *</b><br>Tes chiffres, tes records et le bilan de la saison.<br><img src="images/saison-fr.png" alt="Statistiques › Saison *"></td>
    <td width="50%"><b>Statistiques › Temps de jeu *</b><br>Tes heures par semaine, par activité et depuis la création.<br><img src="images/temps-fr.png" alt="Statistiques › Temps de jeu *"></td>
  </tr>
  <tr>
    <td width="50%"><b>Patchs</b><br>Ce qui change pour tes spés, sans tout lire.<br><img src="images/patchs-fr.png" alt="Patchs"></td>
    <td width="50%"><b>Réglages</b><br>Quatre styles, clair ou sombre, et des fonds au choix.<br><img src="images/apparence-fr.png" alt="Réglages"></td>
  </tr>
</table>

\* Avec l’addon de l’appli, facultatif. Les persos, les chiffres et les notes de patch des images sont des exemples inventés.

**Et aussi :**

- **Notifications Windows :** quand tes données changent, avant le reset s’il te reste à faire, et pour une nouvelle version.
- **Discrète :** elle peut rester près de l’horloge et démarrer avec Windows.
- **D’une saison à l’autre :** tes saisons passées, et le bilan de chaque saison gardé.
- **Sauvegarde :** tes données dans un fichier, à reprendre sur un autre PC.

## Installer

1. Ouvre la page de la [dernière version](https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest) et télécharge le fichier qui finit par `-installateur.exe`.
2. Lance-le. Si une fenêtre bleue de Windows s’affiche, clique sur **Informations complémentaires**, puis **Exécuter quand même**. Windows affiche ce message parce que l’appli est encore peu connue et n’a pas de certificat payant.
3. Ajoute tes persos : il suffit de leur nom et de leur royaume.

Ensuite, l’appli te propose elle-même les nouvelles versions et les installe en un clic.

**Il te faut :** Windows 10 ou 11 en 64 bits (essayée sous Windows 11), une connexion Internet et des persos sur un royaume européen. WoW Classic n’est pas pris en charge.

<details>
<summary><b>Vérifier le fichier téléchargé</b> (facultatif)</summary>

GitHub affiche une empreinte, `sha256`, à côté de chaque fichier de la [dernière version](https://github.com/LekarnaGithub/suivi-de-saison-telechargements/releases/latest). Si celle de ton fichier est identique, il n’a pas été modifié.

Ouvre PowerShell dans le dossier du fichier, puis tape :

```powershell
Get-FileHash .\Suivi-de-saison-*-installateur.exe
```

Ensuite, tu n’as plus à t’en occuper : l’appli vérifie elle-même la signature de chaque mise à jour avant de l’installer.

</details>

## L’addon, si tu en veux plus

L’appli marche sans addon. Si tu actives le sien dans **Réglages › Connexions**, elle l’installe dans le jeu et le garde à jour. Il est en bêta et ajoute :

- le Grand Coffre et les objectifs remplis tout seuls, gouffres compris ;
- le journal de tes clés, avec tes morts et tes dégâts ;
- ta performance selon ton rôle, comparée à tes propres clés ;
- les boss de raid et ton temps de jeu.

WoW n’enregistre ces informations qu’à la déconnexion ou après un `/reload`. Un bouton en jeu le fait d’un clic après une clé, un gouffre ou un boss de raid.

## Tes données

- Tes persos, tes notes et tes réglages restent sur ton PC. Pas de compte à créer, pas de publicité.
- L’appli lit les informations publiques de Raider.IO et les notes de patch. Les connexions à Blizzard et à Warcraft Logs sont facultatives : tu utilises tes propres clés, gardées par Windows.
- L’addon n’envoie rien sur Internet : il écrit un fichier que l’appli lit.
- Une copie de tes données est faite avant chaque mise à jour.

## Un problème, une idée ?

Dans l’appli, ouvre **Réglages › À propos**, puis **Signaler un problème**. Deux minutes suffisent, sans compte.

---

Version d’essai. Projet indépendant, sans lien avec Blizzard, Raider.IO, Warcraft Logs ou Wowhead.
