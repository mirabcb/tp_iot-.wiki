# Détection de chute embarquée (TinyML) et assistant « Vigi » : ESP32, Edge Impulse, MQTT et Node-RED

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie TinyML**
**Thématique choisie : maintien à domicile et autonomie**

<p align="center">
<img src="https://github.com/user-attachments/assets/5cba156f-9794-4252-ab8f-27e023e77b31" alt="fb563a9d-1415-4e14-949e-361123d6f162" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

Dans la partie Infrastructure, nous avons construit un moniteur cardiaque connecté. Dans cette partie, nous ajoutons au **nœud principal** un accéléromètre et un **modèle d'intelligence artificielle embarqué (TinyML)**. Il reconnaît en temps réel, **directement sur l'ESP32**, ce que fait une personne âgée qui vit seule : **marcher**, une activité **normale** (s'asseoir, se lever, se pencher…) ou **tomber**.

Quand une **chute** est détectée :
- la LED s'allume ;
- une alarme apparaît sur le dashboard, avec un son sur le PC ;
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
  NR <-->|"HTTPS"| LLM["LLM<br/>(Groq, API compatible OpenAI)"]
  NR -->|"ntfy"| T["Téléphone des contacts"]
```

**Ce qui change par rapport à la partie Infrastructure :**
- **Nœud principal** : un **MPU6050** sur le bus capteurs, et le **modèle TinyML** qui tourne sur la carte toutes les 500 ms.
- **Node-RED** : deux **nouveaux onglets**, « TinyML » et « Assistant ». Les onglets de la partie Infrastructure ne sont pas modifiés.
- **Nœud de diagnostic** : 3 nouveaux codes (11, 12 et 13).
- **Nœud de pilotage** : aucun changement matériel. Sa LED et son bouton servent aussi à l'alarme de chute.

### Nouveaux topics MQTT

| Topic | Émetteur → récepteur | Contenu |
|---|---|---|
| `projet/tinyml/result` | Principal → Node-RED | Résultat de **chaque inférence** (toutes les 500 ms) |
| `projet/principal/chute` | Principal → Node-RED | Événement « chute confirmée » (après le vote) |
| `projet/tinyml/seuil` | Node-RED → Principal | Seuil de confiance « chute » réglé sur le dashboard (0,50 à 0,99) |

Exemple de sortie du Serial Monitor (une ligne par inférence) :
```text
SPO2=-1% BPM=-1 Temp=23.1C
[TINYML] classe=normal confiance=0.93 p_chute=0.00 vote=0/3 temps=7 ms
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
| Bibliothèque Arduino exportée par Edge Impulse | Faire tourner le modèle sur l'ESP32 | générée à l'étape 9 |
| Clé API **Groq** (gratuite) | Conversation naturelle de l'assistant | [console.groq.com](https://console.groq.com/) |
| Application **ntfy** sur un téléphone | Recevoir les alertes | [ntfy.sh](https://ntfy.sh/) |

**Fichiers du dépôt utilisés dans cette partie :**

| Fichier | Rôle |
|---|---|
| `tinyml/sisfall_3classes_edge_impulse.py` | Convertit SisFall en CSV pour Edge Impulse (3 classes) |
| `esp32/noeud_principal/noeud_principal.ino` | Nœud principal : cardio + TinyML + MQTT + esclave I2C |
| `esp32/noeud_diagnostic/noeud_diagnostic.ino` | Diagnostic avec les codes 11, 12 et 13 |
| `esp32/data_forwarder/data_forwarder.ino` | Envoie l'accélération à Edge Impulse pour la collecte |
| `node-red/flows.json` | Flux Node-RED complet, avec les onglets TinyML et Assistant |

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
| **Lien de téléchargement** | À COMPLÉTER (lien utilisé par l'équipe) |
| **Contenu** | 38 sujets (23 jeunes de 19 à 30 ans, 15 personnes âgées de 60 à 75 ans) · 19 activités quotidiennes (D01 à D19) · 15 types de chutes (F01 à F15) |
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
| 2. Conversion | `g = (2 × 16 / 2¹³) × valeur brute`, puis × 9,80665 → m/s² | Formule du `Readme.txt` de SisFall ; même unité que notre ESP32 |
| 3. Rééchantillonnage | 200 Hz → 50 Hz, par la **moyenne** de 4 échantillons | Même fréquence que notre MPU6050 ; la moyenne filtre aussi le bruit |
| 4. Étiquetage | D01–D06 → `marche` ; D07–D17 et D19 → `normal` ; F01–F15 → `chute` ; D18 (trébucher) **exclu** | D18 n'est ni une vraie chute ni une activité normale |
| 5. Fenêtres de 3 s | **Chute** : une fenêtre **centrée sur l'impact** (le pic de la norme de l'accélération). **Marche/normal** : fenêtres de 3 s sans recouvrement | Une chute ne dure qu'une seconde : il faut l'impact au milieu |
| 6. Équilibrage | Autant de fenêtres `marche` et `normal` que de chutes, réparties entre les types d'activité | Évite qu'une classe domine l'apprentissage |
| 7. Séparation **par sujet** | Sujets SA19–SA23 et SE12–SE15 → **test** ; les autres → entraînement | Le test est fait sur des **personnes jamais vues** |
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
| Window increase (stride) | **500 ms** | Une nouvelle fenêtre toutes les 0,5 s |
| Frequency | **50 Hz** | Fréquence du MPU6050 sur l'ESP32 (100 valeurs par axe et par fenêtre) |
| Zero-pad data | coché | Complète les fenêtres trop courtes |

### 6.2 Traitement du signal (*Spectral Analysis*)

| Paramètre | Valeur | Explication |
|---|---|---|
| Filter | aucun (*none*), scale 1, decimation 1 | Le signal est déjà lissé lors de la préparation |
| Analysis | **FFT**, longueur **16** | Découpe le signal en bandes de fréquence entre 0 et 25 Hz |
| Take log of spectrum | coché | Réduit l'écart entre les très grandes valeurs (impacts) et le reste |
| Overlap FFT frames | coché | Plus de trames, donc des caractéristiques plus stables |

Pour chaque axe, le bloc calcule des **caractéristiques statistiques** et l'**énergie dans chaque bande de fréquence**. Pour une chute, on voit un **pic d'énergie très fort et bref** (l'impact). La marche montre une **énergie régulière vers 1 à 2 Hz** (le rythme des pas). Une activité normale a une **énergie faible**.

<p align="center">
<img src="https://github.com/user-attachments/assets/585b20ad-54aa-48c6-bcf3-69c654153c36" alt="957150324_4435229156728873_8925680923856436252_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>


### 6.3 Classifieur (*Classification*)

| Hyperparamètre | Valeur |
|---|---|
| Architecture | À COMPLÉTER (ex. entrée → Dense 20 neurones → Dense 10 neurones → sortie 3 classes, softmax) |
| Training cycles (époques) | 50 |
| Learning rate | 0,001 |
| Validation set size | 20 % |
| Batch size | 32 |
| Processeur | CPU |
| Profile int8 model | coché |


---

## 7. Résultats et analyse des erreurs

### 7.1 Validation (pendant l'entraînement) et Jeu de test

<p align="center">
<img src="https://github.com/user-attachments/assets/6cf1469f-3251-4362-a0ec-b11b8cdff3d3" alt="957153748_1730768095148372_3414404062238770193_n" width="747" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>




### 7.2 Quelles classes se confondent


<img width="723" height="475" alt="unknown" src="https://github.com/user-attachments/assets/4e7c8232-9fc4-4905-91cc-021fef6aa438" />


## 8. Optimisation : int8 ou float32

Edge Impulse propose deux versions du modèle :
- **float32** : les poids sont des nombres à virgule sur 32 bits ;
- **int8 (quantifié)** : les poids sont des entiers sur 8 bits, **environ 4 fois plus petits**.



<p align="center">
<img src="https://github.com/user-attachments/assets/29d073ac-e0f9-4214-9310-cb020fdbe752" alt="957150446_1898685328242837_2921784761798217729_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

**Notre choix : int8 avec l'EON Compiler.

---

## 9. Déploiement sur l'ESP32

### 9.1 Export de la bibliothèque
1. *Deployment* → rechercher **Arduino library**.
2. *Inference engine* : **EON Compiler**. *Model optimizations* : **Quantized (int8)**.
3. Cliquer sur **Build** : un fichier zip se télécharge.

### 9.2 Installation dans l'Arduino IDE
1. Supprimer l'ancienne version de la bibliothèque, si elle existe, dans `Documents/Arduino/libraries/`.
2. *Croquis* → *Inclure une bibliothèque* → *Ajouter la bibliothèque .ZIP…* → choisir le zip.
3. Dans `noeud_principal.ino`, la ligne `#include` doit correspondre au nom de la bibliothèque.
4. Compiler. La première compilation est longue.

### 9.3 Le code, bloc par bloc

### 9.3 Code et résultat

#### Code du nœud principal (esclave I2C 0x55)

```cpp
/*
 * =====================================================================
 *  NŒUD PRINCIPAL : ESP32 FireBeetle
 *  Moniteur cardiaque + détection de chute (TinyML) · ISIS 2026
 * =====================================================================
 *  - Bus I2C n°1 (maître) GPIO25/26 : MAX30102 (0x57) + MPU6050 (0x68)
 *  - Bus I2C n°0 (esclave 0x55) GPIO21/22 : réponse au nœud de diagnostic
 *  - Modèle Edge Impulse "chute-mhd" : fenêtre 2 s à 50 Hz,
 *    3 classes : marche / normal / chute (classe critique)
 *  - Chute confirmée par un VOTE : 2 des 3 dernières fenêtres au-dessus du seuil
 *  - Seuil réglable depuis le dashboard (topic projet/tinyml/seuil)
 *  - MQTT : mesures cardiaques (JSON), résultat TinyML, événement chute
 *  - Diagnostic I2C : code 11 chute, 12 accéléromètre, 13 modèle en échec
 * =====================================================================
 */
#include <WiFi.h>
#include <PubSubClient.h>
#include "DFRobot_BloodOxygen_S.h"
#include "Wire.h"
#include <chute-mhd_inferencing.h>

// ================= RESEAU =================
const char* ssid        = "iot";
const char* password    = "iotisis;";
const char* mqtt_server = "172.18.32.39";
const char* MQTT_ID     = "ESP32_Principal_Cardio";

#define T_DATA   "projet/principal/data"
#define T_BPM    "projet/principal/bpm"
#define T_SPO2   "projet/principal/spo2"
#define T_CODE   "projet/principal/code"
#define T_ONLINE "projet/principal/online"
#define T_SEUIL  "projet/principal/seuil"
#define T_TINYML "projet/tinyml/result"      // resultat de chaque inference
#define T_CHUTE  "projet/principal/chute"    // evenement chute (apres vote)
#define T_SEUIL_ML "projet/tinyml/seuil"     // seuil de confiance recu du dashboard

// ================= I2C =================
#define SENSOR_SDA   25     // bus 1 : MAX30102 + MPU6050
#define SENSOR_SCL   26
#define SLAVE_SDA    21     // bus 0 : liaison diagnostic
#define SLAVE_SCL    22
#define I2C_ADDRESS  0x57   // MAX30102
#define MPU_ADDR     0x68   // MPU6050
#define I2C_DEV_ADDR 0x55   // esclave diagnostic

TwoWire I2C_2 = TwoWire(1);
DFRobot_BloodOxygen_S_I2C MAX30102(&I2C_2, I2C_ADDRESS);

WiFiClient espClient;
PubSubClient client(espClient);

// ================= CODES ERREUR =================
#define ERR_NONE              0
#define ERR_WIFI_LOST         1
#define ERR_SENSOR_DISCONNECT 2
#define ERR_SENSOR_READ       3
#define ERR_TEMP_LIMIT        4
#define ERR_CHUTE             11   // NOUVEAU : chute detectee (garde 10 s)
#define ERR_MPU_DISCONNECT    12   // NOUVEAU : accelerometre non connecte
#define ERR_MODELE            13   // NOUVEAU : inference TinyML en echec

volatile uint8_t errorCode = ERR_SENSOR_DISCONNECT;
bool capteurOK = false;
bool initEchec = false;
int  bpm = -1, spo2 = -1;
float temp = 0;
int  seuilBpm = 100;
unsigned long tCheck = 0, tMesure = 0, tWifi = 0, tMqtt = 0, tCardio = 0;

// ================= TINYML =================
// Remappage des axes : debout, l'axe vertical doit valoir ~ -9.8 sur Y
// (comme dans SisFall)
#define MAP_X(x,y,z)  (x)
#define MAP_Y(x,y,z)  (y)
#define MAP_Z(x,y,z)  (z)
#define MODE_CALIB 0   // 1 = affiche seulement les valeurs remappees

#define AXES   EI_CLASSIFIER_RAW_SAMPLES_PER_FRAME      // 3
#define NSAMP  EI_CLASSIFIER_RAW_SAMPLE_COUNT           // 100 (2 s a 50 Hz)
#define HOP    (NSAMP / 4)      // nouvelle inference toutes les 500 ms (= stride d'entrainement)

float seuilChute = 0.80f;      // probabilite "chute" minimale (modifiable via MQTT)
#define VOTE_FENETRES 3         // on regarde les 3 dernieres fenetres (1,5 s)...
#define VOTE_MIN      2         // ...il en faut 2 au-dessus du seuil
#define CHUTE_HOLD_MS 10000     // code 11 garde 10 s (le diagnostic lit toutes les 2 s)
#define CHUTE_COOLDOWN_MS 5000  // pas de second evenement pendant 5 s

static float buf[EI_CLASSIFIER_DSP_INPUT_FRAME_SIZE];
static int   nFrames = 0;
unsigned long periodeUs;
unsigned long prochainTop;
bool mpuOK = false;
bool modeleOK = true;           // false si run_classifier echoue (code 13)
float pChute = 0;
bool votes[VOTE_FENETRES] = { false };
int  iVote = 0;
unsigned long chuteJusqua = 0, derniereChute = 0;
bool chuteActive = false;

// ================= I2C ESCLAVE =================
void onRequest() { Wire.write(errorCode); }
void onReceive(int len) { while (Wire.available()) Wire.read(); }

// ================= MPU6050 =================
void mpuEcrire(uint8_t reg, uint8_t val) {
  I2C_2.beginTransmission(MPU_ADDR);
  I2C_2.write(reg);
  I2C_2.write(val);
  I2C_2.endTransmission();
}

bool mpuInit() {
  I2C_2.beginTransmission(MPU_ADDR);
  if (I2C_2.endTransmission() != 0) return false;
  mpuEcrire(0x6B, 0x00);   // sortie du mode veille
  mpuEcrire(0x1C, 0x18);   // +-16 g (2048 LSB/g)
  mpuEcrire(0x1A, 0x04);   // filtre passe-bas ~21 Hz (sous la limite de 25 Hz a 50 Hz)
  return true;
}

bool mpuLire(float &ax, float &ay, float &az) {
  I2C_2.beginTransmission(MPU_ADDR);
  I2C_2.write(0x3B);
  if (I2C_2.endTransmission(false) != 0) return false;
  if (I2C_2.requestFrom((uint8_t)MPU_ADDR, (uint8_t)6) < 6) return false;

  uint8_t xh = I2C_2.read(), xl = I2C_2.read();
  uint8_t yh = I2C_2.read(), yl = I2C_2.read();
  uint8_t zh = I2C_2.read(), zl = I2C_2.read();
  int16_t rx = (int16_t)((xh << 8) | xl);
  int16_t ry = (int16_t)((yh << 8) | yl);
  int16_t rz = (int16_t)((zh << 8) | zl);

  const float k = 9.81f / 2048.0f;          // en m/s2
  float x = rx * k, y = ry * k, z = rz * k;
  ax = MAP_X(x, y, z);
  ay = MAP_Y(x, y, z);
  az = MAP_Z(x, y, z);
  return true;
}

// ================= CAPTEUR CARDIAQUE =================
bool capteurPresent() {
  I2C_2.beginTransmission(I2C_ADDRESS);
  return I2C_2.endTransmission() == 0;
}

// ================= WIFI / MQTT =================
void gererWifi() {
  if (WiFi.status() != WL_CONNECTED && millis() - tWifi > 10000) {
    tWifi = millis();
    Serial.println("[WIFI] reconnexion...");
    WiFi.disconnect();
    WiFi.begin(ssid, password);
  }
}

void callback(char* topic, byte* message, unsigned int length) {
  String msg;
  for (unsigned int i = 0; i < length; i++) msg += (char)message[i];
  if (strcmp(topic, T_SEUIL) == 0) {
    int s = msg.toInt();
    if (s >= 40 && s <= 220) seuilBpm = s;
  }
  if (strcmp(topic, T_SEUIL_ML) == 0) {          // ex. "0.85"
    float s = msg.toFloat();
    if (s >= 0.5f && s <= 0.99f) {
      seuilChute = s;
      Serial.printf("[TINYML] nouveau seuil chute = %.2f\n", seuilChute);
    }
  }
}

void gererMqtt() {
  if (WiFi.status() != WL_CONNECTED) return;
  if (client.connected()) { client.loop(); return; }
  if (millis() - tMqtt > 5000) {
    tMqtt = millis();
    Serial.print("[MQTT] connexion... ");
    if (client.connect(MQTT_ID, T_ONLINE, 1, true, "offline")) {
      Serial.println("OK");
      client.publish(T_ONLINE, "online", true);
      client.subscribe(T_SEUIL);
      client.subscribe(T_SEUIL_ML);
    } else {
      Serial.printf("echec rc=%d\n", client.state());
    }
  }
}

// ================= CODE ERREUR (ordre = priorite) =================
uint8_t calculerCode() {
  if (chuteActive)                    return ERR_CHUTE;
  if (WiFi.status() != WL_CONNECTED)  return ERR_WIFI_LOST;
  if (!capteurOK && !initEchec)       return ERR_SENSOR_DISCONNECT;
  if (!capteurOK && initEchec)        return ERR_SENSOR_READ;
  if (!mpuOK)                         return ERR_MPU_DISCONNECT;
  if (!modeleOK)                      return ERR_MODELE;
  if (temp < 0 || temp > 50)          return ERR_TEMP_LIMIT;
  if (bpm <= 0)                       return ERR_SENSOR_READ;
  return ERR_NONE;
}

void publierMqtt() {
  if (!client.connected()) return;
  bool doigt = (bpm > 0 && spo2 > 0);
  char json[256];
  snprintf(json, sizeof(json),
    "{\"bpm\":%d,\"spo2\":%d,\"temp\":%.1f,\"doigt\":%s,\"capteur\":%s,\"code\":%d,\"seuil\":%d,"
    "\"mpu\":%s,\"chute\":%s,\"p_chute\":%.2f}",
    bpm, spo2, temp, doigt ? "true" : "false", capteurOK ? "true" : "false",
    errorCode, seuilBpm,
    mpuOK ? "true" : "false", chuteActive ? "true" : "false", pChute);
  client.publish(T_DATA, json);
  client.publish(T_BPM,  String(bpm).c_str());
  client.publish(T_SPO2, String(spo2).c_str());
  client.publish(T_CODE, String(errorCode).c_str());
}

// ================= INFERENCE =================
void inferer() {
  signal_t signal;
  ei_impulse_result_t result = { 0 };
  if (numpy::signal_from_buffer(buf, EI_CLASSIFIER_DSP_INPUT_FRAME_SIZE, &signal) != 0 ||
      run_classifier(&signal, &result, false) != EI_IMPULSE_OK) {
    if (modeleOK) Serial.println("[TINYML] ERREUR d'inference");
    modeleOK = false;                            // code 13 pour le diagnostic
    return;
  }
  modeleOK = true;

  // --- Classe gagnante + confiance, et probabilite de "chute"
  size_t best = 0;
  pChute = 0;
  for (size_t i = 0; i < EI_CLASSIFIER_LABEL_COUNT; i++) {
    if (result.classification[i].value > result.classification[best].value) best = i;
    if (strcmp(result.classification[i].label, "chute") == 0) pChute = result.classification[i].value;
  }
  const char* classe = result.classification[best].label;
  float confiance = result.classification[best].value;
  int ms = result.timing.dsp + result.timing.classification;

  // --- Vote : 2 des 3 dernieres fenetres au-dessus du seuil (moins de fausses alarmes)
  votes[iVote] = (pChute >= seuilChute);
  iVote = (iVote + 1) % VOTE_FENETRES;
  int nVotes = 0;
  for (int i = 0; i < VOTE_FENETRES; i++) nVotes += votes[i];

  Serial.printf("[TINYML] classe=%s confiance=%.2f p_chute=%.2f vote=%d/%d temps=%d ms\n",
                classe, confiance, pChute, nVotes, VOTE_FENETRES, ms);

  unsigned long now = millis();
  if (nVotes >= VOTE_MIN && (derniereChute == 0 || now - derniereChute > CHUTE_COOLDOWN_MS)) {
    derniereChute = now;
    chuteJusqua = now + CHUTE_HOLD_MS;
    chuteActive = true;
    errorCode = ERR_CHUTE;                       // le diagnostic le voit tout de suite
    for (int i = 0; i < VOTE_FENETRES; i++) votes[i] = false;
    Serial.printf(">>> CHUTE DETECTEE (p=%.2f, vote %d/%d)\n", pChute, nVotes, VOTE_FENETRES);
    if (client.connected()) {
      char ev[96];
      snprintf(ev, sizeof(ev), "{\"event\":\"chute\",\"confiance\":%.2f,\"votes\":%d}", pChute, nVotes);
      client.publish(T_CHUTE, ev);
    }
    publierMqtt();
  }

  // --- Publication JSON : {"classe":"marche","confiance":0.91,"probas":{...},...}
  if (client.connected()) {
    char json[300];
    int n = snprintf(json, sizeof(json), "{\"classe\":\"%s\",\"confiance\":%.2f,\"probas\":{",
                     classe, confiance);
    for (size_t i = 0; i < EI_CLASSIFIER_LABEL_COUNT && n < (int)sizeof(json); i++) {
      n += snprintf(json + n, sizeof(json) - n, "%s\"%s\":%.2f", i ? "," : "",
                    result.classification[i].label, result.classification[i].value);
    }
    if (n < (int)sizeof(json)) {
      snprintf(json + n, sizeof(json) - n,
               "},\"p_chute\":%.2f,\"votes\":%d,\"chute\":%s,\"seuil\":%.2f,\"inference_ms\":%d}",
               pChute, nVotes, chuteActive ? "true" : "false", seuilChute, ms);
      client.publish(T_TINYML, json);
    }
  }
}

// ================= MESURE CARDIAQUE (hors fenetre critique) =================
void mesureCardiaque() {
  if (!capteurPresent()) {
    if (capteurOK) Serial.println("CAPTEUR PERDU");
    capteurOK = false;
    initEchec = false;
    bpm = -1;
    spo2 = -1;
  } else if (!capteurOK) {
    if (MAX30102.begin()) {
      MAX30102.sensorStartCollect();
      capteurOK = true;
      initEchec = false;
      Serial.println("MAX30102 OK");
    } else {
      initEchec = true;
    }
  } else if (millis() - tMesure >= 4000) {
    tMesure = millis();
    MAX30102.getHeartbeatSPO2();
    spo2 = MAX30102._sHeartbeatSPO2.SPO2;
    bpm  = MAX30102._sHeartbeatSPO2.Heartbeat;
    temp = MAX30102.getTemperature_C();
    Serial.printf("SPO2=%d%% BPM=%d Temp=%.1fC\n", spo2, bpm, temp);
  }

  // Code erreur mis a jour a chaque passage, publie seulement s'il change
  // ou apres une nouvelle mesure (toutes les 4 s)
  static uint8_t dernierCode = 255;
  static unsigned long tPub = 0;
  errorCode = calculerCode();
  if (errorCode != dernierCode || millis() - tPub >= 4000) {
    if (errorCode != dernierCode) Serial.printf("Code erreur : %d\n", errorCode);
    dernierCode = errorCode;
    tPub = millis();
    publierMqtt();
  }
}

// ================= SETUP =================
void setup() {
  Serial.begin(115200);
  delay(500);

  // 1) Esclave I2C diagnostic (bus 0, GPIO21/22)
  Wire.onReceive(onReceive);
  Wire.onRequest(onRequest);
  Wire.begin((uint8_t)I2C_DEV_ADDR, SLAVE_SDA, SLAVE_SCL, 100000);

  // 2) Bus capteurs (GPIO25/26)
  I2C_2.begin(SENSOR_SDA, SENSOR_SCL, 100000);
  mpuOK = mpuInit();
  Serial.println(mpuOK ? "MPU6050 OK" : "MPU6050 ABSENT");

  periodeUs = (unsigned long)(EI_CLASSIFIER_INTERVAL_MS * 1000.0f);
  Serial.printf("Fenetre=%d echantillons, periode=%lu us, classes=%d\n",
                NSAMP, periodeUs, EI_CLASSIFIER_LABEL_COUNT);

  // 3) WiFi + MQTT
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  tWifi = millis();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
  client.setSocketTimeout(3);
  client.setBufferSize(512);

  prochainTop = micros();
}

// ================= LOOP =================
void loop() {
  gererWifi();
  gererMqtt();

  // --- Fin de l'etat "chute" apres 10 s
  if (chuteActive && (long)(millis() - chuteJusqua) >= 0) chuteActive = false;

  // --- Acquisition accelerometre a cadence fixe (sans delay)
  if ((long)(micros() - prochainTop) >= 0) {
    prochainTop += periodeUs;
    float ax, ay, az;
    if (mpuOK) {
      if (mpuLire(ax, ay, az)) {
#if MODE_CALIB
        Serial.printf("%.2f,%.2f,%.2f\n", ax, ay, az);
#else
        if (nFrames < NSAMP) {
          buf[nFrames * AXES + 0] = ax;
          buf[nFrames * AXES + 1] = ay;
          buf[nFrames * AXES + 2] = az;
          nFrames++;
        }
#endif
      } else {
        // Lecture impossible : capteur debranche -> code 12, fenetre videe
        Serial.println("MPU6050 PERDU");
        mpuOK = false;
        nFrames = 0;
      }
    } else if (millis() - tCheck > 2000) {
      tCheck = millis();
      mpuOK = mpuInit();                          // reconnexion a chaud
      if (mpuOK) Serial.println("MPU6050 reconnecte");
    }
  }

#if !MODE_CALIB
  // --- Fenetre pleine : inference, puis on garde 75 % (pas de 500 ms)
  if (nFrames >= NSAMP) {
    inferer();
    int garde = NSAMP - HOP;
    memmove(buf, buf + HOP * AXES, garde * AXES * sizeof(float));
    nFrames = garde;

    // Mesure cardiaque juste apres l'inference, une fois par seconde
    if (millis() - tCardio >= 1000) {
      tCardio = millis();
      mesureCardiaque();
    }
    prochainTop = micros();     // resynchronisation de la cadence
  }
#endif

  // --- Si le MPU est absent, la partie cardiaque continue quand meme
  if ((!mpuOK || MODE_CALIB) && millis() - tCardio >= 1000) {
    tCardio = millis();
    mesureCardiaque();
  }
}
```

#### Code du nœud de diagnostic (maître I2C)

```cpp
/*
 * =====================================================================
 *  NŒUD DE DIAGNOSTIC : ESP32 FireBeetle ("valise de diagnostic")
 *  Moniteur cardiaque + détection de chute · Mini-projet ISIS 2026
 * =====================================================================
 *  Maître I2C : toutes les 2 s, demande 1 octet (code d'erreur) au
 *  nœud principal (esclave 0x55) et affiche sa signification sur le
 *  Serial Monitor (115200 bauds).
 *  Câblage : GPIO21 (SDA) ↔ GPIO21 du principal
 *            GPIO22 (SCL) ↔ GPIO22 du principal
 *            GND          ↔ GND du principal
 * =====================================================================
 */
#include "Wire.h"

#define I2C_DEV_ADDR 0x55

// =====================================
// TABLE DES CODES ERREUR
// =====================================
#define ERR_NONE              0
#define ERR_WIFI_LOST         1
#define ERR_SENSOR_DISCONNECT 2
#define ERR_SENSOR_READ       3
#define ERR_TEMP_LIMIT        4
#define ERR_LOW_VOLTAGE       5
#define ERR_SERIAL_LOST       6
#define ERR_LOW_MEMORY        7
#define ERR_I2C               8
#define ERR_WATCHDOG          9
#define ERR_UNKNOWN           10
#define ERR_CHUTE             11   // NOUVEAU : chute detectee
#define ERR_MPU_DISCONNECT    12   // NOUVEAU : accelerometre non connecte
#define ERR_MODELE            13   // NOUVEAU : inference TinyML en echec

// =====================================
// CORRESPONDANCE CODE / DESCRIPTION
// =====================================
const char* getErrorMessage(uint8_t code) {
  switch (code) {
    case ERR_NONE:              return "Aucune erreur";
    case ERR_WIFI_LOST:         return "Perte du Wifi";
    case ERR_SENSOR_DISCONNECT: return "Capteur non connecte";
    case ERR_SENSOR_READ:       return "Erreur de lecture du capteur";
    case ERR_TEMP_LIMIT:        return "Temperature hors limites";
    case ERR_LOW_VOLTAGE:       return "Tension alimentation insuffisante";
    case ERR_SERIAL_LOST:       return "Perte communication serie";
    case ERR_LOW_MEMORY:        return "Memoire insuffisante";
    case ERR_I2C:               return "Erreur communication I2C";
    case ERR_WATCHDOG:          return "Watchdog declenche";
    case ERR_UNKNOWN:           return "Erreur systeme inconnue";
    case ERR_CHUTE:             return "ALERTE : chute detectee !";
    case ERR_MPU_DISCONNECT:    return "Accelerometre (MPU6050) non connecte";
    case ERR_MODELE:            return "Modele TinyML : inference en echec";
    default:                    return "Code erreur non repertorie";
  }
}

// =====================================
// INITIALISATION
// =====================================
void setup() {
  Serial.begin(115200);
  Wire.begin();                       // SDA = GPIO21, SCL = GPIO22
  Serial.println("ESP32 Master initialise");
}

// =====================================
// BOUCLE PRINCIPALE
// =====================================
void loop() {
  delay(2000);

  // Demande d'un seul octet au Slave
  uint8_t bytesReceived = Wire.requestFrom((uint8_t)I2C_DEV_ADDR, (uint8_t)1);

  if (bytesReceived == 1 && Wire.available()) {
    uint8_t receivedCode = Wire.read();

    Serial.println("-----------------------------");
    Serial.print("Code erreur : ");
    Serial.println(receivedCode);
    Serial.print("Description : ");
    Serial.println(getErrorMessage(receivedCode));
    Serial.println("-----------------------------");
  } else {
    Serial.println("Erreur : aucune reponse du Slave");
  }
}
```

#### Résultat

**Serial Monitor du nœud principal (115200 bauds)**

```text
[TINYML] classe=normal confiance=0.98 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=1.00 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.75 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=normal confiance=0.99 p_chute=0.00 vote=0/3 temps=7 ms
[TINYML] classe=chute confiance=0.99 p_chute=0.99 vote=1/3 temps=7 ms
[TINYML] classe=chute confiance=1.00 p_chute=1.00 vote=2/3 temps=7 ms
>>> CHUTE DETECTEE (p=1.00, vote 2/3)
[TINYML] classe=chute confiance=1.00 p_chute=1.00 vote=1/3 temps=7 ms
[TINYML] classe=chute confiance=0.99 p_chute=0.99 vote=2/3 temps=7 ms
SPO2=-1% BPM=-1 Temp=24.1C
```

**Serial Monitor du nœud de diagnostic**

```text
-----------------------------
Code erreur : 11
Description : ALERTE : chute detectee !
-----------------------------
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



---

## 10. Test sur la carte en conditions réelles

La page **« Test du modèle »** du dashboard calcule la qualité **avec le vrai capteur et le vrai ESP32** :
1. Choisir la classe réellement faite (`marche`, `normal` ou `chute`) et une durée de 6 s.
2. Cliquer sur **Lancer l'essai**, puis faire le mouvement.
3. Règle de décision d'un essai : « chute » si une chute a été **confirmée par le vote** pendant l'essai, sinon la **classe majoritaire** des fenêtres reçues.
4. Le dashboard met à jour la **matrice de confusion**, la précision, le rappel et le **F1** de chaque classe.

<p align="center">
<!-- À COMPLÉTER : capture de la page Test du modèle -->
<img src="https://github.com/user-attachments/assets/2f74411c-645b-4661-8bd3-23c2dc6d9ca4" alt="Capture d'écran de la page Test du modèle" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>



---

## 11. Intégration Node-RED : onglet TinyML

<p align="center">
<!-- À COMPLÉTER : capture du flow de l'onglet TinyML -->
<img src="https://github.com/user-attachments/assets/208ed4ae-a57d-42e0-997d-8ad8d2f2858a" alt="Capture d'écran de l'onglet TinyML" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

### 11.1 Installation
1. Sauvegarder le flux actuel du Raspberry : `~/.node-red/flows.json`.
2. Remplacer ce fichier par le flux fourni (`node-red/flows.json`), puis redémarrer Node-RED.

> Importer un onglet dans un flux qui le contient déjà crée des doublons. Préférez le remplacement du fichier.

3. Vérifier que les onglets **TinyML** et **Assistant** sont présents, sans nœud en erreur.
4. Dashboard : http://172.18.32.39:1880/ui → menu ☰ → **Détection de chute**.

### 11.2 Organisation du flow

| Bloc | Entrées | Ce qu'il fait | Affichage sur le dashboard |
|---|---|---|---|
| **1. Résultat du modèle** | `projet/tinyml/result` | Met en forme la classe, la confiance et les 3 probabilités | Classe prédite · jauge de confiance · graphique des 3 probabilités · temps d'inférence et vote |
| **2. Alerte chute** | `projet/principal/chute`, `esp32/button1`, bouton du dashboard, réponse de l'assistant | Gère l'alarme (voir 11.3) et commande la LED (`esp32/output`) | Texte d'alerte · bouton « Acquitter » · curseur du seuil (envoyé à l'ESP32) |
| **3. Historique** | `projet/tinyml/result`, `projet/principal/chute` | Une ligne à **chaque changement de classe**, plus les chutes confirmées (10 dernières) | Tableau heure / classe / confiance / durée |
| **4. Objectif de marche** | `projet/tinyml/result`, tick de 10 s | Cumule le temps classé `marche`, rappelle ou félicite | Jauge des minutes · objectif · réglages · bouton « Tester le rappel » |
| **5. Test qualité** | `projet/tinyml/result`, `projet/principal/chute` | Essais réels, matrice de confusion, F1 | Page « Test du modèle » |
| **6. Son de chute** | `projet/principal/chute`, état de l'alerte | Sirène sur le PC, au même instant que l'alerte visuelle | Bouton de sirène dans le groupe « Alerte chute » |

<p align="center">
<!-- À COMPLÉTER : capture de la page Détection de chute du dashboard -->
<img src="https://github.com/user-attachments/assets/83bb56d8-a52d-4618-9459-4c374d2011ce" alt="Dashboard de détection de chute" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

### 11.3 Logique de l'alarme de chute
```text
Chute confirmée (vote 2/3 au-dessus du seuil)
   │  LED ON · popup · « CHUTE DÉTECTÉE ! Appuyez sur le bouton si tout va bien (30 s) »
   │  son « Alerte. Chute détectée » (navigateur : un clic sur la sirène après chaque rechargement)
   │  + l'assistant Vigi demande : « Est-ce que vous allez bien ? »
   ├── bouton physique appuyé avant 30 s ──► « Fausse alerte, la personne va bien » · LED OFF · son arrêté
   ├── la personne répond « je vais bien » à Vigi ──► alerte acquittée · LED OFF
   └── aucune réponse après 30 s ──► « URGENCE » · son « Urgence » · contacts d'urgence prévenus
                                       └── l'aidant clique sur « Acquitter » ──► LED OFF
```
- **Seuil de confiance** : réglable de 0,50 à 0,99 sur le dashboard. Il est envoyé à l'ESP32 par `projet/tinyml/seuil` (message *retain*).
- **Bouton du nœud de pilotage** : il acquitte l'alarme, comme l'exige la consigne.

### 11.4 Objectif de marche (lutte contre la sédentarité)
- Chaque résultat `marche` ajoute le temps écoulé depuis le résultat précédent (environ 0,5 s). Le compteur repart à 0 à minuit.
- **Objectif** de 30 min par jour, réglable de 10 à 60 min.
- **1er rappel** à 13 h : si l'objectif n'est pas atteint, une popup s'affiche et **Vigi le dit à voix haute**. **2e rappel** à 17 h.
- **Félicitations** dès que l'objectif est atteint.
- Il n'y a pas de rappel automatique dans l'heure qui suit un redémarrage de Node-RED. Le bouton « Tester le rappel » sert à la démonstration.

---

## 12. Assistant conversationnel « Vigi »

<p align="center">
<!-- À COMPLÉTER : capture de la page Assistant pendant une conversation -->
<img src="https://github.com/user-attachments/assets/7ac81002-a9f1-4667-9bfd-fc42ef1f9d66" alt="Capture d'écran de la page Assistant" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

### 12.1 Principe et sécurité
Vigi parle à la personne par écrit et **à voix haute**. Elle peut répondre au clavier, avec des **boutons rapides** (« Je vais bien », « J'ai mal », « Ambulance »), ou avec le **bouton physique**.

**Choix de conception important : le LLM ne décide jamais seul.**
- Le **LLM** sert uniquement à **dialoguer** et à **comprendre** la réponse. Il renvoie un JSON :
  `{"message":"…","intention":"ok|aide|appeler|urgence|fin|inconnu","contact":"…"}`
- C'est un **automate déterministe** dans Node-RED (nœud « Agent (décisions) ») qui agit : acquitter, prévenir un contact précis, ou prévenir automatiquement les contacts d'urgence.
- Si le LLM est désactivé, ne répond pas en 10 s, ou s'il n'y a pas d'Internet, un **mode de secours par mots-clés** prend le relais. **La chaîne de sécurité fonctionne toujours.**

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
1. Nœud **« Préparer requête LLM »** : `url: 'https://api.groq.com/openai/v1/chat/completions'` et `model: 'openai/gpt-oss-120b'`.
2. Nœud **« Appel LLM »** → *Authentification* : **Jeton porteur (Bearer)** → coller la clé → *Done* → *Deploy*. La clé est stockée par Node-RED et **n'apparaît pas dans le fichier de flux** : elle n'est jamais sur GitHub.
3. Activer « Utiliser le LLM » sur la page Assistant, puis tester « Je vais bien ». Le nœud « Lire réponse LLM » est **vert** en cas de succès, et **rouge** (« erreur LLM ») en cas d'échec : le panneau Debug indique alors le code HTTP.


Le prompt système impose : réponse en français, vouvoiement, 1 à 2 phrases, **aucun diagnostic médical**, et ne **jamais** dire qu'un contact a été appelé (c'est le système qui le confirme lui-même).

### 12.4 Contacts et envoi des alertes
- Page **Contacts** du dashboard : **ajouter, modifier ou supprimer** une personne (nom, lien, téléphone, priorité, « prévenue automatiquement en urgence »). Le numéro est cliquable (📞) sur un téléphone.
- La liste est enregistrée sur le Raspberry Pi dans `contacts_vigisenior.json`. Elle **n'est pas dans le flow**, donc **aucun numéro sur GitHub**.
- **Envoi des alertes** (nœud « Envoyer l'alerte ») :
  - `simulation` (par défaut) : affichage dans le journal, testé ;
  - `ntfy` : notification sur les téléphones abonnés. À COMPLÉTER : résultat du test.
- Les numéros d'urgence réels (15, 112, 18, 17, 114) sont **toujours simulés**.

Exemple de message envoyé :
> [VigiSenior] Chute détectée à 14:32. Confiance du modèle : 95 %. Pas de réponse 30 s après la chute. Dernière réponse de la personne : aucune.

---

## 13. Nœud de diagnostic : nouveaux codes

| Code | Message affiché | Situation de test |
|---|---|---|
| 11 | ALERTE : chute detectee ! | Faire tomber le boîtier sur un coussin |
| 12 | Accelerometre (MPU6050) non connecte | Débrancher un fil du MPU6050 |
| 13 | Modele TinyML : inference en echec | Erreur de `run_classifier()` |

Cela fait **remonter l'état du modèle au nœud de diagnostic**, une des pistes proposées par la consigne. Si le MPU6050 est débranché, la **partie cardiaque continue** de fonctionner.

---

## 14. Démonstration et tests

| # | Action | Résultat attendu | ✔ |
|---|---|---|---|
| 1 | Marcher avec le boîtier | Classe `marche` sur le dashboard, minutes de marche qui augmentent | |
| 2 | S'asseoir, se lever | Classe `normal` | |
| 3 | Chute sur un coussin | LED ON, popup, son, Vigi parle ; diagnostic : code 11 | |
| 4 | Appui sur le bouton physique avant 30 s | « Fausse alerte », LED OFF, son arrêté | |
| 5 | Chute, puis répondre « J'ai mal » puis demander de prévenir un contact | Vigi propose, puis le contact est prévenu (journal ou ntfy) | |
| 6 | Chute sans répondre | Après 30 s : URGENCE, contacts d'urgence prévenus automatiquement | |
| 7 | Curseur du seuil à 0,95 | Moins de détections | |
| 8 | Débrancher le MPU6050 | Diagnostic code 12, BPM toujours affiché | |
| 9 | « Tester le rappel maintenant » | Popup et message vocal de Vigi | |
| 10 | Saisir la tension 185/110 | Vigi pose une question ; sans réponse en 60 s, contacts prévenus | |
| 11 | Désactiver le LLM (interrupteur) | Vigi répond quand même (mode de secours) | |
| 12 | 10 essais par classe sur « Test du modèle » | Matrice de confusion et F1 sur la carte | |

À COMPLÉTER : cochez les tests réellement réalisés.

---

## 15. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| Lien SisFall hors ligne | Le lien de l'université ne fonctionne plus | Utilisation d'un miroir, vérification du contenu (38 sujets, `Readme.txt`) |
| Valeurs SisFall incompréhensibles | Valeurs **brutes** de l'ADC | Conversion en m/s² avec la formule du `Readme.txt` |
| *« Explicit validation split is enabled, but this project has no validation samples »* | Option « Explicit validation set » activée | La désactiver dans *Data acquisition* → *Advanced settings* |
| Risque de résultats trop optimistes | Mêmes personnes en entraînement et en test | Séparation **par sujet** |
| Fausses alarmes ponctuelles | Une seule fenêtre au-dessus du seuil suffisait | **Vote 2/3** |
| Onglet importé avec nœuds mal configurés | Fichier prévu pour Dashboard 2.0, alors que nous utilisons l'ancien dashboard | Nœuds `ui_*` de node-red-dashboard |
| Import d'onglet en doublon | Onglet déjà présent dans le flux | Remplacer le fichier de flux |
| Erreur 402 de l'API LLM | Facturation non configurée | Activer la facturation, ou passer à un fournisseur gratuit |
| Erreur 404 de l'API LLM | Modèle retiré par le fournisseur | Remplacer par un modèle actif (`openai/gpt-oss-120b`) |
| Son de chute non automatique | Restriction du navigateur | Un clic sur la sirène, ou le paramètre `--autoplay-policy` |
| À COMPLÉTER | | |

---

## 16. Limites du système

- **Données de chute** : dans SisFall, les chutes sont simulées par des volontaires en laboratoire. Les vraies chutes de personnes âgées peuvent être plus lentes et plus variées.
- **Capteur différent** : ADXL345 dans le jeu de données, MPU6050 chez nous. L'orientation à la ceinture peut aussi varier.
- **Fenêtre courte** (2 s) : le modèle ne voit pas l'**immobilité prolongée** après une chute, qui est un signe de gravité.
- **Confusions** avec les gestes brusques (s'effondrer dans un fauteuil, s'asseoir vite).
- **SpO2 et BPM** : le MAX30102 n'est **pas un dispositif médical** et il est sensible aux mouvements. La **tension n'est pas mesurée**, elle est saisie à la main.
- **LLM** : il peut mal comprendre, d'où l'automate et le mode de secours. Il faut Internet et une clé API.
- **Alertes** : simulées pendant la démonstration, sauf si le mode ntfy est configuré. Un vrai service demanderait un opérateur fiable et une validation médicale.
- Le temps de marche et l'historique sont gardés en mémoire : ils sont **perdus si Node-RED redémarre**.

---

## 17. Améliorations et perspectives

**Améliorations réalisées :**
- ✅ **Vote sur plusieurs fenêtres** successives (moins de fausses alarmes)
- ✅ **Seuil de confiance réglable** depuis le dashboard et renvoyé à l'ESP32
- ✅ **État du modèle remonté au nœud de diagnostic** (codes 11, 12, 13)
- ✅ **Test sur des personnes jamais vues** (séparation par sujet) et **test sur la carte** avec matrice de confusion et F1
- ✅ **Combinaison de capteurs** : BPM élevé signalé seulement au repos (TinyML + MAX30102)
- ✅ **Suivi de l'objectif de marche** et rappels contre la sédentarité
- ✅ **Alarme sonore synchronisée** avec l'alerte chute
- ✅ **Contacts modifiables** depuis le dashboard
- ⬜ **Assistant conversationnel avec LLM** : à cocher une fois le test réussi
- À COMPLÉTER

**Pistes :**
- Bloc **Anomaly detection (K-means)** d'Edge Impulse, pour repérer les mouvements jamais vus à l'entraînement
- Détecter l'**immobilité après la chute** (fenêtre plus longue, ou règle sur la variance)
- Utiliser aussi le **gyroscope** du MPU6050 (6 axes)
- Sauvegarder l'historique et produire un **rapport quotidien** pour l'aidant

---

## 18. Références

- A. Sucerquia, J. D. López, J. F. Vargas-Bonilla, *SisFall: A Fall and Movement Dataset*, Sensors 17(1):198, 2017, doi:[10.3390/s17010198](https://doi.org/10.3390/s17010198), licence CC BY 4.0
- Edge Impulse, documentation : [Spectral features](https://docs.edgeimpulse.com/docs/edge-impulse-studio/processing-blocks/spectral-features), [Arduino library](https://docs.edgeimpulse.com/docs/run-inference/arduino-library), [Data forwarder](https://docs.edgeimpulse.com/docs/tools/edge-impulse-cli/cli-data-forwarder), [Explicit validation set](https://docs.edgeimpulse.com/studio/projects/data-acquisition/dataset/advanced-settings)
- InvenSense, *MPU-6000/MPU-6050 Register Map and Descriptions* (registres 0x1A, 0x1C, 0x3B, 0x6B)
- Groq, [modèles disponibles](https://console.groq.com/docs/models)
- [node-red-dashboard](https://flows.nodered.org/node/node-red-dashboard) · [ntfy](https://ntfy.sh/)
- Partie Infrastructure : voir la page précédente du wiki
- Cours et TP TinyML de M. Djemaa

---

## Équipe
- À COMPLÉTER : noms complets des trois membres
- Encadrants : A. Combes (Infrastructure) · M. Djemaa (TinyML)