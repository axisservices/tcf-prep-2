# AXIS Français

*Préparation au TCF. Anciennement « TCF PREP 2 ».*

**Logiciel de préparation au TCF (Test de connaissance du français), TCF Tout Public, TCF Canada et TCF DAP, et à
l'entretien Campus France, avec des informations générales sur Entrée express (Canada).**
Édité par **AXIS SERVICES**. Il fonctionne sur ordinateur Windows et sur téléphone Android,
entièrement hors ligne. Les deux versions se distribuent sur la même clé USB et s'installent sans connexion Internet.

> Ce dépôt présente l'organisation générale du projet. **Le code source et les contenus d'examens sont privés**
> et ne sont pas publiés ici.

---

## Ce que fait le logiciel

| Fonction | Description |
|---|---|
| **250 examens blancs** | 100 au format TCF Tout Public, 100 au format TCF Canada, 50 au format TCF DAP. Durées, nombre de questions et ordre des épreuves conformes aux formats officiels. Les examens DAP et les 50 premiers examens Canada (textes plus courts) sont composés à partir de la même banque de questions ; les examens Canada n° 51 à 100 ont leurs propres questions, avec des images, des textes longs et environ 25 minutes de documents sonores. |
| **5 épreuves** | Compréhension orale (avec documents sonores), maîtrise des structures de la langue, compréhension écrite, expression écrite, expression orale (enregistrement au micro). |
| **Résultats** | Score de 100 à 699, niveau du CECRL (A1 à C2) et niveau NCLC pour le TCF Canada. Corrigé détaillé, question par question. |
| **Bienvenue et guide** | Au premier lancement : prénom, projet et date du test, puis un guide en images. |
| **Petit test de niveau** | Facultatif : 15 questions qui s'adaptent aux réponses, environ 10 minutes. Il estime le niveau de départ. |
| **Programme du jour** | Deux ou trois exercices chaque jour, choisis selon le niveau, le projet et la date du test. |
| **Jours de suite et médailles** | Le compte des jours de travail qui se suivent, et 16 médailles à gagner. |
| **Expression du jour** | Une expression française courante, son sens et un exemple. |
| **Dossier de progression** | Une page au nom de l'élève, à enregistrer en PDF : niveaux estimés, du départ à aujourd'hui, courbe des notes, travail fait, médailles. |
| **Une seule épreuve** | Entraînement sur une épreuve au choix, avec le chronomètre du TCF, reprise possible et corrigé détaillé. |
| **Fiches de révision** | 37 fiches (grammaire, connecteurs, vocabulaire par thème, français du Québec), chacune avec un quiz de 6 questions expliquées. |
| **Dictionnaire du Québec** | 318 mots et expressions du français québécois, avec leur équivalent en français de France et une recherche par mot. |
| **Textes modèles** | 450 exemples de réponses pour l'expression écrite et 450 guides pour l'expression orale, avec recherche par mot. |
| **Correcteur de textes** | Souligne et explique les fautes d'un texte, sans Internet : accords, conjugaison, mots qui se ressemblent, orthographe. C'est une aide à la relecture, sans note : dans nos essais, il voit environ 8 fautes sur 10. |
| **Entraînement à l'oral** | Les trois tâches de l'expression orale : l'examinateur parle, l'élève répond au micro, puis se réécoute et lit son bilan (temps de parole, silences, thèmes abordés). 60 questions, 12 situations et 45 thèmes. |
| **Dictées** | 60 dictées, du niveau A1 au niveau C1, lues en entier puis par groupes de mots, avec la correction expliquée. |
| **Banque d'idées** | 45 thèmes de la tâche 3 : arguments pour et contre, exemples, et un plan qui se construit au fil des choix. |
| **Lettres et CV** | 25 modèles de lettres et un CV, à la française ou à la canadienne, à compléter et à enregistrer en PDF. |
| **Quiz** | Séries courtes de 10 ou 20 questions, au choix par épreuve et par niveau. Les questions jamais vues passent en premier. |
| **Réviser mes erreurs** | Les questions ratées sont gardées et proposées à nouveau jusqu'à ce qu'elles soient réussies. |
| **Ma progression** | Courbe des notes par épreuve, examen après examen. |
| **Conseils et orientation** | Point faible de l'élève, conseils selon son objectif (Canada, études, France), plan de révision, phrases utiles. |
| **Entretien Campus France** | Étapes de la procédure, 24 questions fréquentes avec conseils et exemples, fiche « Mon projet », simulation d'entretien chronométrée. |
| **Entrée express (Canada)** | Informations générales, avec leur date de vérification et les liens officiels : programmes, étapes, documents à cocher, délais, budget, calcul des points, arnaques à éviter. |
| **Conseils et recommandations** | Étapes de l'élève selon son projet, plan de travail jusqu'à la date du test. |
| **Essai du matériel** | Vérification du son et du micro avant de commencer un examen. |
| **Auto-évaluation** | Grille en 5 critères pour noter soi-même l'écrit et l'oral sur 20. |
| **Licence** | Licence à vie pour 1 ordinateur et 1 téléphone Android, activés avec le même code. Le logiciel fonctionne sans Internet. |

---

## Architecture

```
                 ┌─────────────────────── Poste AXIS SERVICES ───────────────────────┐
  Contenus  ───► │  AXIS STUDIO (outil interne, Windows)                             │
  (sources       │   relecture et validation · contrôle des examens · audio de       │
   privées)      │   synthèse · fabrication des packs · licences                     │
                 └───────────────┬───────────────────────────────┬──────────────────┘
                                 │ pack d'examens                 │ licence
                                 │ (signé et chiffré)             │ (code par WhatsApp)
                                 ▼                                ▼
                 ┌────────────────────── Appareils de l'élève ───────────────────────┐
  Clé USB ─────► │  AXIS Français (ordinateur Windows, téléphone Android)            │
                 │   100 % hors ligne : examens, quiz, résultats, progression        │
                 └───────────────────────────────────────────────────────────────────┘
```

**Principe :** toute la logique (formats officiels, déroulement d'un examen, calcul du score, licences, packs)
est regroupée dans une bibliothèque commune, sans interface, et testée automatiquement. Les deux applications ne
font que l'affichage.

---

## Organisation du projet

```
tcf-prep-v2/
├── packages/
│   └── tcf_core/           Bibliothèque commune (Dart pur)
│       ├── formats         formats officiels du TCF (épreuves, durées, nombre de questions)
│       ├── composition     assemblage d'un examen blanc à partir de la banque de questions
│       ├── session         déroulement d'un examen (réponses, minuteur, textes, enregistrements)
│       ├── score           barème : note 100-699, niveaux CECRL, table NCLC
│       ├── licence         licences et codes d'activation
│       ├── pack            lecture des packs d'examens signés et chiffrés
│       └── outils          contrôle des contenus, composition d'examens, fabrication de packs
│
├── apps/
│   ├── etudiant/           AXIS Français : l'application vendue (Flutter)
│   │   ├── écrans          activation, bienvenue, guide, petit test de niveau, accueil et programme du jour,
│   │   │                   parcours de l'élève, examen, résultats, quiz, fiches, modèles, conseils,
│   │   │                   entretien Campus France, Entrée express, recommandations,
│   │   │                   dictionnaire du Québec, correcteur, dictées, banque d'idées, oral,
│   │   │                   lettres et CV, essai du matériel, à propos
│   │   ├── progression     courbe, journal de travail, médailles, dossier en PDF
│   │   ├── téléphone       mise en page et gestes du téléphone (Android)
│   │   └── tests           tests unitaires + tests d'intégration sur Windows
│   └── studio/             AXIS STUDIO : l'outil interne (Flutter)
│       ├── validation      relecture des questions (valider / à corriger / refuser)
│       ├── examens         contrôle de conformité, fabrication du pack USB
│       └── licences        création des licences
│
├── outils/                 Chaîne audio et correcteur (Python)
│   ├── correcteur          correcteur de textes : Grammalecte et règles AXIS
│   ├── fabrication         synthèse vocale des documents sonores, une voix par personnage
│   ├── vérification        débit, hauteur de voix, répliques manquantes
│   └── compression         conversion en MP3
│
├── packaging/              Installateur Windows, notices
├── docs/                   Cahier des charges, architecture, format des contenus, licences
└── contenus/               (privé) banque de questions, examens, audios
```

---

## Technologies

| Domaine | Outil |
|---|---|
| Applications | Flutter / Dart (Windows et Android, même base de code) |
| Documents sonores | Supertonic 3 (synthèse vocale, hors ligne) : six voix, trois femmes et trois hommes |
| Correcteur de textes | Grammalecte (logiciel libre) et règles AXIS, avec Python, hors ligne |
| Contrôle qualité audio | Vosk (reconnaissance vocale hors ligne) : chaque audio est réécouté automatiquement |
| Installateur | Inno Setup (Windows) ; application signée, installée depuis la clé USB (Android) |
| Suivi du code | Git |

## Qualité

- **Tests automatiques** : tests unitaires de la logique, et tests d'intégration qui pilotent la vraie
  application Windows (examen complet, une seule épreuve, audio, quiz, fiches, textes modèles, conseils, entretien, correcteur, dictées, oral, lettres, progression, auto-évaluation, activation).
- **Téléphone** : chaque page est vérifiée à quatre tailles d'écran, du petit téléphone à la tablette ; l'application a ensuite
  été installée, activée et essayée sur un vrai téléphone Android.
- **Contrôle des contenus** : chaque examen est vérifié contre le format officiel avant d'entrer dans un pack.
- **Contrôle du correcteur** : une faute est ajoutée dans 4 241 phrases justes, puis on compte celles que le correcteur voit
  (environ 8 sur 10) et ses remarques inutiles.
- **Contrôle audio** : les 6 011 audios (examens, dictées, oral) ont été refaits pour la version 2.7. Chaque phrase est réécoutée
  par reconnaissance vocale, puis relue quand un mot semble mal dit ; la fin des mots, les liaisons et les nombres ont leur propre contrôle,
  avec les anciens audios comme point de comparaison.

## Contenus

Les questions, textes, documents sonores et sujets sont des **contenus originaux** écrits pour AXIS Français. Ce ne
sont pas des sujets officiels. Ils ont été rédigés et relus avec l'aide d'une intelligence artificielle (Claude).

## Crédits

Toutes les voix sont des **voix de synthèse**, produites avec le modèle **Supertonic 3** de Supertone (licence BigScience Open RAIL-M).
Ni le modèle ni son programme ne sont livrés avec le logiciel : seulement les fichiers son.

Correcteur de textes : **Grammalecte** 2.3.0 (licence GNU GPL v3, et MPL 2.0 pour `graphspell`), règles AXIS (GNU GPL v3) et
**Python** (licence PSF). Leur code source et leurs licences sont livrés avec le logiciel, dans le dossier `correcteur`.

## Avertissement

AXIS Français est un outil d'entraînement indépendant. Il n'est ni édité ni approuvé par France Éducation
international, qui organise le TCF. « TCF » est une marque de France Éducation international. AXIS SERVICES n'a pas
de lien avec Campus France ni avec le gouvernement du Canada, et n'est pas un représentant autorisé en immigration. Les notes affichées
par le logiciel sont des estimations ; seul le vrai TCF donne un résultat officiel.

## Contact

**AXIS SERVICES** — WhatsApp : 0540 07 93 28 — Site web : https://axisservices.github.io

---

© AXIS SERVICES. Tous droits réservés. Ce dépôt ne contient aucun code source ; la présentation qu'il contient ne
peut pas être réutilisée sans autorisation.
