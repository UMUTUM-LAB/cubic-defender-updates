# CUBIC DEFENDER - mises à jour des règles

Ce dépôt public contient uniquement le paquet de règles de détection signé
téléchargé automatiquement par CUBIC DEFENDER :

- `rules-bundle.json` : les règles YARA et leur numéro de version
- `rules-bundle.json.sig` : signature Ed25519 (hexadécimal)

Le logiciel refuse tout paquet dont la signature ne correspond pas à sa clé
publique intégrée. Ne modifiez pas ces fichiers à la main.

Licences des règles : règles CUBIC DEFENDER sous Apache 2.0 ; règles
[ReversingLabs](https://github.com/reversinglabs/reversinglabs-yara-rules) sous
licence MIT (voir `LICENSE-ReversingLabs.txt`).
