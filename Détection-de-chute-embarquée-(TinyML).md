# Détection de chute embarquée (TinyML) et assistant « Vigi » : ESP32, Edge Impulse, MQTT et Node-RED

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie TinyML**
**Thématique choisie : maintien à domicile et autonomie**

<p align="center">
<img src="https://github.com/user-attachments/assets/5cba156f-9794-4252-ab8f-27e023e77b31" alt="fb563a9d-1415-4e14-949e-361123d6f162" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

Dans la partie Infrastructure, nous avons construit un moniteur cardiaque connecté. Dans cette partie, nous ajoutons au **nœud principal** un accéléromètre et un **modèle d'intelligence artificielle embarqué (TinyML)**. Il reconnaît en temps réel, **directement sur l'ESP32**, ce que fait une personne âgée qui vit seule : **marcher**, une activité **normale** (s'asseoir, se lever, se pencher…) ou **tomber**.

Quand une **chute** est détectée :
- la LED s'allume ;
- une alarme apparaît sur le dashboard ;
- l'assistant conversationnel **« Vigi »** demande à la personne si elle va bien.

Le bouton du nœud de pilotage permet d'acquitter l'alarme. Sans réponse, les **contacts d'urgence sont prévenus automatiquement**. Le modèle sert aussi à **lutter contre la sédentarité** : le temps de marche est cumulé.

Ce wiki explique **toutes les étapes, de A à Z**.

---

## Sommaire
1. [Cas d'usage et classes](#1-cas-dusage-et-classes)
2. [Architecture mise à jour](#2-architecture-mise-à-jour)
3. [Prérequis](#3-prérequis)
4. [Matériel ajouté et câblage](#4-matériel-ajouté-et-câblage)
5. [Les données](#5-les-données)
6. [La chaîne Edge Impulse](#6-la-chaîne-edge-impulse)
7. [Résultats et analyse des erreurs](#7-résultats-et-analyse-des-erreurs)
8. [Optimisation : int8 ou float32](#8-optimisation--int8-ou-float32)
9. [Déploiement sur l'ESP32](#9-déploiement-sur-lesp32)
10. [Test sur la carte en conditions réelles](#10-test-sur-la-carte-en-conditions-réelles)
11. [Intégration Node-RED : onglet TinyML](#11-intégration-node-red--onglet-tinyml)
12. [Assistant conversationnel « Vigi »](#12-assistant-conversationnel--vigi-)
13. [Nœud de diagnostic : nouveaux codes](#13-nœud-de-diagnostic--nouveaux-codes)
14. [Démonstration et tests](#14-démonstration-et-tests)
15. [Difficultés rencontrées et solutions](#15-difficultés-rencontrées-et-solutions)
16. [Limites du système](#16-limites-du-système)
17. [Améliorations et perspectives](#17-améliorations-et-perspectives)
18. [Références](#18-références)

---

## 1. Cas d'usage et classes

Les chutes sont la première cause d'accident chez les personnes âgées. Après une chute, la personne ne peut parfois **ni se relever, ni appeler à l'aide**. Notre système détecte la chute **sans action de la personne**, puis lui parle pour savoir si elle a besoin d'aide.

| Classe | Mouvements | Rôle dans le système |
|---|---|---|
| `marche` | marcher, marcher vite, monter et descendre des escaliers | Contrôler l'objectif de marche du jour |
| `normal` | s'asseoir, se lever, se coucher, se pencher, rester debout, petit saut | **Situation normale** |
| `chute` | chutes en avant, en arrière, sur le côté, en s'asseyant, en se relevant… | **Classe critique** : alarme, LED, assistant |

---

## 2. Architecture mise à jour

<p align="center">
  <!-- À COMPLÉTER : votre schéma d'architecture mis à jour (indispensable), avec le bloc TinyML et les nouveaux topics -->
  <img src="LIEN_SCHEMA_ARCHITECTURE_TINYML" alt="Schéma d&#x27;architecture avec TinyML" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

Version texte du schéma (rendu automatique par GitHub) :

```mermaid
flowchart LR
  MPU["MPU6050<br/>accéléromètre 50 Hz"] -->|"I2C bus 1 (GPIO25/26)"| P
  MAX["MAX30102<br/>BPM, SpO2"] -->|"I2C bus 1 (GPIO25/26)"| P
  subgraph P["ESP32 nœud principal"]
    direction TB
    F["Fenêtre glissante 2 s"] --> S["Spectral Analysis"] --> NN["Réseau de neurones int8<br/>marche / normal / chute"] --> V["Vote 2 fenêtres sur 3"]
  end
  P -->|"I2C bus 0 : code d'erreur 0-13"| D["ESP32 diagnostic<br/>Serial Monitor"]
  P -->|"MQTT projet/tinyml/result<br/>projet/principal/chute"| B[("Mosquitto<br/>Raspberry Pi")]
  B --> NR["Node-RED<br/>onglets TinyML + Assistant"]
  NR -->|"projet/tinyml/seuil"| B
  NR -->|"esp32/output"| B
  B -->|"esp32/output"| L["ESP32 pilotage<br/>LED + bouton"]
  L -->|"esp32/button1"| B
  NR <-->|"HTTPS"| LLM["LLM<br/>(API compatible OpenAI)"]
  NR -->|"ntfy / SMS"| T["Téléphone des contacts"]
```

**Ce qui change par rapport à la partie Infrastructure :**
- **Nœud principal** : un **MPU6050** sur le bus capteurs, et le **modèle TinyML** qui tourne sur la carte toutes les 500 ms.
- **Node-RED** : deux **nouveaux onglets**, « TinyML » et « Assistant ». Comme le demande la consigne, **les onglets de la partie Infrastructure ne sont pas modifiés**.
- **Nœud de diagnostic** : 3 nouveaux codes (11, 12 et 13).
- **Nœud de pilotage** : aucun changement. Sa LED et son bouton servent aussi à l'alarme de chute.

### Nouveaux topics MQTT

| Topic | Émetteur → récepteur | Contenu |
|---|---|---|
| `projet/tinyml/result` | Principal → Node-RED | Résultat de **chaque inférence** (toutes les 500 ms) |
| `projet/principal/chute` | Principal → Node-RED | Événement « chute confirmée » (après le vote) |
| `projet/tinyml/seuil` | Node-RED → Principal | Seuil de confiance « chute » réglé sur le dashboard (0,5 à 0,99) |

Exemple de sortie du Serial Monitor (une ligne par inférence) :
```text
SPO2=-1% BPM=-1 Temp=23.1C
[TINYML] classe=normal confiance=0.93 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.93 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.95 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.95 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.96 p_chute=0.00 vote=0/3 temps=7 ms
```

Exemple de message JSON publié sur `projet/tinyml/result` :
```json
{"classe":"normal","confiance":0.95,"inference_ms":7}
```

Le JSON de `projet/principal/data` (partie Infrastructure) gagne 3 champs : `"mpu"` (accéléromètre présent), `"chute"` (chute en cours) et `"p_chute"`.

---

## 3. Prérequis

En plus des prérequis de la partie Infrastructure :

| Outil | Pour quoi faire | Lien |
|---|---|---|
| Compte **Edge Impulse** (gratuit) | Entraîner le modèle | [studio.edgeimpulse.com](https://studio.edgeimpulse.com/) |
| **Python 3 + numpy** | Préparer le jeu de données | `pip install numpy` |
| **Node.js (version LTS) + Edge Impulse CLI** | Enregistrer nos propres données depuis l'ESP32 | `npm install -g edge-impulse-cli` · [doc data forwarder](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-data-forwarder) |
| Bibliothèque Arduino exportée par Edge Impulse | Faire tourner le modèle sur l'ESP32 | générée à l'étape 9 |
| *(optionnel)* Clé API d'un LLM compatible OpenAI (Mistral, OpenAI, Groq…) ou **Ollama** sur un PC | Conversation naturelle de l'assistant | voir section 12.3 |
| *(optionnel)* Application **ntfy** sur un téléphone | Recevoir les alertes | [ntfy.sh](https://ntfy.sh/) |

**Fichiers du dépôt utilisés dans cette partie :**

| Fichier | Rôle |
|---|---|
| `tinyml/sisfall_3classes_edge_impulse.py` | Convertit SisFall en CSV pour Edge Impulse (3 classes) |
| `esp32/noeud_principal/noeud_principal.ino` | Nœud principal : cardio + **TinyML** + MQTT + esclave I2C |
| `esp32/noeud_diagnostic/noeud_diagnostic.ino` | Diagnostic avec les codes 11, 12 et 13 |
| `esp32/data_forwarder/data_forwarder.ino` | Envoie l'accélération à Edge Impulse pour la collecte |
| `node-red/onglets_tinyml_assistant.json` | Onglets Node-RED « TinyML » et « Assistant » |

---

## 4. Matériel ajouté et câblage

| Qté | Composant | Référence |
|---|---|---|
| 1 | Accéléromètre et gyroscope 6 axes | **MPU6050** (module GY-521), I2C, adresse **0x68** |

Le MPU6050 est branché **en parallèle du MAX30102**, sur le **même bus I2C n°1** du nœud principal. Les adresses sont différentes (0x57 et 0x68), donc ils ne se gênent pas.

| MPU6050 (GY-521) | ESP32 principal |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | **GPIO25** (même fil que le SDA du MAX30102) |
| SCL | **GPIO26** (même fil que le SCL du MAX30102) |

L'entrée AD0 du module est reliée à GND (adresse 0x68). Le bus 0 (GPIO21/22, diagnostic) n'est pas modifié.

---

## 5. Les données

Conformément à la consigne, nous n'utilisons **que des données réelles** : un jeu open source.

### 5.1 Jeu de données open source : SisFall

| | |
|---|---|
| **Nom** | SisFall: A Fall and Movement Dataset |
| **Auteurs** | A. Sucerquia, J. D. López, J. F. Vargas-Bonilla (Universidad de Antioquia, Colombie) |
| **Publication** | *Sensors* 2017, 17(1), 198, doi:[10.3390/s17010198](https://doi.org/10.3390/s17010198) |
| **Licence** | CC BY 4.0 |
| **Contenu** | 38 sujets (23 jeunes de 19 à 30 ans, 15 personnes âgées de 60 à 75 ans) · 19 activités quotidiennes (D01 à D19) · 15 types de chutes (F01 à F15) · 4 505 enregistrements |
| **Capteur** | Boîtier porté **à la taille** : accéléromètre ADXL345 (±16 g) à **200 Hz**, plus un gyroscope et un second accéléromètre |

**Pourquoi ce jeu correspond à notre capteur** (point demandé par la consigne) :

| | SisFall | Notre système |
|---|---|---|
| Type de signal | accélération 3 axes | accélération 3 axes |
| Position | taille (ceinture) | ceinture |
| Plage | ±16 g | ±16 g (registre `0x1C = 0x18`) |
| Fréquence | 200 Hz | 50 Hz (après rééchantillonnage) |
| Unité après conversion | m/s² | m/s² |

### 5.2 Préparation des données (script Python)

Le script `tinyml/sisfall_3classes_edge_impulse.py` convertit SisFall en CSV lisibles par Edge Impulse.

| Étape | Ce que fait le script | Pourquoi |
|---|---|---|
| 1. Lecture | Garde les 3 colonnes de l'ADXL345 | C'est l'accéléromètre le plus proche du nôtre |
| 2. Conversion | `g = (2 × 16 / 2¹³) × valeur brute`, puis × 9,81 → m/s² | Formule du `Readme.txt` de SisFall ; même unité que notre ESP32 |
| 3. Rééchantillonnage | 200 Hz → 50 Hz, par la **moyenne** de 4 échantillons | Même fréquence que notre MPU6050 ; la moyenne filtre aussi le bruit |
| 4. Étiquetage | D01–D06 → `marche` ; D07–D17 et D19 → `normal` ; F01–F15 → `chute` ; D18 (trébucher) **exclu** | D18 n'est ni une vraie chute ni une activité normale |
| 5. Fenêtres de 3 s | **Chute** : une fenêtre **centrée sur l'impact** (le pic de la norme de l'accélération). **Marche/normal** : fenêtres de 3 s sans recouvrement | Une chute ne dure qu'une seconde : il faut l'impact au milieu |
| 6. Équilibrage | Autant de fenêtres `marche` et `normal` que de chutes, réparties équitablement entre les types d'activité | Évite qu'une classe domine l'apprentissage |
| 7. Séparation **par sujet** | Sujets SA19–SA23 et SE12–SE15 → **test** ; les autres → entraînement | Le test est fait sur des **personnes jamais vues** : pas de triche |
| 8. Export | Un CSV par fenêtre : `timestamp,accX,accY,accZ` ; nom = `classe.activité_sujet_essai.csv` | Edge Impulse lit l'étiquette dans le nom du fichier |

### 5.3 Répartition obtenue (environ 80/20)

| Classe | Entraînement | Test |
|---|---|---|
| marche | 1 422 | 372 |
| normal | 1 416 | 372 |
| chute | 1 425 | 373 |
| **Total** | **4 263 (79 %)** | **1 117 (21 %)** |
<p align="center">
  <img src="https://github.com/user-attachments/assets/d41f9d4b-7694-4941-ab65-3b3cb7bc7faa" alt="4777797d-7c01-497f-9c2e-7a171522e2b1" width="376" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>


### 5.4 Import dans Edge Impulse
1. *Data acquisition* → *Add data* → *Upload data*.
2. *Select a folder* → dossier `training` → catégorie **Training** → *Infer label from filename* → *Upload*.
3. Même chose avec le dossier `testing`, en catégorie **Test**.

<p align="center">
 
  <img src="https://github.com/user-attachments/assets/ec101b46-725f-40b8-bc7f-e18f3acc4dd9" alt="7830c3e2-b0ae-4b49-941e-53975347c80f" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

---



## 6. La chaîne Edge Impulse

<p align="center">
 <img src="https://github.com/user-attachments/assets/be0bbb59-a26e-4522-8325-0bfb33523839" alt="958207573_2986360838391662_7226748832119280326_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>



### 6.1 Fenêtre (*Time series data*)

| Paramètre | Valeur | Explication |
|---|---|---|
| Axes | `accX`, `accY`, `accZ` | Les 3 axes de l'accéléromètre |
| Window size | **2000 ms** | Assez long pour contenir la chute libre, l'impact et le début de l'immobilité |
| Window increase (stride) | **500 ms** | Une nouvelle fenêtre toutes les 0,5 s. Avec nos échantillons de 3 s, l'impact est toujours dans la fenêtre |
| Frequency | **50 Hz** | Fréquence du MPU6050 sur l'ESP32 (100 valeurs par axe et par fenêtre) |
| Zero-pad data | coché | Complète les fenêtres trop courtes |

### 6.2 Traitement du signal (*Spectral Analysis*)

| Paramètre | Valeur | Explication |
|---|---|---|
| Filter | aucun (*none*), scale 1, decimation 1 | Le signal est déjà filtré (moyenne lors de la préparation, filtre du MPU6050) |
| Analysis | **FFT**, longueur **16** | Découpe le signal en 8 bandes de fréquence entre 0 et 25 Hz |
| Take log of spectrum | coché | Écrase les très grandes valeurs (les impacts) pour mieux comparer |
| Overlap FFT frames | coché | Plus de trames, donc des caractéristiques plus stables |

Pour chaque axe, le bloc calcule des **caractéristiques statistiques** (RMS, asymétrie, aplatissement…) et l'**énergie dans chaque bande de fréquence**. Pour une chute, on voit un **pic d'énergie très fort et bref** (l'impact). La marche montre une **énergie régulière vers 1 à 2 Hz** (le rythme des pas). Une activité normale a une **énergie faible**.

<p align="center">
 <img src="https://github.com/user-attachments/assets/585b20ad-54aa-48c6-bcf3-69c654153c36" alt="957150324_4435229156728873_8925680923856436252_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>





**Ce que montre le Feature explorer :** **À COMPLÉTER** (ex. « la classe `chute` forme un groupe bien séparé, alors que `marche` et `normal` se touchent pour les mouvements lents et les transitions »).

### 6.3 Classifieur (*Classification*)

| Hyperparamètre | Valeur |
|---|---|
| Architecture | **À COMPLÉTER** (ex. entrée → Dense 20 neurones → Dense 10 neurones → sortie 3 classes, softmax) |
| Training cycles (époques) | 50 |
| Learning rate | 0,001 |
| Validation set size | 20 % |
| Batch size | 32 |
| Processeur | CPU |
| Profile int8 model | coché |

### 6.4 Piège rencontré
Lors du premier entraînement, Edge Impulse a affiché : *« Explicit validation split is enabled, but this project has no validation samples »*. L'option **« Explicit validation set »** s'était activée. Solution : *Data acquisition* → *Advanced settings* → désactiver **Explicit validation set**, remettre *Validation set size* à 20 %, puis relancer l'entraînement.

---

## 7. Résultats et analyse des erreurs

### 7.1 Validation (pendant l'entraînement)

<p align="center">
  <img src="https://github.com/user-attachments/assets/6cf1469f-3251-4362-a0ec-b11b8cdff3d3" alt="957153748_1730768095148372_3414404062238770193_n" width="747" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>



| Accuracy | Loss |
|---|---|
| **À COMPLÉTER** | **À COMPLÉTER** |

### 7.2 Jeu de test (9 personnes jamais vues)

<p align="center">
  <!-- À COMPLÉTER : capture Model testing (matrice de confusion + métriques) -->
  <img src="LIEN_CAPTURE_TEST" alt="Matrice de confusion sur le jeu de test" width="700" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

**Matrice de confusion (%)** : **À COMPLÉTER**

| Réel ↓ / Prédit → | marche | normal | chute |
|---|---|---|---|
| **marche** | | | |
| **normal** | | | |
| **chute** | | | |

| Métrique | marche | normal | chute | Moyenne pondérée |
|---|---|---|---|---|
| Précision | | | | |
| Rappel | | | | |
| **F1** | | | | |

**Rappel des définitions :**
- **Précision** : parmi les fenêtres prédites « chute », combien en sont vraiment ? Une précision faible signifie des fausses alarmes.
- **Rappel** : parmi les vraies chutes, combien ont été détectées ? Un rappel faible signifie des **chutes ratées**, l'erreur la plus grave pour nous.
- **F1** = 2 × précision × rappel / (précision + rappel) : il résume les deux en un seul chiffre.

### 7.3 Quelles classes se confondent, et pourquoi

> Adaptez cette analyse à vos chiffres, et vérifiez les noms des fichiers mal classés (filtre « incorrect » dans *Model testing*).

- **`normal` → `chute`** (fausses alarmes) : les activités **D11** (« s'effondrer dans une chaise »), **D08/D10** (s'asseoir vite) et **D13** (se coucher vite) produisent, comme une chute, une **forte décélération suivie d'une immobilité**. Sur 2 secondes, les signaux se ressemblent beaucoup.
- **`chute` → `normal`** (chutes ratées) : surtout les chutes **lentes ou amorties**, par exemple F08 et F09 (en essayant de s'asseoir ou de se lever), où l'impact est faible.
- **`marche` ↔ `normal`** : les **transitions** (se lever puis faire un pas) mélangent les deux dans la même fenêtre. Le **petit saut** (D19, classé `normal`) a un rythme proche du jogging (D03/D04, classés `marche`).

### 7.4 Améliorations essayées

| Version | Changement | Résultat |
|---|---|---|
| v1 | 2 classes (`chute` / `normal`) | 99,5 % en validation, **98,5 %** en test, F1 pondéré 0,99. Ne respectait pas la consigne (3 classes minimum) |
| v2 | **3 classes** (`marche` / `normal` / `chute`), séparation par sujet | **À COMPLÉTER** |
| v2 + vote | Chute confirmée seulement si **2 fenêtres sur les 3 dernières** dépassent le seuil (sur l'ESP32) | Moins de fausses alarmes dues à une seule fenêtre isolée (voir section 10) |
| v2 + seuil | Seuil de confiance réglable depuis le dashboard (0,80 par défaut) | Permet de choisir le compromis entre chutes ratées et fausses alarmes |
| **À COMPLÉTER** | ex. ajout de nos propres données, autre longueur de FFT… | |

---

## 8. Optimisation : int8 ou float32

Edge Impulse propose deux versions du modèle :
- **float32** : les poids sont des nombres à virgule sur 32 bits ;
- **int8 (quantifié)** : les poids sont des entiers sur 8 bits, **4 fois plus petits**.

Tableau à remplir avec *Deployment* (latence, RAM, Flash) et *Model testing* (précision) :

| Version | Précision (test) | F1 chute | Latence (Edge Impulse) | RAM | Flash |
|---|---|---|---|---|---|
| float32 | **À COMPLÉTER** | | | | |
| **int8** (choisi) | **À COMPLÉTER** | | | | |

<p align="center">
  <img src="https://github.com/user-attachments/assets/29d073ac-e0f9-4214-9310-cb020fdbe752" alt="957150446_1898685328242837_2921784761798217729_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />

</p>

**Notre choix : int8 avec l'EON Compiler.** **À COMPLÉTER** (ex. « la précision baisse de moins de 1 point, alors que la mémoire diminue »). L'EON Compiler génère du code C++ spécifique au modèle, au lieu d'un interpréteur, ce qui économise encore de la RAM et de la Flash.

*Remarque :* les estimations de latence d'Edge Impulse sont calculées pour une cible de référence (Cortex-M4F à 80 MHz). La latence **réelle sur notre ESP32** est mesurée dans la section 10.

---

## 9. Déploiement sur l'ESP32

### 9.1 Export de la bibliothèque
1. *Deployment* → rechercher **Arduino library**.
2. *Inference engine* : **EON Compiler**. *Model optimizations* : **Quantized (int8)**.
3. Cliquer sur **Build** : un fichier `chute-mhd_inferencing.zip` se télécharge.

### 9.2 Installation dans l'Arduino IDE
1. Supprimer l'ancienne version, si elle existe : `Documents/Arduino/libraries/chute-mhd_inferencing`.
2. *Croquis* → *Inclure une bibliothèque* → *Ajouter la bibliothèque .ZIP…* → choisir le zip.
3. Dans `noeud_principal.ino`, la ligne `#include <chute-mhd_inferencing.h>` doit avoir le même nom que la bibliothèque.
4. Compiler. La première compilation est longue (plusieurs minutes).

### 9.3 Le code, bloc par bloc

Le nœud principal garde tout ce qui a été fait dans la partie Infrastructure (MAX30102, MQTT, Last Will, esclave I2C) et ajoute ces blocs :

| Bloc | Rôle |
|---|---|
| `mpuInit()` / `mpuLire()` | Configure le MPU6050 par ses registres (réveil `0x6B`, ±16 g `0x1C`, filtre ~21 Hz `0x1A`) et lit les 3 axes, convertis en m/s² (`9,81 / 2048` par unité) |
| `MAP_X/Y/Z` | Réoriente les axes pour retrouver l'orientation de SisFall (Y vertical) |
| Boucle d'acquisition | Lit le capteur **toutes les 20 ms** (`EI_CLASSIFIER_INTERVAL_MS`), sans `delay()`, et range les valeurs dans un buffer de 100 × 3 |
| `inferer()` | Lance le modèle, récupère la classe gagnante, sa confiance et la probabilité `chute`, applique le **vote**, puis publie en MQTT |
| Fenêtre glissante | Après chaque inférence, on garde les 75 derniers échantillons (`memmove`), donc une nouvelle inférence toutes les **500 ms**, comme le pas d'entraînement |
| `mesureCardiaque()` | Lecture du MAX30102 **juste après** l'inférence, pour ne pas perturber la cadence de 50 Hz |
| `calculerCode()` | Code d'erreur envoyé au diagnostic, par ordre de priorité : chute (11) > WiFi (1) > capteur cardiaque (2/3) > MPU (12) > modèle (13) > température (4) |

**L'inférence et le vote (extrait) :**
```cpp
signal_t signal;
ei_impulse_result_t result = { 0 };
numpy::signal_from_buffer(buf, EI_CLASSIFIER_DSP_INPUT_FRAME_SIZE, &signal);
run_classifier(&signal, &result, false);          // le calcul est fait SUR l'ESP32

// classe gagnante + confiance + probabilité "chute"
for (size_t i = 0; i < EI_CLASSIFIER_LABEL_COUNT; i++) {
  if (result.classification[i].value > result.classification[best].value) best = i;
  if (strcmp(result.classification[i].label, "chute") == 0) pChute = result.classification[i].value;
}

// vote : 2 des 3 dernières fenêtres au-dessus du seuil
votes[iVote] = (pChute >= seuilChute);
iVote = (iVote + 1) % VOTE_FENETRES;
// si nVotes >= 2 : publication sur projet/principal/chute + code 11 pour le diagnostic
```

**La fenêtre glissante (extrait) :**
```cpp
if (nFrames >= NSAMP) {                 // 100 échantillons = 2 s
  inferer();
  int garde = NSAMP - HOP;               // on garde 75 échantillons (1,5 s)
  memmove(buf, buf + HOP * AXES, garde * AXES * sizeof(float));
  nFrames = garde;                       // il ne manque plus que 25 échantillons (0,5 s)
}
```

### 9.4 Ce qu'affiche le Serial Monitor (115200 bauds)
```text
[TINYML] classe=marche confiance=0.91 p_chute=0.02 vote=0/3 temps=12 ms
[TINYML] classe=normal confiance=0.88 p_chute=0.05 vote=0/3 temps=12 ms
[TINYML] classe=chute confiance=0.95 p_chute=0.95 vote=2/3 temps=12 ms
>>> CHUTE DETECTEE (p=0.95, vote 2/3)
```
On y voit la **classe prédite**, la **confiance** et le **temps d'inférence en ms**, comme le demande la consigne.

<p align="center">
 <img src="https://github.com/user-attachments/assets/78a98968-0a13-45aa-bc1b-f52ad4fa3b29" alt="958207454_1210114631876606_4629478270630392632_n" width="712" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>



### 9.5 Réglage de l'orientation (indispensable)
1. Mettre `#define MODE_CALIB 1` et téléverser.
2. Se tenir debout, capteur à la ceinture : le Serial Monitor affiche `ax, ay, az`.
3. La valeur **≈ −9,8** doit être sur `ay`. Sinon, modifier les macros, par exemple :
   ```cpp
   #define MAP_Y(x,y,z)  (-z)   // si c'est z qui vaut +9,8 debout
   ```
4. Remettre `MODE_CALIB 0`. Mettre **les mêmes réglages** dans `data_forwarder.ino`.

---

## 10. Test sur la carte en conditions réelles

La page **« Test du modèle »** du dashboard calcule la qualité **avec le vrai capteur et le vrai ESP32** :
1. Choisir la classe réellement faite (`marche`, `normal` ou `chute`) et une durée de 6 s.
2. Cliquer sur **Lancer l'essai**, puis faire le mouvement.
3. Règle de décision d'un essai : « chute » si une chute a été **confirmée par le vote** pendant l'essai, sinon la **classe majoritaire** des fenêtres reçues.
4. Le dashboard met à jour la **matrice de confusion**, la précision, le rappel et le **F1** de chaque classe.

**Protocole :** **À COMPLÉTER** (ex. 10 essais par classe, faits par la personne **qui n'a pas servi à l'entraînement**).

| Réel ↓ / Prédit → | marche | normal | chute | F1 |
|---|---|---|---|---|
| **marche** | | | | |
| **normal** | | | | |
| **chute** | | | | |

<p align="center">
  <-- capture de la page Test du modèle -->
<img src="https://github.com/user-attachments/assets/2f74411c-645b-4661-8bd3-23c2dc6d9ca4" alt="Capture d&#x27;écran 2026-12-10 162504" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>




**Performances mesurées sur la carte :**

| | Valeur |
|---|---|
| Temps d'inférence (Serial Monitor) | **À COMPLÉTER** ms |
| Flash utilisée (compilation Arduino) | **À COMPLÉTER** octets (… %) |
| RAM utilisée (variables globales) | **À COMPLÉTER** octets (… %) |

**Comparaison avec Edge Impulse :** **À COMPLÉTER**. Expliquez les écarts : personne différente, capteur MPU6050 au lieu de l'ADXL345, orientation pas exactement identique, chutes faites sur un coussin.

---

## 11. Intégration Node-RED : onglet TinyML

<p align="center">
  <!--capture du flow de l'onglet TinyML -->
  <img src="https://github.com/user-attachments/assets/208ed4ae-a57d-42e0-997d-8ad8d2f2858a" alt="Capture d&#x27;écran 2026-12-10 161257" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>



### 11.1 Installation
1. Menu ☰ → *Importer* → `node-red/onglets_tinyml_assistant.json` → *Importer*. Si Node-RED signale des nœuds existants : *Remplacer*.
2. *Déployer*. Deux onglets apparaissent, **TinyML** et **Assistant**. L'onglet « Mini-projet Cardio » n'est pas modifié.
3. Dashboard : http://172.18.32.39:1880/ui → menu ☰ → **Détection de chute**.

### 11.2 Organisation du flow (5 blocs commentés)

| Bloc | Entrées | Ce qu'il fait | Affichage sur le dashboard |
|---|---|---|---|
| **1. Résultat du modèle** | `projet/tinyml/result` | Met en forme la classe, la confiance et les 3 probabilités | Classe prédite · jauge de confiance · graphique des 3 probabilités · temps d'inférence et vote |
| **2. Alerte chute** | `projet/principal/chute`, `esp32/button1`, bouton du dashboard, réponse de l'assistant | Gère l'alarme (voir 11.3) et commande la LED (`esp32/output`) | Texte d'alerte · bouton « Acquitter » · **curseur du seuil** (envoyé à l'ESP32) · code du nœud principal |
| **3. Historique** | `projet/tinyml/result`, `projet/principal/chute` | Une ligne à **chaque changement de classe**, plus les chutes confirmées (10 dernières) | Tableau heure / classe / confiance / durée |
| **4. Objectif de marche** | `projet/tinyml/result`, tick de 10 s | Cumule le temps classé `marche` sur la journée, et rappelle ou félicite | Jauge des minutes · objectif · réglages · bouton « Tester le rappel » |
| **5. Test qualité** | `projet/tinyml/result`, `projet/principal/chute` | Essais réels, matrice de confusion, F1 | Page « Test du modèle » |

<p align="center">
  <!-- À COMPLÉTER : capture de la page Détection de chute du dashboard -->
  <img src="https://github.com/user-attachments/assets/83bb56d8-a52d-4618-9459-4c374d2011ce" alt="Dashboard de détection de chute" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>


### 11.3 Logique de l'alarme de chute
```text
Chute confirmée (vote 2/3 au-dessus du seuil)
   │  LED ON · popup · « CHUTE DÉTECTÉE ! Appuyez sur le bouton si tout va bien (30 s) »
   │  + l'assistant Vigi demande : « Est-ce que vous allez bien ? »
   ├── bouton physique appuyé avant 30 s ──► « Fausse alerte, la personne va bien » · LED OFF
   ├── la personne répond « je vais bien » à Vigi ──► alerte acquittée · LED OFF
   └── aucune réponse après 30 s ──► « URGENCE » · contacts d'urgence prévenus
                                       └── l'aidant clique sur « Acquitter » ──► LED OFF
```
- **Seuil de confiance** : réglable de 0,50 à 0,99 sur le dashboard. Il est envoyé à l'ESP32 par `projet/tinyml/seuil` (message *retain*), et l'ESP32 le garde même après un redémarrage de Node-RED.
- **Bouton du nœud de pilotage** : il acquitte l'alarme, comme l'exige la consigne.

### 11.4 Objectif de marche (lutte contre la sédentarité)
- Chaque résultat `marche` ajoute le temps écoulé depuis le résultat précédent (environ 0,5 s). Le compteur repart à 0 à minuit.
- **Objectif** de 30 min par jour, réglable de 10 à 60 min.
- **1er rappel** à 13 h, réglable (fin de la première partie de la journée) : si l'objectif n'est pas atteint, une popup s'affiche et **Vigi le dit à voix haute** (« Vous avez marché 12 minutes aujourd'hui, l'objectif est de 30 minutes. Que diriez-vous d'une petite promenade ? »). **2e rappel** à 17 h.
- **Félicitations** dès que l'objectif est atteint.
- Il n'y a pas de rappel automatique dans l'heure qui suit un redémarrage de Node-RED (pas assez de données). Le bouton « Tester le rappel maintenant » sert à la démonstration.

---

## 12. Assistant conversationnel « Vigi »

<p align="center">
  <!-- À COMPLÉTER : capture de la page Assistant pendant une conversation -->
  <img src="https://github.com/user-attachments/assets/7ac81002-a9f1-4667-9bfd-fc42ef1f9d66" alt="Capture d&#x27;écran 2026-12-10 161005" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>


### 12.1 Principe et sécurité
Vigi parle à la personne sur une tablette, par écrit et **à voix haute**. Elle peut répondre au clavier, avec des **boutons rapides** (« Je vais bien », « J'ai mal », « Ambulance »), au **micro** ou avec le **bouton physique**.

**Choix de conception important : le LLM ne décide jamais seul.**
- Le **LLM** sert uniquement à **dialoguer** et à **comprendre** la réponse. Il renvoie un JSON :
  `{"message":"…","intention":"ok|aide|appeler|urgence|fin|inconnu","contact":"…"}`
- C'est un **automate déterministe** dans Node-RED (nœud « Agent (décisions) ») qui agit : acquitter, prévenir un contact précis, ou prévenir automatiquement les contacts d'urgence.
- Si le LLM ne répond pas en 10 s, ou s'il n'y a pas d'Internet, un **mode de secours par mots-clés** prend le relais. **La chaîne de sécurité fonctionne toujours.**

### 12.2 Déclencheurs et délais

| Situation | Déclencheur | Première question de Vigi | Contacts prévenus automatiquement sans réponse après |
|---|---|---|---|
| Chute | TinyML (vote 2/3) | « J'ai détecté une chute. Est-ce que vous allez bien ? » | **30 s** |
| SpO2 basse | SpO2 < 92 % pendant 30 s, doigt posé | « Votre taux d'oxygène est bas. Avez-vous du mal à respirer ? » | 45 s |
| BPM élevé au repos | BPM > 120 pendant 30 s **et** le TinyML ne voit pas de marche | « Votre cœur bat vite alors que vous êtes au repos… » | 45 s |
| BPM bas | BPM < 45 pendant 30 s | « Vous sentez-vous faible ou étourdi ? » | 45 s |
| Tension très élevée | ≥ 180/110, **saisie manuelle** | « Avez-vous mal à la tête, à la poitrine… ? » | 60 s |
| Tension élevée ou basse | ≥ 140/90 ou < 90/60, saisie manuelle | conseil + proposition de prévenir le médecin | pas d'escalade |
| Rappel de marche | 13 h / 17 h, objectif non atteint | « Que diriez-vous d'une petite promenade ? » | pas d'escalade |

On ne relance pas d'alerte du même type pendant 15 min. Le **BPM élevé** n'est signalé qu'au **repos**, grâce au TinyML : pendant une marche, un cœur rapide est normal. C'est une **combinaison de capteurs**, une des pistes proposées par la consigne.

### 12.3 Configurer le LLM (optionnel)
1. Vérifier que le Raspberry Pi a Internet : `curl -I https://api.mistral.ai/`.
2. Nœud **« Préparer requête LLM »** : régler `url` et `model` en haut du code. N'importe quelle API compatible OpenAI (`/v1/chat/completions`) fonctionne.
3. Nœud **« Appel LLM »** → *Authentification* → **Bearer** → coller la clé API → *Déployer*. La clé est stockée **chiffrée** par Node-RED et **n'apparaît pas dans le JSON exporté** : elle n'est jamais sur GitHub.
4. **Sans Internet** : utiliser **Ollama** sur un PC du réseau (`url: http://IP_DU_PC:11434/v1/chat/completions`, petit modèle par exemple `qwen2.5:3b`), ou désactiver le LLM avec l'interrupteur du dashboard.

Le prompt système impose : réponse en français, vouvoiement, 1 à 2 phrases, **aucun diagnostic médical**, et ne **jamais** dire qu'un contact a été appelé (c'est le système qui le confirme lui-même).

### 12.4 Contacts
- Page **Contacts** du dashboard : **ajouter, modifier ou supprimer** une personne (nom, lien, téléphone, priorité, « prévenue automatiquement en urgence »). Le numéro est cliquable (📞) sur un téléphone.
- La liste est enregistrée sur le Raspberry Pi dans `contacts_vigisenior.json`. Elle **n'est pas dans le flow**, donc **aucun numéro sur GitHub**.
- **Envoi des alertes** (nœud « Envoyer l'alerte ») :
  - `simulation` (par défaut) : affichage dans le journal ;
  - `ntfy` : notification gratuite sur les téléphones abonnés ;
  - `twilio` : vrais SMS.
- Les numéros d'urgence réels (15, 112, 18, 17, 114) sont **toujours simulés**.

Exemple de message envoyé :
> [VigiSenior] Chute détectée à 14:32. Confiance du modèle : 95 %. Pas de réponse 30 s après la chute. Dernière réponse de la personne : aucune.

### 12.5 Voix et micro
- **Voix** : cliquer une fois sur « Activer la voix » (le navigateur l'exige).
- **Micro** (Chrome) : il est bloqué sur une adresse `http://`. Sur le PC de démo : `chrome://flags/#unsafely-treat-insecure-origin-as-secure` → ajouter `http://172.18.32.39:1880` → *Enabled* → relancer Chrome.

---

## 13. Nœud de diagnostic : nouveaux codes

| Code | Message affiché | Situation de test |
|---|---|---|
| 11 | ALERTE : chute detectee ! | Faire tomber le boîtier sur un coussin (code gardé 10 s pour que le diagnostic, qui lit toutes les 2 s, le voie) |
| 12 | Accelerometre (MPU6050) non connecte | Débrancher un fil du MPU6050 (reconnexion automatique toutes les 2 s) |
| 13 | Modele TinyML : inference en echec | Erreur de `run_classifier()` |

Cela fait **remonter l'état du modèle au nœud de diagnostic**, une des pistes proposées par la consigne. Si le MPU6050 est débranché, la **partie cardiaque continue** de fonctionner.

---

## 14. Démonstration et tests

| # | Action | Résultat attendu | ✔ |
|---|---|---|---|
| 1 | Marcher avec le boîtier | Classe `marche` sur le dashboard, historique et minutes de marche qui augmentent | |
| 2 | S'asseoir, se lever | Classe `normal` | |
| 3 | Chute sur un coussin | LED ON, popup, compte à rebours, Vigi parle ; diagnostic : code 11 | |
| 4 | Appui sur le bouton physique avant 30 s | « Fausse alerte », LED OFF | |
| 5 | Chute, puis répondre « J'ai mal » puis « Appelez ma fille » | Vigi propose, puis le contact est prévenu (journal ou ntfy) | |
| 6 | Chute sans répondre | Après 30 s : URGENCE, contacts d'urgence prévenus automatiquement | |
| 7 | Curseur du seuil à 0,95 | Moins de détections (et le Serial Monitor affiche le nouveau seuil) | |
| 8 | Débrancher le MPU6050 | Diagnostic code 12, alarme « accéléromètre », BPM toujours affiché | |
| 9 | « Tester le rappel maintenant » | Popup et message vocal de Vigi | |
| 10 | Saisir la tension 185/110 | Vigi pose une question ; sans réponse en 60 s, contacts prévenus | |
| 11 | Couper le LLM (interrupteur) | Vigi répond quand même (mode de secours) | |
| 12 | 10 essais par classe sur « Test du modèle » | Matrice de confusion et F1 sur la carte | |

---

## 15. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| Site d'origine de SisFall hors ligne | Le lien de l'université ne fonctionne plus | Utilisation d'un miroir, vérification du contenu (38 sujets, `Readme.txt`) |
| Valeurs SisFall incompréhensibles (ex. −257) | Valeurs **brutes** de l'ADC | Conversion en m/s² avec la formule du `Readme.txt` |
| Modèle à 2 classes refusé par la consigne | Il faut au moins 3 classes | Séparation de « normal » en `marche` et `normal` |
| *« Explicit validation split is enabled, but this project has no validation samples »* | Option « Explicit validation set » activée | La désactiver dans *Data acquisition* → *Advanced settings* |
| Risque de résultats trop optimistes | Mêmes personnes en entraînement et en test | Séparation **par sujet** |
| Plus de BPM quand le MPU6050 est débranché | La mesure cardiaque n'était faite qu'après une inférence | Mesure cardiaque indépendante quand le MPU est absent, et code 12 |
| Fausses alarmes ponctuelles | Une seule fenêtre au-dessus du seuil suffisait | **Vote 2/3** |
| Repliement du spectre (aliasing) possible | Filtre du MPU6050 à 44 Hz pour un échantillonnage à 50 Hz | Filtre abaissé à ~21 Hz (registre `0x1A = 0x04`) |
| Onglet importé invalide (« nœuds mal configurés ») | Fichier prévu pour Dashboard 2.0, alors que nous utilisons l'ancien dashboard | Version avec les nœuds `ui_*` de node-red-dashboard |
| Installation de `edge-impulse-cli` en erreur (`node-gyp`, Visual Studio introuvable) | Node.js 26 (version « Current ») sans binaire précompilé pour `@serialport/bindings` | Installer Node.js **LTS** (20 ou 22) puis relancer `npm install -g edge-impulse-cli` |
| Erreur « multiple files found in zip file top level » à l'installation de la bibliothèque | Le zip contenait plusieurs éléments à sa racine | Un seul dossier à la racine du zip, ou copie manuelle dans `Documents/Arduino/libraries/` |
| `LIS3DHTR.h: No such file` en compilant `esp32_fusion` | Cet exemple est écrit pour un autre accéléromètre | Ne pas l'utiliser ; tester la bibliothèque avec `static_buffer` |
| **À COMPLÉTER** | | |

---

## 16. Limites du système

- **Données de chute** : dans SisFall, les chutes sont **simulées par de jeunes adultes sur un matelas**. Une seule personne âgée (SE06) a fait des chutes. Les vraies chutes de personnes âgées sont plus lentes et plus variées.
- **Capteur différent** : ADXL345 dans le jeu de données, MPU6050 chez nous. De plus, l'orientation à la ceinture peut bouger.
- **Fenêtre courte** (2 s) : le modèle ne voit pas l'**immobilité prolongée** après une chute, qui est un signe de gravité.
- **Confusions** avec les gestes brusques (s'effondrer dans un fauteuil, s'asseoir vite).
- **SpO2 et BPM** : le MAX30102 n'est **pas un dispositif médical** et il est sensible aux mouvements. La **tension n'est pas mesurée**, elle est saisie à la main.
- **LLM** : il peut mal comprendre (d'où l'automate et le mode de secours). Il faut Internet et une clé API. Confidentialité : on n'envoie que les informations utiles, sans nom réel.
- **Alertes** : simulées pendant la démonstration. Un vrai service demanderait un opérateur fiable (SMS et appels) et une validation médicale.
- Le temps de marche et l'historique sont gardés en mémoire : ils sont **perdus si Node-RED redémarre**.

---

## 17. Améliorations et perspectives

**Améliorations réalisées (au-delà du minimum) :**
- ✅ **Vote sur plusieurs fenêtres** successives (moins de fausses alarmes)
- ✅ **Seuil de confiance réglable** depuis le dashboard et renvoyé à l'ESP32
- ✅ **État du modèle remonté au nœud de diagnostic** (codes 11, 12, 13)
- ✅ **Test sur des personnes jamais vues** (séparation par sujet) et **test sur la carte** avec matrice de confusion et F1
- ✅ **Combinaison de capteurs** : BPM élevé signalé seulement au repos (TinyML + MAX30102)
- ✅ **Suivi de l'objectif de marche** et rappels contre la sédentarité
- ✅ **Assistant conversationnel** avec un LLM, la voix et une escalade automatique vers les contacts
- ✅ **Contacts modifiables** depuis le dashboard
- **À COMPLÉTER**

**Pistes :**
- Bloc **Anomaly detection (K-means)** d'Edge Impulse, pour repérer les mouvements jamais vus à l'entraînement
- Détecter l'**immobilité après la chute** (fenêtre plus longue, ou règle sur la variance)
- Classe `trebuchement` (D18) pour mesurer le **risque de chute**
- Utiliser aussi le **gyroscope** du MPU6050 (6 axes)
- Sauvegarder l'historique (InfluxDB + Grafana) et rédiger un **rapport quotidien** pour l'aidant

---

## 18. Références

- A. Sucerquia, J. D. López, J. F. Vargas-Bonilla, *SisFall: A Fall and Movement Dataset*, Sensors 17(1):198, 2017, doi:[10.3390/s17010198](https://doi.org/10.3390/s17010198), licence CC BY 4.0
- Edge Impulse, documentation : [Spectral features](https://docs.edgeimpulse.com/docs/edge-impulse-studio/processing-blocks/spectral-features), [Arduino library](https://docs.edgeimpulse.com/docs/run-inference/arduino-library), [Data forwarder](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-data-forwarder), [Explicit validation set](https://docs.edgeimpulse.com/studio/projects/data-acquisition/dataset/advanced-settings)
- InvenSense, *MPU-6000/MPU-6050 Register Map and Descriptions* (registres 0x1A, 0x1C, 0x3B, 0x6B)
- M. Djemaa, cours et TP TinyML (gesture recognition ESP32)
- [node-red-dashboard](https://flows.nodered.org/node/node-red-dashboard) · [ntfy](https://ntfy.sh/) · [Ollama](https://ollama.com/)
- Partie Infrastructure : voir la page précédente du wiki

---

## Équipe
- Oumayma Mhiri
- Amira Ben Cheikh Belgacem
- Nour Hammadi

Encadrants : A. Combes (Infrastructure) · M. Djemaa (TinyML)