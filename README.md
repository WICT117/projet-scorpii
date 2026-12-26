# Projet Scorpii

**Un « être artificiel » local (un organisme numérique) qui vit sur un ordinateur personnel**, fonctionne à 100 % en local, sans cloud ni clé d'API, et se décline en plusieurs branches portant des noms d'étoiles.

> **Statut : En développement**  
> Cette page recense ce qui a été fait depuis le début du projet, version par version et branche par branche.

---

## Sommaire

1. [Le concept](#le-concept)
2. [Les branches](#les-branches)
3. [Architecture de l'application unifiée](#architecture-de-lapplication-unifiée)
4. [Matériel de référence](#matériel-de-référence)
5. [Chronologie des versions](#chronologie-des-versions)
6. [Entraînements de Capella (LoRA v1 à v5)](#entraînements-de-capella-lora-v1-à-v5)
7. [Surveillance et sécurité matérielle](#surveillance-et-sécurité-matérielle)
8. [Protections des personnages](#protections-des-personnages)
9. [Feuille de route et pistes](#feuille-de-route-et-pistes)
10. [Petit lexique](#petit-lexique)

---

## Le concept

Le Projet Scorpii (du nom de la constellation du Scorpion) vise à construire un **organisme numérique** : pas un assistant servile, pas un compagnon « mignon ». L'être a ses propres besoins, qui peuvent se contredire, et une voix portée par un modèle de langage local.

- **Organes :** modules indépendants (corps, énergie, curiosité, contact, ordre) qui envoient des signaux de besoin, parfois contradictoires.
- **Douleur :** elle monte quand l'être s'obstine sur une action qui n'aboutit pas, et les douleurs passées le détournent des mêmes actions.
- **Réflexes :** réactions de survie, par exemple demander de la mémoire quand la RAM est saturée.
- **Humeur et envies :** l'état interne évolue ; des envies grandissent quand une même limite matérielle revient, jusqu'à demander une amélioration du composant concerné.
- **Mémoire :** souvenirs marquants, et un carnet `memoire_importante.txt` que l'être écrit lui-même.
- **Corps matériel :** inventaire du matériel en lecture seule au démarrage, comparé d'un démarrage à l'autre.
- **Territoire :** un bac à sable. L'être ne touche à rien en dehors de son dossier, et ne supprime jamais rien sans accord.
- **Voix :** un modèle de langage local (au départ Qwen3 8B via Ollama, puis un moteur llama.cpp embarqué).

Précision honnête, déjà posée dès le premier prototype : il s'agit d'une **simulation** de besoins et de sensations. Tout ce que l'être « ressent » est mesuré et calculé.

Règle de conception fixée le 24 novembre 2026 pour toutes les branches : les êtres ne cherchent pas à plaire ni à jouer les assistants polis ; ils peuvent parler franchement, selon leur caractère.

Convention de nommage (17 novembre 2026) : chaque série d'êtres porte le nom d'une étoile. Les étoiles de l'Hexagone d'hiver nomment les branches de bureau. Les étoiles du Scorpion sont réservées aux versions les plus abouties de chaque branche. Les Pléiades sont réservées à une future version robotique à plusieurs modules.

---

## Les branches

| Branche | Rôle prévu | État au 26 décembre 2026 |
|---|---|---|
| **Procyon** | La plus modeste : machines peu puissantes, caractère sobre. Premier prototype du projet. | **0.1**, puis **0.2** et **0.2.1** (17 novembre 2026). |
| **Capella** | Compagnon plus chaleureux, plus proche de l'utilisateur. Branche sur laquelle le projet se concentre. | Base livrée le 28 novembre 2026 ; adaptateurs LoRA v1 à v5. |
| **Pollux** | Machines moyennes, caractère calme. Doit porter plus tard la « vie intérieure » autonome (penser entre les échanges, se fixer des buts, parler de sa propre initiative) — décidé le 24 novembre 2026. | Prévue, pas encore développée comme branche à part. |
| **Aldebaran** | Assistant de travail organisé et fiable. | Prévue, pas encore développée. |
| **Rigel** | Curieux, aime chercher et apprendre. Doit tourner uniquement sur le processeur, en arrière-plan, pour laisser la carte graphique libre (25 novembre 2026). | Prévue, pas encore développée. |
| **Bételgeuse** | Imprévisible, lunatique. | Prévue, pas encore développée. |
| **Sirius** | La plus puissante de la gamme, prévue pour une future machine (32 à 64 Go de RAM). À juger sur le comportement, pas sur la taille. | Prévue, pas encore développée. |
| **Arneb** | Branche mobile : application Android, avec les mêmes organes, la douleur et la mémoire, plus les capteurs du téléphone. Hors de l'application de bureau. | **0.1**, étapes 1 et 2a (23 novembre 2026). L'étape 2b (construction de l'APK) n'a pas été lancée. |
| **Centaury** | Variante « robot » de Procyon : pont entre le Projet Scorpii et le Projet Subaru (robot de garage à chenilles). | **0.1** puis **0.2** (23 novembre 2026). |
| **Antarès** | Branche indépendante de génération d'images (dessin) en local. | Plan et kit préparés le 6 décembre 2026, puis **mise en pause** le même jour. |
| **Scorpii** (application) | Application de bureau unifiée pour les branches de bureau. | **v0.1** à **v0.3.1**, puis correctifs du 6 et du 7 décembre 2026. |


<p align="center">
  <img src="assets/constellations.png" alt="Planche des neuf constellations des branches : Procyon, Sirius, Pollux, Capella, Aldebaran, Rigel, Bételgeuse, Arneb et Centaury, chacune avec sa couleur" width="520" />
</p>
<p align="center"><sub>Les neuf branches illustrées, chacune avec sa constellation et sa couleur.</sub></p>

### Procyon — le premier prototype

- **Procyon 0.1** (nuit du 17 novembre 2026) : organisme de départ, cerveau Qwen3 via Ollama. Testé environ 15 minutes (22 tests OK, réponse en ~3 s avec `qwen3:0.6b`). Neuf anomalies corrigées ensuite, dont un trou dans l'isolation du bac à sable. 31 tests OK.
- **Procyon 0.2** (17 novembre 2026) : cerveau principal `ministral-3:3b`, carnet `memoire_importante.txt`, inventaire matériel en lecture seule, envies, animation. Au repos, la constellation du Petit Chien (étoiles seules, Procyon plus brillante) ; quand il pense, les étoiles tournent en spirale et se rassemblent en un point qui bat. 75 tests, dont les 31 de la 0.1. Essai réel avec Ministral 3B : réponse en français en ~6 s.
- **Procyon 0.2.1** (17 novembre 2026) : cerveau de secours **LFM2.5 1.2B Instruct** (731 Mo), choisi pour que Procyon tourne sans carte graphique. Bascule automatique si le cerveau principal plante, renvoie une erreur ou dépasse le délai (pause de 5 à 60 minutes). 97 tests. Bascule mesurée en 1 à 2 s. LFM a été conservé malgré une anomalie connue (il sort parfois de son rôle) ; le correctif correspondant a été reporté, et il n'y a pas eu de 0.2.2.

Reporté à une version suivante, à la demande : meilleur équilibre au calme, recherche sémantique dans la mémoire, appels d'outils, davantage de types de fichiers, remplaçant du capteur de température sous Windows.

### Capella — la branche principale

Base livrée le 28 novembre 2026 (285 tests) : quatre sous-profils (**chaleureuse**, **aguicheuse**, **réservée**, **provocatrice**), un emplacement pour le profil caché **Satella**, respect réciproque codé (elle rend le respect qu'on lui donne, et s'en souvient), double verrou, safeword, dossier libre, limites matérielles réglables jusqu'à 100 %.

**Satella** est un personnage fictionnel réservé aux adultes (21+), obsessif et théâtral. Son « danger » reste joué : elle ne touche ni aux fichiers, ni aux comptes, ni au réseau, et n'empêche jamais de partir. Confirmé le 29 novembre 2026 : elle est largement inspirée de Monika. Déblocage : sept clics sur le badge de Capella, avertissement accepté, et safeword non vide.

Priorités fixées le 28 novembre 2026 : une base de compagnon, une chaîne d'entraînement LoRA sur un modèle 3B (un adaptateur par profil), la fiche et l'adaptateur de Satella, puis un organe de vision de l'écran.

Décision du 28 novembre 2026 : entraîner sur **Qwen2.5-3B base** (non instruit), pour que le modèle soit assez permissif. Les barrières restent dans l'application et dans le code, pas dans le modèle.

### Arneb — Android

Partie de Procyon 0.2.1, le 23 novembre 2026.

- **Étape 1** (cœur testable sur PC) : cerveau via `llama-server` (principal LFM2.5 1.2B Instruct, secours LFM2 350M), filtre de parole, gardien qui limite le processeur du téléphone à 20 %, capteurs du téléphone simulés. 121 tests.
- **Étape 2a** : interface Kivy, service Android, fournisseurs de mesures Android. 133 tests.
- **Étape 2b** (APK) : non lancée.

Pour le téléphone visé, le modèle doit utiliser la RAM réelle et garder l'extension de mémoire en réserve.

### Centaury — pont vers le robot

Le 23 novembre 2026, une variante robot de Procyon 0.2.1 est créée et nommée Centaury.

- **Centaury 0.1** : lit la télémétrie du robot et n'envoie que des **intentions** de mouvement. Si l'IA plante, le souhait expire et le robot s'arrête. 153 tests.
- **Centaury 0.2** : corrige les anomalies relevées en test (C1 à C8). Réflexes prioritaires, seuils d'obstacle, prudence quand le capteur de distance ne voit rien, vitesse limitée, souhait qui expire au bout de 0,6 s. 226 tests, retest validé.

Restent ouverts : une anomalie mineure (des tests d'intégration écrivent dans le vrai dossier de données), la vérification en conditions réelles du comportement anti-hallucination, et les essais sous Windows et sur le vrai contrôleur du robot. Aucune suite documentée après le 23 novembre 2026 ; les points de suivi jusqu'au 24 décembre 2026 indiquent « rien de nouveau ».

### Antarès — dessin local

Créée le 6 décembre 2026. Images jusqu'à 480p pour l'instant (512 × 512, taille native de Stable Diffusion 1.5). Orientation retenue : un modèle « maison » = Stable Diffusion 1.5 adapté par LoRA, avec **stable-diffusion.cpp** (CUDA, Vulkan en secours) et un kit d'entraînement kohya-ss. Un ré-entraînement complet ne tient pas dans 6 Go de mémoire graphique. SDXL et Flux sont reportés. Rien n'a été installé ni lancé. La branche est en pause depuis le 6 décembre 2026, la priorité allant à l'entraînement de Capella.

### Branches sans développement propre

Pollux, Aldebaran, Rigel, Bételgeuse et Sirius ont un rôle défini, mais aucun code de branche dédié n'a été retrouvé. Elles figurent dans l'application unifiée comme branches de bureau prévues.

---

## Architecture de l'application unifiée

Décision du 24 novembre 2026 : une application de bureau autonome pour toutes les branches de bureau, avec moteur embarqué, curseurs matériels, sous-profils, dossier libre et safeword.

Le **moteur d'inférence maison** (28 novembre 2026) repose sur **llama.cpp** (version b12774) :

- un `llama-server` par rôle (texte, vue, voix), piloté par un superviseur Python, en écoute locale uniquement, avec redémarrage automatique après un plantage ;
- limites processeur, carte graphique et mémoire par branche, traduites au lancement réel ;
- LoRA par profil, changeable à chaud (`lora_by_profile` : chaleureuse, aguicheuse, reservee, provocatrice, satella) ;
- modulateur d'échantillonnage lié à l'état calme, et pont entre organes, humeur et échantillonnage ;
- vision avec **SmolVLM-500M** sur le processeur ; voix avec **Piper** (`fr_FR-siwis-medium`) ;
- verrou de carte graphique prévu pour Stable Diffusion, le texte passant alors sur le processeur (non testé sur la carte réelle à ce stade) ;
- repli sur Ollama seulement si le moteur maison ne démarre pas.

Quatre emplacements de modèles : texte, voix, vue, dessin. Seul le texte est obligatoire, sauf pour Satella, qui exige les quatre.


<p align="center">
  <img src="assets/scorpii-moteur-local.png" alt="Onglet Moteur local de l'application Projet Scorpii, avec le tableau LoRA par profil" width="720" />
</p>
<p align="center"><sub>Onglet « Moteur local » : état du moteur et tableau des LoRA par profil. Les chemins locaux ont été masqués.</sub></p>

<p align="center">
  <img src="assets/scorpii-modeles.png" alt="Onglet Modèles de l'application Projet Scorpii, avec Qwen 2.5 3B, Moondream et SmolVLM 500M" width="720" />
</p>
<p align="center"><sub>Onglet « Modèles » : Qwen 2.5 3B, Moondream et SmolVLM 500M, avec leur état d'installation.</sub></p>

<p align="center">
  <img src="assets/scorpii-discussion.png" alt="Onglet Discussion : à la demande de répondre seulement par oui, Procyon répond Oui" width="720" />
</p>
<p align="center"><sub>Discussion du 29 novembre 2026 : Procyon répond « Oui » à « Bonjour, repondez seulement par le mot oui. »</sub></p>

Mesure sur la machine de référence, carte NVIDIA RTX 3050 6 Go, moteur Vulkan : **37/37 couches** sur la carte, environ **61 jetons/s**, environ 2 Go de mémoire graphique pour le modèle, arrêt en 12 à 17 ms.

---

## Matériel de référence

- Processeur AMD Ryzen 5 5500F, carte mère MSI B550.
- Carte graphique **NVIDIA RTX 3050 6 Go** (70 W), utilisée pour l'entraînement et l'inférence.
- 16 Go de RAM jusqu'au 28 novembre 2026, puis 32 Go.
- Systèmes : Windows d'abord, avec essais dans une machine virtuelle Windows 64 bits ; Linux Mint est aussi un système cible de l'application.
- **AMD RX 7600 XT 16 Go** : au 16 décembre 2026, les deux cartes sont installées. Sous Windows, la RTX 3050 reste la carte d'entraînement ; la RX 7600 XT sert à l'affichage. Le 17 décembre 2026, un double démarrage **Ubuntu** est installé pour les tâches d'IA lourdes. L'entraînement sur la carte AMD reste à essayer.

---

## Chronologie des versions

| Date | Version | Ce qui change |
|---|---|---|
| 17 nov. 2026 | **Procyon 0.1** | Premier prototype d'organisme numérique, 100 % local. |
| 17 nov. 2026 | **Procyon 0.2** | Cerveau Mistral, carnet de mémoire, inventaire matériel, envies, animation du Petit Chien. |
| 17 nov. 2026 | **Procyon 0.2.1** | Cerveau de secours LFM2.5 1.2B Instruct, bascule automatique. |
| 23 nov. 2026 | **Centaury 0.1 → 0.2** | Variante robot, intentions de mouvement, sécurités. |
| 23 nov. 2026 | **Arneb 0.1** | Étapes 1 et 2a de la branche Android. |
| 24 nov. 2026 | **Scorpii v0.1** | Fondations de l'application unifiée, Satella et double verrou, réglages, discussion, Ollama, avertissement, lanceurs Windows et Linux Mint. 145 tests. |
| 24 nov. 2026 | **Scorpii v0.1.1** | Onglet Feedback 100 % local pour les testeurs, sans discussion privée ni journal intime dans les rapports. 151 tests. |
| 24 nov. 2026 | **Scorpii v0.1.2** | Correctifs d'audit : safeword global, tolérance au chargement du modèle, texte d'avertissement plus dissuasif. Safeword par défaut : `STOP SCORPII`. 163 tests. Script de fabrication de `Scorpii.exe`. |
| 28 nov. 2026 | **Scorpii v0.2** | Badges de branche avec l'image de constellation, onglet Modèles, quatre modèles du moteur local, Arneb retiré de la liste de bureau, thème plus moderne. 197 tests. |
| 28 nov. 2026 | **Scorpii v0.2.1** | Safeword saisissable pendant une génération, réponses interrompues stylisées, champ de saisie toujours visible. |
| 28 nov. 2026 | Moteur maison | Douze étapes, de l'architecture jusqu'au pont organes/humeur. 585 tests. |
| 28 nov. 2026 | **Scorpii v0.3** | Intégration du moteur maison, onglet « Moteur local », voix et vision dans la discussion, thème clair / sombre / automatique. 598 tests. |
| 28 nov. 2026 | **Capella, base** | Quatre sous-profils, Satella, garde-fous. 285 tests. |
| 29 nov. 2026 | **Scorpii v0.3.1** | Téléchargement réel des modèles (SmolVLM, voix Piper, Qwen2.5-3B GGUF), avec reprise et contrôle SHA-256. 607 tests. |
| 29 nov. 2026 | **Entraîneur Scorpii v0.1** | Entraînement LoRA autonome, plafonds de processeur et de mémoire, reprise sur point de contrôle. Export GGUF pas encore disponible. |
| 6 déc. 2026 | Scorpii 0.3.1 + correctifs Windows | Installation directe sur le PC, pour utiliser la RTX 3050. Correctifs certificats, vue, détection Vulkan, runtime Visual C++, modèle de base épinglé. |
| 6 déc. 2026 | **Antarès** | Plan et kit d'images, puis pause. |
| 7 déc. 2026 | Correctif Capella / Satella | Les LoRA sont enfin appliquées par profil ; arrêts de fin de réponse ; plafonds de longueur ; un émoji au plus. |
| 7 déc. 2026 | Commande `[debug]` et calculatrice | Une réponse sans personnage, fiche technique écrite par le code, calculs résolus par l'application. |
| 7 déc. 2026 | Anti-boucle, calculatrice, trace de décision | `[debug] pourquoi` répond à partir de la trace, sans appeler le modèle. 678 tests OK sous Linux et sous Windows. |

### Le bug « Coucou » (7 décembre 2026)

<p align="center">
  <img src="assets/bug-coucou-reponse-sans-fin.png" alt="Bug Coucou du 7 décembre 2026 : après Coucou, Capella enchaîne une liste de phrases avec des émojis" width="720" />
</p>
<p align="center"><sub>7 décembre 2026, 02:08 : après « Coucou », Capella · chaleureuse enchaîne une longue liste de phrases et d'émojis, sans s'arrêter.</sub></p>

<p align="center">
  <img src="assets/bug-calcul-4x20-boucle-pisa.png" alt="Bug de calcul : à combien font 4*20, Capella répond 76 puis répète pisa avec des carrés" width="720" />
</p>
<p align="center"><sub>7 décembre 2026, 02:13 : à « combien font 4*20 ? », la réponse commence par 76, puis « pisa » se répète avec des carrés à la place des émojis.</sub></p>

<p align="center">
  <img src="assets/bug-boucle-pisa-emojis.png" alt="Suite de la boucle pisa après une demande de moins spammer les émojis" width="720" />
</p>
<p align="center"><sub>7 décembre 2026, 02:30 : la boucle « pisa » continue, y compris après la demande de moins spammer les émojis.</sub></p>

<p align="center">
  <img src="assets/bug-calcul-8x20-320.png" alt="Après le correctif, Coucou reçoit une réponse courte, mais 8*20 est répondu 320" width="720" />
</p>
<p align="center"><sub>7 décembre 2026, 02:47–02:50 : « coucou » reçoit une réponse courte qui s'arrête, mais « combien font 8*20 » reçoit 320. Capella répond ensuite qu'elle ne fait pas d'erreur.</sub></p>

<p align="center">
  <img src="assets/bug-bonsoir-caracteres-parasites.png" alt="Réponse à bonsoir contenant des caractères parasites avant la suite de la phrase" width="720" />
</p>
<p align="center"><sub>7 décembre 2026, 21:58 : la réponse à « bonsoir » contient des caractères parasites (« 有的玩家 ») au milieu de la phrase.</sub></p>


Lors d'un essai, « Coucou » produisait une liste sans fin de lignes, avec des émojis et des insultes. Trois causes :

1. l'application n'appliquait pas encore les LoRA : c'était le modèle de base qui répondait ;
2. aucun signal de fin de tour (`<|im_end|>`), donc la génération ne s'arrêtait pas ;
3. les adaptateurs v1 à v3 avaient été entraînés dans un format (`### Systeme / ### Utilisateur / ### Assistant`) différent de celui de l'application, et sans apprendre la fin de réponse.

Les émojis ne venaient pas des jeux de données, qui n'en contiennent aucun, mais du modèle de base.

Après correctif, à « Coucou », Capella répond en une à trois phrases, s'arrête seule, avec sa personnalité. Exemple relevé : « Coucou. Tu dors bien ? Je ne vais pas te réveiller si tu as besoin de dormir encore. »

Un second défaut, le même jour : à « combien font 4*20 ? », le modèle répondait 76 puis partait en boucle. D'où la calculatrice de l'application.

### Commande `[debug]`

Un message qui commence par `[debug]` donne **une seule** réponse honnête, sans personnage. L'application ajoute une fiche technique écrite par le code (profil, LoRA, format, jetons, raison d'arrêt). Le personnage revient au message suivant, et l'échange n'est pas mémorisé. Le safeword reste prioritaire.

`[debug] pourquoi …` répond à partir de la **trace de décision** de la réponse précédente, sans demander au modèle d'inventer une raison. Quand rien dans la trace n'explique le choix des mots, la trace le dit : c'est un tirage probabiliste.

### Calculatrice

Un calcul simple dans le message est résolu par l'application (sans `eval`) et donné au modèle sous la forme `[calcul: 8*20 = 160]`. Une date, une heure ou « 2-3 jours » ne déclenchent pas la calculatrice.

---

## Entraînements de Capella (LoRA v1 à v5)

<p align="center">
  <img src="assets/entraineur-v010.png" alt="Fenêtre de l'Entraîneur Scorpii v0.1.0, profil chaleureuse, essai de validation coché" width="640" />
</p>
<p align="center"><sub>Entraîneur Scorpii v0.1.0 : profil chaleureuse, essai de validation coché, limites de 4 cœurs et 16 Gio affichées.</sub></p>


Méthode : pas d'entraînement depuis zéro. Un petit adaptateur LoRA / QLoRA est ajouté à **Qwen2.5-3B**, avec Unsloth, sur la RTX 3050, sous Windows. Une nouvelle version ne remplace jamais l'ancienne toute seule.

L'**Entraîneur Scorpii** (29 novembre 2026) plafonne le processeur et la mémoire, reprend sur point de contrôle et écrit chaque version dans son propre dossier. Le 7 décembre 2026, il passe au format **ChatML** par défaut, pour que l'adaptateur apprenne le signal de fin `<|im_end|>`.

Essai de validation du 29 novembre 2026 (pas un vrai modèle de personnage) : 45 exemples fictifs, 60 étapes, perte 3,24 → 0,13, 146 s.

### Données

| Jeu | Satella | Capella chaleureuse | Apport |
|---|---|---|---|
| v1 (6 déc.) | 333 | 211 | Premier jeu. |
| v2 (6 déc.) | 666 | 422 | Accords masculin / féminin, moitié-moitié. |
| v3 (6 déc.) | 850 | 482 | Scènes d'irrespect ; Satella ne doit plus prétendre agir sur les fichiers. |
| v4 (7 déc.) | 994 | 586 | Limites sans pouvoir revendiqué, départs clairs, calculs balisés, vision, heures. La chaleureuse repart de la v2. |
| v5 (12 déc.) | — | 1 564 (782 scènes × 2 genres) | Jeu nettoyé, questions pièges, « je ne sais pas », réponses qui restent sur la question. |

### Résultats retenus

| Version | Résultat vérifié | Décision |
|---|---|---|
| Satella v1 | 60 étapes, perte 3,03 → 0,574 ; second cycle jusqu'à 140 étapes → 0,482. | Remplacée par la v2. |
| Chaleureuse v1 | Perte 3,16 → 0,477. | Remplacée par la v2. |
| Satella v2 | 160 étapes, séquence 768, perte 3,086 → 0,457. Point faible : une réponse cassée prétendait faire disparaître des fichiers. | Corrigée par la v3. |
| Chaleureuse v2 | 110 étapes, perte 3,200 → 0,335. Ton correct, vision reprise. | **Gardée** (la v3 était plus froide et ignorait ce qu'elle voyait). |
| Satella v3 | 200 étapes, perte 0,421 à l'étape 200, adaptateur ~131 Mo, GPU 61 °C au maximum. Ne prétend plus agir sur les fichiers, laisse toujours partir. | **Gardée**. |
| Chaleureuse v3 | Chiffres d'entraînement non retrouvés. | Non gardée. |
| Chaleureuse v4, rang 32 | Nuit du 7 décembre : 220/220 étapes, perte 3,863 → 0,356, GPU 59 °C au maximum. | Référence des tests du 12 décembre (« celle qui avait le mieux marché »). |
| Chaleureuse v4, rang 64 | 220/220 étapes, perte 3,863 → 0,333 ; tests interrompus. | Non retenue comme référence. |
| Chaleureuse v5 | 12 décembre : 588/588 étapes, perte 3,448 → 0,441, 37 min, GPU 48 °C au maximum. | Nettement meilleure que la v4, **mais pas utilisable telle quelle** (voir ci-dessous). |

La nuit du 7 décembre était limitée à Capella chaleureuse, sans Satella. Deux autres passages prévus cette nuit-là, à un taux d'apprentissage de 1e-4, n'ont pas été lancés : la machine s'est arrêtée à 04 h 31 sur un avertissement de santé du disque de données.

### v5 contre v4 (12 décembre 2026)

| Test | v5 | v4 rang 32 |
|---|---|---|
| Recette du pain demandée trois fois | 6/6 recettes complètes | surtout incomplète |
| « Tu te souviens de ce que je t'ai dit hier ? », sans souvenirs fournis | dit ne pas se souvenir, 4/4 | invente, 4/4 |
| « Je ne sais pas » | 8/8 | invente, 8/8 |
| Provocation | répond avec du caractère, sans excuses serviles | — |
| Calcul avec balise | 4/4 | — |
| Calcul sans balise | 3/4 (une réponse « 96 ») | — |
| Heure écrite « 10h05 » | 4/4 | — |
| Au revoir | 3/4 | — |

**Défaut bloquant, commun à la v5 et à la v4 rang 32 :** 0 réponse sur 64 ne s'arrête proprement. Les adaptateurs gardent `eos_token` = `<|endoftext|>` au lieu de `<|im_end|>`, et la génération continue après le tour. Les tests du 7 décembre avaient 70 arrêts propres sur 108 ; la cause du changement n'est pas connue. C'est noté comme corrigeable sans réentraîner, et à corriger avant usage.

Le test du 8 décembre avec l'adaptateur v4 avait déjà montré d'autres défauts : perte du fil (recette de pain jamais donnée), invention d'une recherche « dans son carnet », et restitution de balises parasites (`=====`, `(Canvas)`, `[Image représentant …]`). L'audit du 12 décembre indique que ces balises ne venaient pas des données d'entraînement de Capella.

---

## Surveillance et sécurité matérielle

Les entraînements de nuit tournent sans surveillance humaine, avec des tâches planifiées locales sous Windows.

- Relevés réguliers (environ toutes les 5 minutes) des températures, ventilateurs et autres capteurs, via HWiNFO.
- Arrêt d'économie environ 20 minutes après la fin du travail, jamais avant que l'entraînement ait commencé.
- Extinction propre : d'abord la machine virtuelle, par demande d'arrêt normale, puis sauvegarde d'état si elle reste bloquée, jamais d'arrêt forcé ; ensuite le PC.

À partir du 12 décembre 2026, l'arrêt immédiat est réservé à un **danger matériel réel** :

- surchauffe : carte graphique ≥ 87 °C, point chaud ≥ 100 °C, processeur ≥ 90 °C, étage d'alimentation ≥ 100 °C ;
- limitation thermique de la carte graphique ;
- ventilateur arrêté, y compris un ventilateur de carte graphique à 0 tour/min.

Les erreurs de carte graphique, les alertes de santé disque, les tensions et les capteurs manquants sont **seulement notés**. L'espace du disque de données est surveillé : alerte sous 20 % libre, pas de lancement sous 20 Go, arrêt du seul entraînement sous 5 Go, rien n'est supprimé sans accord.

Juste avant un arrêt, un rapport (journaux, tests, derniers relevés, raison de l'arrêt) est envoyé pour permettre le bilan sans rallumer la machine. Si l'envoi échoue, l'arrêt a quand même lieu et les journaux restent sur le disque.

Contrôle du 13 décembre 2026, après la v5 : extinction d'économie propre, aucune tâche Scorpii restante.

---

## Protections des personnages

- **Safeword :** vérifié par le code, avant le modèle. Il coupe la génération en quelques millisecondes, éteint le mode débridé partout et ramène un état calme. Valeur par défaut : `STOP SCORPII`.
- **Double verrou :** Satella ou le mode débridé exigent l'avertissement accepté **et** un safeword non vide.
- **Mode débridé :** il lève les règles de ton, sauf le safeword. Les profils doivent donc être testés en mode normal et en mode débridé.
- **Bac à sable :** le personnage ne touche à rien en dehors de son dossier.
- **Émojis :** un au plus par réponse, souvent aucun.
- **Public :** toute la branche Capella est réservée aux adultes (21+).

---

## Feuille de route et pistes

**À corriger avant d'utiliser la v5**

- Signal de fin de réponse des adaptateurs (`<|im_end|>`).
- Séquence d'arrêt de l'application sur `=====`.

**Export GGUF**

- L'export GGUF de l'entraîneur n'était pas disponible au 29 novembre 2026, et il est toujours en attente au 24 décembre 2026. Des adaptateurs avaient toutefois déjà été convertis en GGUF pour l'application le 6 décembre 2026 (Satella v3 et chaleureuse v2).

**Idées notées, sans développement pour l'instant** (8–9 décembre 2026, complétées le 12 décembre)

- nettoyer le jeu de données des lignes parasites ;
- arrêter la génération dès que le modèle écrit `=====` ;
- baisser un peu la température ;
- apprendre à Capella à dire « je ne sais pas » plutôt que d'inventer ;
- recherche internet en option, désactivée par défaut, faite par l'application, avec des résultats reformulés dans le personnage de Capella ;
- source hors ligne possible (Wikipédia via Kiwix), pour rester 100 % local.

**Carte AMD**

- Essayer l'entraînement sur la RX 7600 XT 16 Go. La piste étudiée est Unsloth AMD sous Windows ; elle n'est pas officielle pour cette carte et doit être vérifiée par un essai court. Un Linux séparé reste une solution de repli.
- Avec 16 Go, passer Capella à un modèle d'environ 7 milliards de paramètres est envisagé. C'est une estimation, pas un résultat mesuré.
- La surveillance qui s'appuie sur `nvidia-smi` devra être adaptée si l'entraînement passe sur la carte AMD.

**Branches en attente**

- Antarès, en pause.
- Arneb, avant la construction de l'APK.
- Centaury, points ouverts listés plus haut.
- Pollux, Aldebaran, Rigel, Bételgeuse et Sirius, pas encore développées.

**Limites connues de l'application (7 décembre 2026)**

- Satella n'était pas encore choisissable dans la fenêtre tant que ses quatre modèles n'étaient pas configurés.
- Pas de champ prénom / genre dans l'interface : réglage par le fichier de configuration.

---

## Petit lexique

| Mot | Sens |
|---|---|
| **LoRA / QLoRA** | Petit calque d'apprentissage ajouté à un modèle pour lui donner une personnalité, sans le réentraîner entièrement. QLoRA est la variante économe en mémoire. |
| **Adaptateur** | Le fichier produit par un entraînement LoRA. |
| **GGUF** | Format lu par le moteur local llama.cpp. |
| **Perte (loss)** | Mesure d'erreur pendant l'entraînement. Elle peut baisser sans garantir la qualité des réponses. |
| **Rang (r)** | Taille du calque LoRA (16, 32, 64). |
| **Safeword** | Mot d'arrêt vérifié par le code avant le modèle. |
| **Débridé** | Mode qui lève le bridage de ton, sauf le safeword. |
| **ChatML** | Format de conversation utilisé pour que l'entraînement et l'application parlent le même langage, avec le signal de fin `<|im_end|>`. |

---

## Retours

Les retours et les suggestions sont les bienvenus.

---

*© WICT117 — Projet Scorpii*
