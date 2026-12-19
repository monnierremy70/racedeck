<div align="center">

# RaceDeck

### Le tableau de bord gratuit des DS sur Zwift
Tes coureurs, les écarts, la puissance et le parcours en direct, **au-dessus de Zwift… et sur ton téléphone**.

<sub>🇬🇧 A free dashboard and overlay for Zwift team captains (DS) · <a href="#-english-summary">English summary below</a></sub>

[![Dernière version](https://img.shields.io/github/v/release/monnierremy70/racedeck?label=version&color=3d8bff)](https://github.com/monnierremy70/racedeck/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4)
![Mac](https://img.shields.io/badge/Mac-b%C3%AAta-999999)
![Gratuit](https://img.shields.io/badge/prix-gratuit-2ecc71)
![Licence](https://img.shields.io/badge/licence-GPL--3.0-green)
[![Soutenir RaceDeck](https://img.shields.io/badge/%E2%98%95-Soutenir%20RaceDeck-ffc439)](https://www.paypal.com/donate/?hosted_button_id=4GJJK4MW3L92L)

<img src="docs/carte-3d.gif" width="640" alt="Carte 3D de RaceDeck au-dessus de Zwift">

**[⬇️ Télécharger](https://github.com/monnierremy70/racedeck/releases/latest)** ·
**[📱 RaceDeck Live](https://race-deck.fr)** ·
**[🆕 Nouveautés](CHANGELOG.md)** ·
**[❓ Questions](#-questions-fréquentes)**

</div>

---

## ✨ Pourquoi RaceDeck ?

Quand tu diriges une équipe en course sur Zwift, il te faut **tout voir d'un coup d'œil**, sans quitter le jeu.

| 👀 **Voir** | 🎛️ **Garder la main** | 📱 **Partout** |
|:--|:--|:--|
| Les coureurs autour de toi, les **écarts** et les **groupes**, la puissance, les alertes DS (un équipier lâché, une FC trop haute…) | Le **Companion** : Ride On, power-up, caméra, chat d'équipe et entraînement, sans quitter Zwift. Raccourcis clavier et Stream Deck | **Téléphone, tablette et OBS** : chaque module a sa propre adresse. Et **RaceDeck Live** quand tu n'as pas de PC sous la main |

**Gratuit**, en français et en anglais, avec des **mises à jour automatiques** signées.

---

## 🗺️ La Carte 3D

Une mini-carte à la place de celle de Zwift : le parcours en relief, coloré selon la pente, tes coureurs et la tête du pen, les sprints et KOM qui arrivent.
Molette pour zoomer, glisser pour déplacer, clic droit pour tourner, bouton **2D / 3D**.

| Suivi du coureur | Vue du dessus | Tout le parcours |
|:---:|:---:|:---:|
| <img src="docs/carte-suivi-3d.png" width="280"> | <img src="docs/carte-dessus.png" width="280"> | <img src="docs/carte-parcours.png" width="280"> |

## 🪟 Des modules au-dessus de Zwift

Chaque module est une petite fenêtre transparente que tu places où tu veux. Cadenas fermé : les clics passent à Zwift.

<img src="docs/modules.png" alt="Modules RaceDeck au-dessus de Zwift">

**Coureurs autour** · **Compteur** · **Équipe** · **Favoris** · **Stats puissance** (avec FTP 95 %) · **Carte 3D** · **Parcours** · **Écarts TV** · **Groupes** · **Alertes DS** · **Companion** · **Gear/Cog**

<details>
<summary>☑️ Choisir les modules à afficher</summary>
<br>
Coche les modules voulus, puis <b>👁 Afficher la sélection</b> ou <b>🙈 Masquer la sélection</b>.
Un module déverrouillé se supprime avec la touche <b>Suppr</b> (⌫ sur Mac), avec <b>↶ Annuler</b> pendant 6 s.
<br><br>
<img src="docs/modules-selection.png" alt="Sélection des modules">
</details>

## 📱 Le module Companion

Ton entraînement, le parcours et le chat, avec les commandes du jeu, sans quitter Zwift.

<img src="docs/companion.png" alt="Companion : parcours et chat">

- 🗺️ **Parcours** : prochain virage, power-up (activer / jeter), caméras, 🔙 revenir sur moi, 🏁 terminer la sortie (double appui)
- 👍 **Ride On** à tous ou **à l'équipe seulement**, et 🔁 Ride On rendus automatiquement
- 💬 **Chat** : message privé à un coureur ou 📣 **à toute l'équipe**, 🔔 alerte quand tu en reçois un
- 📺 **Vue stream** pour OBS, sans boutons
- ⌨️ **Raccourcis clavier** réglables, qui marchent même quand Zwift est au premier plan (aussi avec un Stream Deck)

<details>
<summary>🏋️ Entraînement : compte à rebours et résumé de séance</summary>
<br>
Bloc en cours, cible en watts, jauge, ⏱️ <b>compte à rebours 3 s</b> avant chaque changement de bloc (bip et vibration), puis 📊 <b>résumé de fin de séance</b> : temps dans la cible, moyenne et étoiles.
<br><br>
<img src="docs/companion-workout.png" width="600" alt="Companion : entraînement et résumé">
</details>

## ⚙️ Le module Gear/Cog

Ta vitesse engagée avec **Zwift Cog** ou **Zwift Click** (vitesses virtuelles), en direct au-dessus de Zwift.

<img src="docs/gearcog.png" alt="Module Gear/Cog : normal, en butée, compact">

- 🔢 La vitesse en grand (**14/24**), ▲ ▼ au changement, la **barre des vitesses**
- 🟧 **MAX / MIN** quand tu appuies alors que tu es déjà en butée
- 📈 **Historique** sur 1, 2 ou 5 min, nombre de changements et vitesse la plus utilisée
- 📺 Affichage **compact** pour OBS, et une pastille ⚙️ dans le **Companion**

> Lu dans le journal de Zwift, sur **ton** PC : la vitesse s'affiche pour le coureur qui roule sur ce PC. Zwift ne la transmet pas aux autres, donc pas pour les coureurs suivis ni sur RaceDeck Live.

## 🌐 RaceDeck Live : ton téléphone, même sans PC

La version hébergée, ouverte sur **[race-deck.fr](https://race-deck.fr)** (inscription par e-mail, gratuite). Elle s'installe sur l'écran d'accueil du téléphone comme une appli.

<img src="docs/racedeck-live.png" alt="RaceDeck Live sur téléphone">

- 🏁 **Course · 🗺️ Carte · 👥 Coureurs · 📅 Sorties · 🧭 Parcours**
- 🏆 **Records en direct**, 💪 nouvelle FTP, 📸 **carte récap** à partager
- 🔊 **Annonces vocales** (voix femme ou homme) : KOM, sprint, arrivée, records
- 📊 Courbe de puissance, zones et profil de chaque sortie, **calculés par RaceDeck**
- 🟠 **Mon Zwift** (compte principal relié, en lecture seule) : zFTP / zMAP, badges, **progression et temps restant de tes vélos**, tes inscriptions, tes clubs, tes amis
- 🏔️ **Cols de la semaine** et **fiche de chaque parcours** (profil, sprints, KOM)

<details>
<summary>💻 Relier RaceDeck PC et RaceDeck Live</summary>
<br>
Sur le portail : <b>Mon compte → Relier RaceDeck PC</b>, puis tape le code dans RaceDeck PC (<b>Configuration → 🌐 RaceDeck Live</b>).
<ul>
<li>Tes sorties faites avec RaceDeck PC arrivent dans l'onglet 📅 Sorties, avec l'étiquette 💻 PC.</li>
<li>Un seul compte observateur pour les deux : quand RaceDeck PC est ouvert, le Live se met en pause tout seul.</li>
</ul>
<img src="docs/pc-live.png" alt="Configuration RaceDeck Live dans RaceDeck PC">
</details>

## 🖥️ L'application

<img src="docs/a-proximite.png" alt="Onglet À proximité">

- **À proximité** : tous les coureurs autour, ☆ pour tes favoris, clic sur un nom pour sa fiche
- **Stats remises à zéro au départ** : l'échauffement dans le sas ne compte pas
- **Profil de coureur** : notes /10 (Sprint, Attaque, Endurance) et toile d'araignée sur 7 durées
- **6 thèmes** de couleur, en français et en anglais
- **Mises à jour automatiques** et **mods** à installer en .zip

<details>
<summary>🎨 Voir les thèmes</summary>
<br>
<img src="docs/themes.png" alt="Thèmes de RaceDeck">
</details>

---

## 📥 Installation

### 🪟 Windows
1. Télécharge **`RaceDeck-x.y.z-Windows.zip`** dans la [dernière version](https://github.com/monnierremy70/racedeck/releases/latest).
2. **Clic droit → Extraire tout**, puis lance **`RaceDeck.exe`**.
3. Au premier lancement, fais ta **demande de clé** (gratuite, une par PC) et colle la clé reçue.

> Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires → Exécuter quand même**.

### 🍏 Mac (bêta)
1. Télécharge **`RaceDeck-mac-x.y.z.zip`** dans la [dernière version](https://github.com/monnierremy70/racedeck/releases/latest).
2. Ouvre **`INSTALLER_MAC.command`** et suis **`LISEZ_MOI_MAC.txt`**.

**Il te faut :** un PC Windows 10 ou 11 (ou un Mac), un **second compte Zwift « observateur »** (gratuit, une autre adresse e-mail) et l'**ID Zwift** du coureur à suivre (le nombre dans l'adresse de son profil ZwiftPower).

👉 **Pour essayer sans course : Configuration → Connexion → Mode démo.**

## ❓ Questions fréquentes

<details>
<summary><b>Pourquoi un second compte Zwift ?</b></summary>
<br>
Le compte « observateur » sert <b>seulement à lire</b> les données de course, sans toucher à ton compte principal. Il est gratuit : il suffit d'une autre adresse e-mail.
</details>

<details>
<summary><b>« Session en conflit » / « connexion multiple »</b></summary>
<br>
Le compte observateur est ouvert ailleurs (Zwift, un autre outil, un autre PC…). Ferme-le. Avec RaceDeck Live, rien à faire : RaceDeck PC prend la main et le Live se met en pause.
</details>

<details>
<summary><b>Le téléphone n'ouvre pas la page</b></summary>
<br>
Même Wi-Fi que le PC (pas un Wi-Fi invité), et autorise RaceDeck dans le pare-feu.
</details>

<details>
<summary><b>Un module bloqué ou introuvable</b></summary>
<br>
Clic droit sur l'icône RaceDeck près de l'horloge.
</details>

<details>
<summary><b>🔒 Confidentialité et sécurité</b></summary>
<br>
Le compte observateur sert <b>seulement à lire</b> les données de course.
Le module <b>Companion</b> (facultatif) se connecte au jeu sur <b>ton</b> PC pour envoyer les commandes que tu choisis : Ride On, power-up, caméra, chat…
Le mot de passe n'est gardé que si tu coches « Rester connecté » : il est chiffré par Windows (ou le Trousseau du Mac) et n'est envoyé qu'à Zwift.
Vers RaceDeck Live, il n'y a qu'une <b>empreinte</b> du compte observateur (jamais d'e-mail ni de mot de passe) et, si tu l'as relié, le résumé de tes sorties.
Les mises à jour sont <b>signées</b>.
</details>

## 🐞 Un bug, une idée ?

Ouvre une [**issue**](https://github.com/monnierremy70/racedeck/issues) ici, ou passe par **Configuration → Aide et à propos** dans l'application. Les retours des DS et des coureurs font avancer RaceDeck : la plupart des nouveautés viennent d'une demande.

---

## 🇬🇧 English summary

**RaceDeck** is a free dashboard and overlay for **Zwift team captains (DS)**. It shows the riders around you, **gaps and groups**, power, route and alerts, in floating transparent windows **on top of Zwift**, on your **phone/tablet**, or as **OBS** sources.

- 🗺️ **3D map** with the route colored by gradient, sprints and KOMs
- 🪟 **Modules**: riders nearby, groups, TV-style gaps, power stats, DS alerts, Companion, Gear/Cog
- 📱 **Companion** (optional): Ride On, power-ups, camera, team chat, workouts, shortcuts and Stream Deck
- 🌐 **RaceDeck Live** ([race-deck.fr](https://race-deck.fr)): the same on your phone, with voice announcements and a read-only *My Zwift* page
- 🆓 Free, GPL-3.0, signed automatic updates, Windows 10/11 (Mac beta)

**Requirements:** a second, free Zwift "observer" account (another e-mail) and the Zwift ID of the rider to follow. **Try without a race:** Settings → Connection → Demo mode. **Install:** download the Windows zip from the [latest release](https://github.com/monnierremy70/racedeck/releases/latest), extract, run `RaceDeck.exe`, and request your free key (one per PC).

---

<div align="center">

**Gratuit**, sans publicité. Si RaceDeck t'est utile, tu peux soutenir le projet par un [**don PayPal**](https://www.paypal.com/donate/?hosted_button_id=4GJJK4MW3L92L) (ou l'onglet **Dons** de l'application) : ça paie l'hébergement de RaceDeck Live.

Créé par **Rémy Monnier** · Team BIKES FRANCE
Licence [GNU GPL v3](LICENSE) · Connexion Zwift d'après [Sauce for Zwift](https://github.com/SauceLLC/sauce4zwift) (GPL-3.0) · Routes [zwift-data](https://github.com/andipaetzold/zwift-data) (MIT) · Electron (MIT)

<sub>RaceDeck n'est pas affilié à Zwift, Inc.</sub>

</div>
