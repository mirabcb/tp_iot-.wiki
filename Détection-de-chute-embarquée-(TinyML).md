# Détection de chute embarquée (TinyML) et assistant « Vigi » : ESP32, Edge Impulse, MQTT et Node-RED

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie TinyML**
**Thématique choisie : maintien à domicile et autonomie**

Dans la partie Infrastructure, nous avons construit un moniteur cardiaque connecté. Dans cette partie, nous ajoutons au **nœud principal** un accéléromètre (MPU6050) et un **modèle TinyML** qui tourne **directement sur l'ESP32**. Il reconnaît trois situations : **marche**, **normal** (s'asseoir, se lever, se pencher…) et **chute**.

Quand une chute est confirmée :
- la LED du nœud de pilotage s'allume ;
- une alarme apparaît sur le dashboard, avec un son ;
- l'assistant **« Vigi »** demande à la personne si elle va bien.

Le bouton du nœud de pilotage permet d'acquitter l'alarme. Le modèle sert aussi à suivre le **temps de marche** quotidien, pour lutter contre la sédentarité.

---

## Sommaire
1. [Cas d'usage et classes](#1-cas-dusage-et-classes)
2. [Architecture](#2-architecture)
3. [Matériel et câblage](#3-matériel-et-câblage)
4. [Les données](#4-les-données)
5. [Edge Impulse : la chaîne de traitement](#5-edge-impulse--la-chaîne-de-traitement)
6. [Résultats](#6-résultats)
7. [Déploiement sur l'ESP32](#7-déploiement-sur-lesp32)
8. [Test sur la carte](#8-test-sur-la-carte)
9. [Node-RED](#9-node-red)
10. [Assistant « Vigi » et alertes](#10-assistant-vigi-et-alertes)
11. [Démonstration](#11-démonstration)
12. [Difficultés rencontrées](#12-difficultés-rencontrées)
13. [Limites](#13-limites)
14. [Améliorations possibles](#14-améliorations-possibles)
15. [Références](#15-références)

---

## 1. Cas d'usage et classes

Les chutes sont une cause fréquente d'accident chez les personnes âgées. Après une chute, la personne ne peut parfois ni se relever ni appeler à l'aide. Le système détecte la chute sans action de la personne, puis lui demande si elle va bien.

| Classe | Mouvements | Rôle dans le système |
|---|---|---|
| `marche` | marcher, monter et descendre des escaliers | Compter le temps de marche de la journée |
| `normal` | s'asseoir, se lever, se coucher, se pencher, rester debout | Situation normale |
| `chute` | chutes en avant, en arrière, sur le côté | Alarme, LED, assistant |

Un seul modèle est utilisé : il classe chaque fenêtre de 2 secondes dans l'une de ces trois classes.

---

## 2. Architecture

```mermaid
flowchart LR
  MPU["MPU6050<br/>accéléromètre 50 Hz"] -->|"I2C bus 1 (GPIO25/26)"| P
  MAX["MAX30102<br/>BPM, SpO2"] -->|"I2C bus 1 (GPIO25/26)"| P
  subgraph P["ESP32 nœud principal"]
    direction TB
    F["Fenêtre glissante 2 s"] --> S["Spectral Analysis"] --> NN["Réseau de neurones int8<br/>marche / normal / chute"] --> V["Vote 2 fenêtres sur 3"]
  end
  P -->|"I2C bus 0 : code d'erreur"| D["ESP32 diagnostic"]
  P -->|"MQTT projet/tinyml/result<br/>projet/principal/chute"| B[("Mosquitto<br/>Raspberry Pi")]
  B --> NR["Node-RED<br/>onglets TinyML + Assistant"]
  NR -->|"projet/tinyml/seuil"| B
  NR -->|"esp32/output (LED)"| B
  B --> L["ESP32 pilotage<br/>LED + bouton"]
  L -->|"esp32/button1"| B
```

**Ce qui change par rapport à la partie Infrastructure :**
- **Nœud principal** : ajout du MPU6050 et du modèle TinyML, exécuté toutes les 500 ms.
- **Node-RED** : deux nouveaux onglets, « TinyML » et « Assistant ». Les onglets de la partie Infrastructure ne sont pas modifiés.
- **Nœud de diagnostic** : trois nouveaux codes d'erreur (11, 12, 13).
- **Nœud de pilotage** : aucun changement matériel.

### Topics MQTT ajoutés

| Topic | Émetteur → récepteur | Contenu |
|---|---|---|
| `projet/tinyml/result` | Principal → Node-RED | Résultat de chaque inférence (classe, confiance, probabilités) |
| `projet/principal/chute` | Principal → Node-RED | Chute confirmée par le vote |
| `projet/tinyml/seuil` | Node-RED → Principal | Seuil de confiance « chute » (0,50 à 0,99), réglé sur le dashboard |

Exemple de message publié sur `projet/tinyml/result` :
```json
{"classe":"normal","confiance":0.95,"inference_ms":7}
```

---

## 3. Matériel et câblage

| Qté | Composant | Référence |
|---|---|---|
| 1 | Accéléromètre et gyroscope 6 axes | MPU6050 (module GY-521), I2C, adresse 0x68 |

Le MPU6050 est branché **en parallèle du MAX30102**, sur le même bus I2C du nœud principal. Les adresses sont différentes (0x57 pour le MAX30102, 0x68 pour le MPU6050).

| MPU6050 (GY-521) | ESP32 principal |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO25 (même fil que le SDA du MAX30102) |
| SCL | GPIO26 (même fil que le SCL du MAX30102) |

L'entrée AD0 du module est reliée à GND (adresse 0x68).

**Conseil :** pour la démonstration, utilisez des fils courts et de bonne qualité, et alimentez le boîtier par une batterie externe.

---

## 4. Les données

Nous utilisons uniquement des **données réelles** : le jeu open source SisFall.

### 4.1 SisFall

| | |
|---|---|
| **Nom** | SisFall: A Fall and Movement Dataset |
| **Auteurs** | A. Sucerquia, J. D. López, J. F. Vargas-Bonilla |
| **Publication** | *Sensors* 2017, 17(1), 198, doi:[10.3390/s17010198](https://doi.org/10.3390/s17010198) |
| **Licence** | CC BY 4.0 |
| **Capteur** | Accéléromètre ADXL345 (±16 g), porté à la taille, à 200 Hz |
| **Lien de téléchargement** | À COMPLÉTER (lien utilisé par l'équipe) |

**Correspondance avec notre capteur :**

| | SisFall | Notre système |
|---|---|---|
| Type de signal | accélération 3 axes | accélération 3 axes |
| Position | taille | ceinture |
| Plage | ±16 g | ±16 g (registre `0x1C = 0x18`) |
| Fréquence | 200 Hz | 50 Hz (après rééchantillonnage) |
| Unité | m/s² | m/s² |

### 4.2 Préparation (script Python)

Le script `tinyml/sisfall_3classes_edge_impulse.py` produit les fichiers CSV pour Edge Impulse.

| Étape | Traitement |
|---|---|
| Conversion | valeur brute × (2 × 16 / 2¹³) × 9,80665 → m/s² |
| Rééchantillonnage | 200 Hz → 50 Hz, par moyenne de 4 échantillons |
| Étiquetage | D01–D06 → `marche` ; D07–D17 et D19 → `normal` ; F01–F15 → `chute` ; D18 exclu |
| Fenêtres | chute : fenêtre centrée sur le pic d'accélération ; marche et normal : fenêtres de 3 s |
| Séparation par sujet | sujets SA19–SA23 et SE12–SE15 pour le test ; les autres pour l'entraînement |
| Export | un CSV par fenêtre, avec le nom `classe.activité_sujet_essai.csv` |

### 4.3 Répartition obtenue

| Classe | Entraînement | Test |
|---|---|---|
| marche | 1 422 | 372 |
| normal | 1 416 | 372 |
| chute | 1 425 | 373 |
| **Total** | **4 263** | **1 117** |

### 4.4 Import dans Edge Impulse
1. *Data acquisition* → *Add data* → *Upload data*.
2. Sélectionner le dossier `training`, catégorie **Training**, option *Infer label from filename*.
3. Refaire la même opération avec le dossier `testing`, catégorie **Test**.

---

## 5. Edge Impulse : la chaîne de traitement

### 5.1 Fenêtre (*Time series data*)

| Paramètre | Valeur |
|---|---|
| Axes | `accX`, `accY`, `accZ` |
| Window size | 2000 ms |
| Window increase (stride) | 500 ms |
| Frequency | 50 Hz |
| Zero-pad data | coché |

### 5.2 Traitement du signal (*Spectral Analysis*)

| Paramètre | Valeur |
|---|---|
| Filter | none |
| Analysis | FFT, longueur 16 |
| Take log of spectrum | coché |
| Overlap FFT frames | coché |

### 5.3 Classifieur (*Classification*)

| Hyperparamètre | Valeur |
|---|---|
| Architecture | À COMPLÉTER (ex. Dense 20 → Dense 10 → sortie 3 classes) |
| Training cycles | 50 |
| Learning rate | 0,001 |
| Batch size | 32 |
| Validation set size | 20 % |

**Piège rencontré :** l'erreur *« Explicit validation split is enabled, but this project has no validation samples »* apparaît si l'option **Explicit validation set** est activée. Il faut la désactiver dans *Data acquisition* → *Advanced settings*, puis remettre la taille de validation à 20 %.

---

## 6. Résultats

### 6.1 Entraînement (validation)

| Accuracy | Loss |
|---|---|
| À COMPLÉTER | À COMPLÉTER |

### 6.2 Jeu de test (personnes jamais vues)

**Matrice de confusion (%)** : À COMPLÉTER

| Réel ↓ / Prédit → | marche | normal | chute |
|---|---|---|---|
| **marche** | | | |
| **normal** | | | |
| **chute** | | | |

| Métrique | marche | normal | chute |
|---|---|---|---|
| Précision | | | |
| Rappel | | | |
| F1 | | | |

**Définitions :**
- **Précision** : parmi les fenêtres prédites « chute », combien sont de vraies chutes (une précision faible donne de fausses alarmes).
- **Rappel** : parmi les vraies chutes, combien sont détectées (un rappel faible signifie des chutes ratées).
- **F1** = 2 × précision × rappel / (précision + rappel).

### 6.3 Analyse des erreurs

À COMPLÉTER à partir de votre matrice : quelles classes se confondent, et sur quels mouvements (filtre « incorrect » dans *Model testing*).

### 6.4 Version int8 ou float32

| Version | Précision (test) | F1 chute | Latence (Edge Impulse) | RAM | Flash |
|---|---|---|---|---|---|
| float32 | À COMPLÉTER | | | | |
| **int8 (retenue)** | À COMPLÉTER | | | | |

**Choix :** int8 avec l'EON Compiler, pour réduire la taille du modèle. À COMPLÉTER : écart de précision observé.

---

## 7. Déploiement sur l'ESP32

### 7.1 Export
1. *Deployment* → **Arduino library**.
2. *Inference engine* : **EON Compiler** ; *Model optimizations* : **Quantized (int8)**.
3. *Build*. Le fichier zip est téléchargé.

### 7.2 Installation dans l'Arduino IDE
1. *Croquis* → *Inclure une bibliothèque* → *Ajouter la bibliothèque .ZIP…*.
2. Vérifier que `#include` dans `noeud_principal.ino` correspond au nom de la bibliothèque.
3. Compiler. La première compilation est longue.

### 7.3 Ce que fait le code
| Bloc | Rôle |
|---|---|
| `mpuInit()` / `mpuLire()` | Configure le MPU6050 (réveil `0x6B`, ±16 g `0x1C`, filtre `0x1A`) et lit les 3 axes |
| `MAP_X/Y/Z` | Réoriente les axes pour retrouver l'orientation de SisFall |
| Boucle d'acquisition | Lit le capteur toutes les 20 ms, sans `delay()` |
| `inferer()` | Lance le modèle, récupère la classe, la confiance et la probabilité `chute`, applique le vote, publie en MQTT |
| Fenêtre glissante | Après chaque inférence, garde 75 échantillons et attend 25 nouveaux (une inférence toutes les 500 ms) |
| `mesureCardiaque()` | Lecture du MAX30102 après l'inférence |
| `calculerCode()` | Code d'erreur envoyé au diagnostic (chute, WiFi, capteur cardiaque, MPU, modèle, température) |

**Vote :** une chute est confirmée si **2 des 3 dernières fenêtres** dépassent le seuil de confiance (0,80 par défaut, réglable depuis le dashboard).

### 7.4 Réglage de l'orientation
1. Activer `#define MODE_CALIB 1`, téléverser, se tenir debout, capteur à la ceinture.
2. La valeur ≈ −9,8 doit apparaître sur l'axe vertical. Sinon, adapter les macros `MAP_*`.
3. Remettre `MODE_CALIB 0` et reporter les mêmes réglages dans `data_forwarder.ino`.

### 7.5 Sortie du Serial Monitor (115200 bauds)
```text
[TINYML] classe=marche confiance=0.91 p_chute=0.02 vote=0/3 temps=12 ms
[TINYML] classe=normal confiance=0.88 p_chute=0.05 vote=0/3 temps=12 ms
[TINYML] classe=chute confiance=0.95 p_chute=0.95 vote=2/3 temps=12 ms
>>> CHUTE DETECTEE (p=0.95, vote 2/3)
```
À COMPLÉTER : remplacer par une vraie copie de votre Serial Monitor.

---

## 8. Test sur la carte

La page **« Test du modèle »** du dashboard calcule la qualité avec le vrai capteur et le vrai ESP32 :
1. Choisir la classe réellement effectuée et une durée (6 s par défaut).
2. Lancer l'essai, puis effectuer le mouvement.
3. Un essai est classé « chute » si une chute a été confirmée par le vote pendant l'essai, sinon par la classe majoritaire.
4. Le tableau met à jour la matrice de confusion, la précision, le rappel et le F1.

**Protocole :** À COMPLÉTER (nombre d'essais par classe, personne qui réalise les essais).

| Réel ↓ / Prédit → | marche | normal | chute |
|---|---|---|---|
| **marche** | | | |
| **normal** | | | |
| **chute** | | | |

**Performances mesurées sur la carte :**

| | Valeur |
|---|---|
| Temps d'inférence | À COMPLÉTER ms |
| Flash utilisée | À COMPLÉTER octets |
| RAM utilisée | À COMPLÉTER octets |

**Comparaison avec Edge Impulse :** À COMPLÉTER (expliquez les écarts : personne différente, MPU6050 au lieu de l'ADXL345, orientation).

---

## 9. Node-RED

### 9.1 Installation
1. Sauvegarder le flux actuel du Raspberry (`~/.node-red/flows.json`).
2. Remplacer le fichier de flux par la version fournie par l'équipe, puis redémarrer Node-RED.
3. Vérifier que les onglets **TinyML** et **Assistant** sont présents, et qu'il n'y a pas de nœud en erreur.
4. Dashboard : `http://172.18.32.39:1880/ui`, puis menu ☰ → **Détection de chute**.

**Attention :** importer un onglet dans un flux qui le contient déjà crée des doublons. Préférez le remplacement du fichier de flux.

### 9.2 Organisation de l'onglet TinyML

| Bloc | Rôle | Affichage |
|---|---|---|
| Résultat du modèle | Met en forme la classe, la confiance et les probabilités | Classe prédite, jauge, graphique, temps d'inférence |
| Alerte chute | Gère l'alarme et la LED | Texte d'alerte, bouton Acquitter, curseur du seuil |
| Son de chute | Joue l'alerte sonore sur le PC | Bouton de sirène (voir 9.3) |
| Historique | Une ligne à chaque changement de classe | Tableau des 10 dernières entrées |
| Objectif de marche | Cumule le temps de marche, rappelle à 13 h et 17 h | Jauge et réglages |
| Test qualité | Matrice de confusion et F1 | Page « Test du modèle » |

### 9.3 Son de l'alarme chute
- L'alerte sonore est déclenchée **au même instant** que l'alerte visuelle.
- Le navigateur bloque le son tant qu'aucun clic n'a eu lieu sur la page : cliquez une fois sur le bouton de sirène après chaque rechargement.
- Pour un son automatique, lancez Chrome sur le PC d'affichage avec le paramètre `--autoplay-policy=no-user-gesture-required`.
- Test : `mosquitto_pub -h 172.18.32.39 -t projet/principal/chute -m '{"confiance":0.95,"votes":2}'`, puis acquittez avec `mosquitto_pub -h 172.18.32.39 -t esp32/button1 -m down`.

### 9.4 Logique de l'alarme chute
```text
Chute confirmée (vote 2/3)
   │  LED ON · popup · son « Alerte, chute détectée »
   ├── bouton physique avant 30 s ──► fausse alerte · LED OFF · son OFF
   ├── réponse « je vais bien » à Vigi ──► alerte acquittée
   └── aucune réponse après 30 s ──► « Urgence » · contacts d'urgence prévenus
```

---

## 10. Assistant « Vigi » et alertes

### 10.1 Principe
Vigi dialogue avec la personne par écrit et à voix haute. **Le LLM ne décide jamais seul** : il sert uniquement à dialoguer et à comprendre la réponse. Ce sont les règles du nœud « Agent (décisions) » qui décident de prévenir un contact et quand.

Si le LLM est désactivé, n'est pas joignable, ou ne répond pas en 10 secondes, un **mode de secours par mots-clés** prend le relais. La chaîne de sécurité fonctionne donc sans Internet.

### 10.2 Configurer le LLM
1. Choisir un fournisseur compatible OpenAI. Nous avons utilisé **Groq** (accès gratuit, sans carte bancaire).
2. Nœud **« Préparer requête LLM »** : `url: 'https://api.groq.com/openai/v1/chat/completions'` et `model: 'openai/gpt-oss-120b'`.
3. Nœud **« Appel LLM »** → *Authentification* : **Jeton porteur (Bearer)** → coller la clé → *Done* → *Deploy*. La clé est stockée par Node-RED et n'est pas dans le fichier de flux.
4. Activer « Utiliser le LLM » sur la page Assistant, puis tester « Je vais bien ».

**Vérifier si le LLM répond :** le nœud « Lire réponse LLM » affiche une pastille verte avec l'intention (succès) ou « erreur LLM » en rouge (échec). En cas d'erreur, le panneau Debug indique le code HTTP.

À COMPLÉTER : le résultat de votre test (réponse obtenue, ou code d'erreur rencontré).

### 10.3 Déclencheurs

| Situation | Déclencheur | Délai avant alerte automatique |
|---|---|---|
| Chute | TinyML (vote 2/3) | 30 s |
| SpO2 basse | SpO2 < 92 % pendant 30 s, doigt posé | 45 s |
| BPM élevé au repos | BPM > 120 pendant 30 s, sans marche détectée | 45 s |
| BPM bas | BPM < 45 pendant 30 s | 45 s |
| Tension très élevée | ≥ 180/110, saisie manuelle | 60 s |
| Rappel de marche | 13 h / 17 h, objectif non atteint | pas d'escalade |

Le BPM élevé n'est signalé qu'au repos : c'est une combinaison du TinyML et du MAX30102.

### 10.4 Contacts et envoi des alertes
- La page **Contacts** permet d'ajouter, modifier et supprimer une personne. La liste est enregistrée sur le Raspberry (`contacts_vigisenior.json`), et **n'est pas dans le fichier de flux** : aucun numéro n'est publié sur GitHub.
- Le nœud « Envoyer l'alerte » propose trois modes : `simulation` (par défaut, affichage dans le journal), `ntfy` (notification sur téléphone) et `twilio` (SMS).
- Les numéros d'urgence (15, 112, 18, 17, 114) sont toujours simulés.

À COMPLÉTER : mode réellement utilisé pour la démonstration, et résultat du test (ntfy ou simulation).

---

## 11. Démonstration

| # | Action | Résultat attendu | ✔ |
|---|---|---|---|
| 1 | Marcher avec le boîtier | Classe `marche`, minutes de marche qui augmentent | |
| 2 | S'asseoir, se lever | Classe `normal` | |
| 3 | Chute sur un coussin | LED, popup, son, Vigi demande si la personne va bien | |
| 4 | Bouton physique avant 30 s | Fausse alerte, LED éteinte, son arrêté | |
| 5 | Chute sans réponse | Après 30 s : urgence, contacts prévenus | |
| 6 | Débrancher le MPU6050 | Code 12 sur le diagnostic, BPM toujours affiché | |
| 7 | Saisir la tension 185/110 | Vigi pose une question | |
| 8 | Test du modèle, 10 essais par classe | Matrice de confusion et F1 | |

À COMPLÉTER : cochez les tests réellement réalisés, et ajoutez une photo ou une vidéo pour chacun.

---

## 12. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| *« Explicit validation split is enabled… »* | Option Explicit validation set activée | La désactiver, remettre 20 % de validation |
| Valeurs SisFall brutes | Données non converties | Conversion en m/s² (section 4.2) |
| Onglet importé avec nœuds mal configurés | Fichier prévu pour une autre version du dashboard | Utiliser les nœuds de l'ancien dashboard (`ui_*`) |
| Import dupliquant les onglets | Import d'un onglet déjà présent | Remplacer le fichier de flux |
| Clé API refusée (402, 404) | Facturation non configurée, puis nom de modèle retiré | Compte activé, modèle remplacé par `openai/gpt-oss-120b` |
| Son non automatique | Restriction du navigateur | Clic sur la sirène, ou paramètre `--autoplay-policy` |
| À COMPLÉTER | | |

---

## 13. Limites

- **Données** : SisFall est un jeu de données simulé en laboratoire, avec des chutes jouées par des adultes. Les chutes réelles de personnes âgées peuvent être différentes.
- **Capteur** : ADXL345 dans le jeu de données, MPU6050 dans notre montage. L'orientation de la ceinture peut varier.
- **Fenêtre courte** (2 s) : le modèle ne voit pas l'immobilité prolongée après une chute.
- **Confusions** possibles avec des gestes brusques (s'asseoir vite, s'effondrer dans un fauteuil).
- **SpO2 et BPM** : le MAX30102 n'est pas un dispositif médical et il est sensible aux mouvements. La tension n'est pas mesurée, elle est saisie à la main.
- **Assistant** : il dépend d'Internet et d'une clé API pour le LLM. Le mode de secours reste limité à des phrases fixes.
- **Alertes** : en démonstration, elles restent simulées ou envoyées à des contacts de test.
- **Mémoire** : l'historique et le temps de marche sont en mémoire, donc perdus si Node-RED redémarre.

---

## 14. Améliorations possibles

- Ajouter une détection d'immobilité après la chute (fenêtre plus longue ou règle sur la variance).
- Utiliser le gyroscope du MPU6050 (6 axes).
- Enregistrer l'historique dans une base de données pour produire un rapport quotidien.
- Ajouter une classe pour les trébuchements, afin de mesurer le risque de chute.

---

## 15. Références

- A. Sucerquia, J. D. López, J. F. Vargas-Bonilla, *SisFall: A Fall and Movement Dataset*, Sensors 17(1):198, 2017, doi:[10.3390/s17010198](https://doi.org/10.3390/s17010198), licence CC BY 4.0
- Documentation Edge Impulse : [Spectral features](https://docs.edgeimpulse.com/docs/edge-impulse-studio/processing-blocks/spectral-features), [Arduino library](https://docs.edgeimpulse.com/docs/run-inference/arduino-library)
- InvenSense, *MPU-6000/MPU-6050 Register Map and Descriptions* (registres 0x1A, 0x1C, 0x3B, 0x6B)
- Documentation Groq : [modèles disponibles](https://console.groq.com/docs/models)
- Partie Infrastructure : voir la page précédente du wiki

---

## Équipe
- À COMPLÉTER : noms complets des trois membres
- Encadrants : A. Combes (Infrastructure), M. Djemaa (TinyML)