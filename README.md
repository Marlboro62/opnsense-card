<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Carte OPNsense

[![Release](https://img.shields.io/github/v/release/Marlboro62/opnsense-card)](https://github.com/Marlboro62/opnsense-card/releases)
[![Marketplace Default](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![Licence](https://img.shields.io/github/license/Marlboro62/opnsense-card)](LICENSE)
[![Home Assistant 2024.1+](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41BDF5.svg)](https://www.home-assistant.io/)

[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/opnsense-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/opnsense-card/actions/workflows/release.yml)
[![Activité des commits](https://img.shields.io/github/commit-activity/y/Marlboro62/opnsense-card)](https://github.com/Marlboro62/opnsense-card/commits/main)
[![Forum HACF](https://img.shields.io/badge/forum-HACF-green.svg)](https://forum.hacf.fr/t/84944)

Carte Lovelace pour suivre un pare-feu **OPNsense** dans Home Assistant : passerelles, débits des interfaces, ressources, mise à jour, redémarrage. Elle a le style des cartes MyElectricalData new ([Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new)) et des [Cartes Serveur HA](https://github.com/Marlboro62/serveur-ha-card) : thème bleu nuit, version claire, ou thème Home Assistant. Elle s'affiche **en français, en anglais ou en italien**, ou dans la langue de votre profil Home Assistant (option `language`).

**Aucune dépendance** : pas de button-card ni de card-mod. Les capteurs sont **détectés automatiquement**, et chaque élément sans capteur est simplement masqué.

| Normal | Chargé, mise à jour | WAN hors ligne |
| --- | --- | --- |
| ![OPNsense](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/images/opnsense.png) | ![OPNsense chargé](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/images/opnsense-charge.png) | ![WAN hors ligne](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/images/opnsense-wan.png) |

| Clair, sur PC | Sans intégration (package REST) |
| --- | --- |
| ![OPNsense clair](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/images/opnsense-clair.png) | ![Package REST](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/images/opnsense-rest.png) |

*Aperçus réalisés avec la démo et des valeurs fictives (noms, adresses IP et débits inventés).*

**[▶ Essayer la démo en ligne](https://marlboro62.github.io/opnsense-card/docs/demo.html)** : pare-feu normal, chargé avec une mise à jour, ou WAN hors ligne, avec l'intégration ou le package REST, en français, en anglais ou en italien, en sombre ou clair, sur téléphone ou PC.

## Ce qu'elle affiche

- **En-tête** : nom et version, état d'Internet, voyants **Passerelles** (rouge si une passerelle est hors ligne), **Mise à jour** et **Alertes** (notifications en attente dans OPNsense). La carte prend une bordure rouge quand une passerelle tombe.
- **Informations** : uptime, version installée ou disponible, baux DHCP, charge du processeur.
- **Ressources** : CPU, RAM (utilisée / totale), disque, table d'états pf, tampons réseau (mbuf), swap, et les températures remontées par OPNsense.
- **Passerelles** : état (en ligne, latence, pertes, hors ligne), latence, pertes et gigue, le WAN en premier.
- **Interfaces** : débit reçu et envoyé de chaque interface, en kbit/s, Mbit/s ou Gbit/s, et interface déconnectée en rouge.
- **Actions** : **Redémarrer** et **Arrêter** le pare-feu, avec **un second clic dans les 5 secondes** pour confirmer.

Un clic sur un élément ouvre la fiche de l'entité dans Home Assistant.

## Deux façons d'obtenir les données

| | Intégration OPNsense (Marketplace) | Package REST, sans intégration |
| --- | --- | --- |
| Installation | depuis l'interface de Home Assistant, sans YAML | un fichier YAML et deux lignes dans `secrets.yaml` |
| Passerelles et interfaces | toutes, détectées | toutes, détectées |
| Températures | toutes les sondes | la première sonde |
| Baux DHCP, alertes | oui | non |
| Redémarrer, arrêter | oui (selon les privilèges) | en option (`rest_command`) |

**Conseil** : l'intégration est la plus simple et la plus complète. Le package sert si vous ne voulez pas, ou ne pouvez pas, installer d'intégration du Marketplace. N'utilisez pas les deux en même temps (les capteurs seraient en double).

> La carte n'appelle pas l'API d'OPNsense elle-même : le navigateur bloquerait ces appels (CORS, certificat auto-signé), et la clé d'API serait lisible par tous ceux qui ouvrent le tableau de bord. C'est toujours Home Assistant qui interroge OPNsense.

## Installation de la carte

### Avec le Marketplace (recommandé)

1. Dans le **Marketplace** de Home Assistant (appelé HACS avant la version 2026.11), cherchez **Carte OPNsense** et installez-la.
2. Rechargez la page (Ctrl+F5).

### Manuellement

1. Téléchargez [`opnsense-card.js`](https://raw.githubusercontent.com/Marlboro62/opnsense-card/main/opnsense-card.js) (clic droit → Enregistrer sous) et copiez-le dans `/config/www/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter une ressource** : URL `/local/opnsense-card.js`, type **Module JavaScript**.
3. Rechargez la page (Ctrl+F5).

Puis ajoutez la carte :

```yaml
type: custom:opnsense-card
```

La carte a un **éditeur visuel**, traduit lui aussi : il suit la langue choisie dans l'option `language`.

## Avec l'intégration OPNsense (Marketplace)

1. Dans OPNsense, **Système → Accès → Utilisateurs** : créez un utilisateur pour Home Assistant et sa **clé d'API** (icône de clé). Les privilèges nécessaires sont décrits dans la [documentation de l'intégration](https://github.com/travisghansen/hass-opnsense#readme).
2. Dans le Marketplace, installez **OPNsense** ([travisghansen/hass-opnsense](https://github.com/travisghansen/hass-opnsense)), puis redémarrez Home Assistant.
3. **Paramètres → Appareils et services → Ajouter une intégration → OPNsense** : adresse du pare-feu, clé et secret.

La carte trouve seule le pare-feu ; avec plusieurs pare-feu, choisissez-le dans l'éditeur (`device`). Les débits des interfaces et l'état des passerelles sont activés par défaut dans l'intégration ; les compteurs (octets, paquets, erreurs) et les autres disques sont désactivés par défaut, la carte n'en a pas besoin.

## Sans intégration : le package REST

Le fichier [`packages/opnsense.yaml`](packages/opnsense.yaml) crée les capteurs avec l'intégration REST de base de Home Assistant. **Seule l'adresse du pare-feu est à indiquer** : toutes les passerelles et toutes les interfaces sont lues automatiquement, et la carte calcule elle-même les débits.

1. **Dans OPNsense**, **Système → Accès → Utilisateurs** : créez un utilisateur dédié (par exemple `homeassistant`), avec ces privilèges (champ de recherche pour les trouver, les noms peuvent être traduits) :

   | Privilège | Pour |
   | --- | --- |
   | `Lobby: Dashboard` | mémoire, disque, table d'états, tampons, swap, température, uptime, charge |
   | `Diagnostics: System Activity` | CPU |
   | `Reporting: Traffic` | débits des interfaces |
   | `System: Gateways` | état, latence et pertes des passerelles |
   | `System: Firmware` (facultatif) | version et mise à jour |

   `System: Gateways` et `System: Firmware` permettent aussi de **modifier** les passerelles et de lancer une mise à jour : sans `System: Firmware`, retirez le bloc « Version d'OPNsense » du package. Créez ensuite la **clé d'API** de cet utilisateur (icône de clé) : OPNsense télécharge un fichier avec la clé et le secret.
2. **Dans `/config/secrets.yaml`** :

   ```yaml
   opnsense_api_key: "la clé"
   opnsense_api_secret: "le secret"
   ```

3. Copiez [`opnsense.yaml`](packages/opnsense.yaml) dans `/config/packages/`, et activez les packages dans `configuration.yaml` si ce n'est pas déjà fait :

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

4. Dans le fichier, remplacez partout `https://192.168.1.1` par l'adresse de votre OPNsense (« Remplacer tout »).
5. **Outils de développement → YAML → Vérifier la configuration**, puis redémarrez Home Assistant.

La carte trouve ces capteurs toute seule. Les débits s'affichent au deuxième relevé (15 secondes), ou tout de suite si l'historique du capteur `sensor.opnsense_traffic` existe déjà.

Latence, pertes et gigue d'une passerelle ne s'affichent que si sa **surveillance** est active dans OPNsense (**Système → Passerelles → Configuration**, décocher « Désactiver la surveillance de la passerelle » et indiquer une **IP de surveillance**, par exemple `1.1.1.1`) ; sinon la carte indique « sans surveillance ».

**Redémarrer et Arrêter** : les boutons n'apparaissent que si vous décommentez le bloc `rest_command` en bas du package et donnez à l'utilisateur les privilèges `Diagnostics: Reboot System` et `Diagnostics: Halt system`. Sans cela, l'utilisateur d'API ne peut pas couper le pare-feu.

Les adresses de l'API du package sont celles d'OPNsense 25.7 et plus récent ; pour une version plus ancienne, le haut du fichier indique les noms à changer.

## Options

| Option | Rôle | Défaut |
| --- | --- | --- |
| `title`, `icon`, `icon_color` | En-tête | nom du pare-feu, `mdi:wall-fire` |
| `device` | Pare-feu affiché (intégration) | le premier trouvé |
| `prefix` | Package REST : début du nom des capteurs, si vous les avez renommés | `opnsense` |
| `interfaces` | Interfaces affichées (nom, par exemple `WAN`, `LAN`) | toutes |
| `show_info`, `show_resources`, `show_gateways`, `show_interfaces`, `show_actions` | Afficher chaque partie | `true` |
| `language` | Langue de la carte et de son éditeur : `fr` (français), `en` (anglais), `it` (italien) ou `auto` (langue du profil Home Assistant) | `fr` |
| `theme` | `v2` (bleu nuit MyElectricalData), `auto` (clair ou sombre selon Home Assistant) ou `ha` (thème Home Assistant) | `v2` |

Exemple :

```yaml
type: custom:opnsense-card
title: Pare-feu
language: it
interfaces:
  - WAN
  - LAN
show_actions: false
```

Sans option `language`, la carte reste en français, comme avant la version 0.3.0.
Les variantes régionales (`fr-FR`, `en-US`, `en-GB`, `it-IT`…) utilisent la traduction
de leur langue de base. Une langue non prise en charge ou une valeur invalide revient au français. Le
sélecteur de l'éditeur met l'aperçu à jour immédiatement. Avec `auto`, la démo utilise la
langue du navigateur pour simuler celle du profil Home Assistant.

Les noms personnalisés, les noms des passerelles et les noms des interfaces sont conservés.
Le sélecteur de cartes, les contrôles natifs de l'éditeur et les notifications de services
suivent la langue de Home Assistant.

### Ajouter une traduction

Dans [`opnsense-card.js`](opnsense-card.js), ajoutez le code de la langue à `TEXT` et son
nom natif à `LANGUAGE_NAMES`. Reprenez toutes les clés de `fr`, y compris celles de
`editor`, et conservez les variables telles que `{count}` et `{name}`. Le code de langue
sert également à formater les nombres et à trier les passerelles et les interfaces.
Lancez `node --test` (Node.js 20) pour vérifier notamment la parité des clés et des variables.

## Support

Questions et problèmes : uniquement via les [issues GitHub](https://github.com/Marlboro62/opnsense-card/issues).

## Voir aussi

[Cartes Serveur HA](https://github.com/Marlboro62/serveur-ha-card) · [Carte Onduleur UPS](https://github.com/Marlboro62/onduleur-ups-card) · [Carte Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new)

## Licence

AGPL-3.0 ([LICENSE](LICENSE)). Les versions publiées avant le 12/12/2026 restent sous licence MIT.

## Nom du projet et forks

Ce dépôt est la seule source officielle de **Carte OPNsense** (releases, Marketplace, support),
maintenu par [Marlboro62](https://github.com/Marlboro62).

La licence AGPL-3.0 autorise à copier, modifier et redistribuer le code, à condition de rester sous AGPL-3.0, de publier le code source de la version modifiée (y compris pour un service accessible par le réseau) et de conserver les mentions de copyright. Si vous publiez une version modifiée :

- gardez les mentions de copyright du fichier [`LICENSE`](https://github.com/Marlboro62/opnsense-card/blob/main/LICENSE) (© Marlboro62) ;
- **donnez-lui un autre nom** et d'autres types de carte (`custom:opnsense-card` sont ceux de ce dépôt) :
  Home Assistant ne peut pas charger deux cartes du même type, et personne ne doit confondre les deux versions dans le Marketplace ;
- ne la présentez pas comme la version officielle et n'orientez pas vers ce dépôt les demandes
  de support qui concernent votre version.

Une correction ou une idée ? Les **pull requests** et les **issues** sont les bienvenues ici :
elles profitent à tous les utilisateurs.
