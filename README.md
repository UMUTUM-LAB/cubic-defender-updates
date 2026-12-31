# NGUBA : mises à jour

Ce dépôt public contient les mises à jour téléchargées automatiquement par
**[NGUBA](https://github.com/UMUTUM-LAB/NGUBA)**, antivirus open source pour
Windows (appelé CUBIC DEFENDER jusqu'à la version 0.16).

![Accueil de NGUBA 0.23](images/accueil.jpg)

## Nouveautés en images

Version publiée ici : **2.0.1** (31/12/2026), avec des analyses qui ne provoquent plus de téléchargements et un affichage qui n'est plus coupé. Le détail de chaque version est dans le
[journal des modifications](https://github.com/UMUTUM-LAB/NGUBA/blob/main/CHANGELOG.md).
Cliquez sur une image pour l'agrandir. Les programmes, adresses et alertes visibles sont des données d'exemple.

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/bouclier-ia.jpg"><img src="images/bouclier-ia.jpg" alt="0.22 · Bouclier IA"></a><br><b>0.22 · Bouclier IA</b><br>Arrêt des attaques menées par des agents d'IA, fichiers pièges, blocage des essais de mots de passe en rafale.</td>
    <td width="50%" valign="top"><a href="images/score.jpg"><img src="images/score.jpg" alt="0.21 et 0.23 · Modèles d'apprentissage"></a><br><b>0.21 et 0.23 · Modèles d'apprentissage</b><br>Deux modèles (EMBER2024 et SOREL-20M) complètent le score de risque d'un programme.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/relations.jpg"><img src="images/relations.jpg" alt="0.20 · Relations entre appareils"></a><br><b>0.20 · Relations entre appareils</b><br>Carte de qui parle à qui sur le réseau local, avec une fiche par appareil.</td>
    <td width="50%" valign="top"><a href="images/bases.jpg"><img src="images/bases.jpg" alt="0.18 · Bases de signatures"></a><br><b>0.18 · Bases de signatures</b><br>Origine, licence, version et date de chaque base de détection.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/journal.jpg"><img src="images/journal.jpg" alt="0.18 · Journal"></a><br><b>0.18 · Journal</b><br>Alertes de la protection, arrêts et redémarrages expliqués.</td>
    <td width="50%" valign="top"><a href="images/coffre.jpg"><img src="images/coffre.jpg" alt="0.16 · Coffre de documents"></a><br><b>0.16 · Coffre de documents</b><br>Copies des documents, restaurées après l'arrêt d'un rançongiciel.</td>
  </tr>
</table>

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `rules-bundle.json` et `.sig` | règles de détection YARA, leur numéro de version et leur signature |
| `mobile-indicators.json` et `.sig` | application Android : familles d'applications malveillantes et espionnes |
| `sites-arnaque.bin` et `.sig` | application Android : empreintes des sites d'arnaque connus |
| `nguba-latest.json` et `.sig` | dernière version de l'application, empreinte SHA-256 de chaque programme et signature |
| `secours-latest.json` et `.sig` | clé USB de secours : adresse, taille et empreinte SHA-256 de son archive, et signature |
| `app-latest.json` et `.sig` | même rôle pour les anciennes versions (CUBIC DEFENDER) |
| `app/` | programmes de chaque version publiée, jusqu'à la 1.3.0. Depuis la 1.4.0, ils sont téléchargés depuis la [page des versions](https://github.com/UMUTUM-LAB/NGUBA/releases) |
| `images/` | captures de cette page |

Les signatures sont au format Ed25519 (hexadécimal). Le logiciel refuse toute mise à jour
dont la signature ne correspond pas à sa clé publique intégrée. Ne modifiez pas ces
fichiers à la main.

## Licences des règles

Règles NGUBA sous Apache 2.0 ; règles
[ReversingLabs](https://github.com/reversinglabs/reversinglabs-yara-rules) sous
licence MIT (voir `LICENSE-ReversingLabs.txt`).

Listes Android : Echap (CC BY 4.0), ESET (BSD), MVT (MIT), Amnesty International (CC BY 2.0),
PRODAFT (MIT) et Phishing.Database (MIT), textes dans `LICENSES-listes-android.txt`.
