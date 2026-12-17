# Détection de chute embarquée (TinyML) et assistant « Vigi » : ESP32, Edge Impulse, MQTT et Node-RED

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie TinyML**
**Thématique choisie : maintien à domicile et autonomie**

<p align="center">
<img src="https://github.com/user-attachments/assets/5cba156f-9794-4252-ab8f-27e023e77b31" alt="Vue d'ensemble du projet" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

Dans la partie Infrastructure, nous avons construit un moniteur cardiaque connecté. Dans cette partie, nous ajoutons au **nœud principal** un accéléromètre et un **modèle d'intelligence artificielle embarqué (TinyML)**. Il reconnaît en temps réel, **directement sur l'ESP32**, ce que fait une personne âgée qui vit seule : **marcher**, une activité **normale** (s'asseoir, se lever, se pencher…) ou **tomber**.

Quand une **chute** est détectée :
- la LED s'allume ;
- une alarme apparaît sur le dashboard, avec un son sur le PC ;
- l'assistant conversationnel **« Vigi »** demande à la personne si elle va bien.

Le bouton du nœud de pilotage permet d'acquitter l'alarme. Sans réponse, les **contacts d'urgence sont prévenus automatiquement**. Le modèle sert aussi à **lutter contre la sédentarité** : le temps de marche est cumulé.

Ce wiki explique **toutes les étapes, de A à Z**.

> 📸 **Photo à ajouter : photo du montage complet**
> Prendre en photo toute la table : les 3 ESP32, le MPU6050, le MAX30102, la LED, le bouton, le Raspberry Pi.
> ![Montage complet](URL_A_REMPLACER)

---

## Sommaire
(inchangé : liste des 18 parties)

---

## 1. Cas d'usage et classes

Les chutes sont la première cause d'accident chez les personnes âgées. Après une chute, la personne ne peut parfois **ni se relever, ni appeler à l'aide**. Notre système détecte la chute **sans action de la personne**, puis lui parle pour savoir si elle a besoin d'aide.

| Classe | Mouvements | Rôle dans le système |
|---|---|---|
| `marche` | marcher, marcher vite, monter et descendre des escaliers | Contrôler l'objectif de marche du jour |
| `normal` | s'asseoir, se lever, se coucher, se pencher, rester debout, petit saut | **Situation normale** |
| `chute` | chutes en avant, en arrière, sur le côté, en s'asseyant, en se relevant… | **Classe critique** : alarme, LED, assistant |

> 📸 **Photos à ajouter : les 3 classes en situation**
> 3 petites photos côte à côte : quelqu'un qui marche, quelqu'un assis, quelqu'un qui simule une chute sur un matelas.
> ![Les 3 classes](URL_A_REMPLACER)

---

## 2. Architecture mise à jour

(garder le schéma Mermaid d'origine)

> 📸 **Photo à ajouter : capture du schéma rendu**
> Capture d'écran du schéma une fois affiché sur GitHub, au cas où Mermaid ne s'afficherait pas chez le lecteur.
> ![Architecture](URL_A_REMPLACER)

### Nouveaux topics MQTT
(garder le tableau et les exemples d'origine)

> 📸 **Photos à ajouter : preuve que ça marche**
> 1. Capture du **Serial Monitor** avec les lignes `[TINYML] classe=...`.
> 2. Capture de **MQTT Explorer** (ou `mosquitto_sub`) montrant `projet/tinyml/result`.
> ![Serial Monitor TinyML](URL_A_REMPLACER)
> ![Messages MQTT](URL_A_REMPLACER)

---

## 3. Prérequis
(garder les 2 tableaux d'origine)

> 📸 **Photos à ajouter**
> 1. Capture de la page de création de compte **Edge Impulse**.
> 2. Capture de la page **Groq** où l'on crée la clé API (**masquer la clé** !).
> 3. Capture de l'app **ntfy** sur le téléphone, avec le topic créé.
> ![Compte Edge Impulse](URL_A_REMPLACER)
> ![Clé API Groq (masquée)](URL_A_REMPLACER)
> ![Application ntfy](URL_A_REMPLACER)

---

## 4. Matériel ajouté et câblage
(garder le tableau du matériel et celui du câblage)

> 📸 **Photos à ajouter : câblage**
> 1. **Photo du MPU6050** seul, avec les broches VCC, GND, SDA, SCL bien visibles.
> 2. **Photo du câblage réel** sur la breadboard, en gros plan, avec les fils SDA (GPIO25) et SCL (GPIO26) partagés avec le MAX30102.
> 3. **Schéma de câblage** fait avec Fritzing ou Wokwi, avec les couleurs des fils.
> ![MPU6050](URL_A_REMPLACER)
> ![Câblage réel](URL_A_REMPLACER)
> ![Schéma de câblage](URL_A_REMPLACER)

> 💡 Astuce : écrivez sur la photo avec des flèches (PowerPoint ou Paint) « SDA → GPIO25 », etc.

---

## 5. Les données

### 5.1 Jeu de données open source : SisFall
(garder le tableau de présentation)

| | |
|---|---|
| **Lien de téléchargement** | http://sistemic.udea.edu.co/en/research/projects/english-falls/ *(vérifiez que c'est bien le lien que vous avez utilisé)* |

> 📸 **Photo à ajouter : le jeu de données**
> 1. Capture de la **page de téléchargement** SisFall.
> 2. Capture de l'**explorateur de fichiers** avec les dossiers SA01, SA02, SE01…
> ![Page SisFall](URL_A_REMPLACER)
> ![Dossiers SisFall](URL_A_REMPLACER)

### 5.2 Préparation des données (script Python)
(garder le tableau des 8 étapes)

> 📸 **Photos à ajouter**
> 1. Capture du **code** `sisfall_3classes_edge_impulse.py` (les parties importantes : conversion, rééchantillonnage, fenêtre centrée sur l'impact).
> 2. Capture du **terminal** pendant l'exécution du script, avec le message final.
> 3. Capture du **dossier de sortie** avec les CSV (`chute.F01_SA01_R01.csv`…).
> 4. **Graphique** (matplotlib) d'une fenêtre de chute, avec le pic au milieu, et d'une fenêtre de marche pour comparer.
> ![Code Python](URL_A_REMPLACER)
> ![Exécution du script](URL_A_REMPLACER)
> ![Fichiers CSV générés](URL_A_REMPLACER)
> ![Signal chute vs marche](URL_A_REMPLACER)

### 5.3 Répartition obtenue (environ 80/20)
(garder le tableau)

<p align="center">
<img src="https://github.com/user-attachments/assets/d41f9d4b-7694-4941-ab65-3b3cb7bc7faa" alt="Répartition des données" width="376" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

### 5.4 Import dans Edge Impulse
1. *Data acquisition* → *Add data* → *Upload data*.
2. *Select a folder* → dossier `training` → catégorie **Training** → *Infer label from filename* → *Upload*.
3. Même chose avec le dossier `testing`, en catégorie **Test**.

> 📸 **Photos à ajouter : une capture par étape**
> ![Étape 1 : Upload data](URL_A_REMPLACER)
> ![Étape 2 : choix du dossier training](URL_A_REMPLACER)
> ![Étape 3 : dossier testing](URL_A_REMPLACER)

<p align="center">
<img src="https://github.com/user-attachments/assets/ec101b46-725f-40b8-bc7f-e18f3acc4dd9" alt="Données importées dans Edge Impulse" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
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

### 7.1 Validation (pendant l'entraînement)

<p align="center">
<img src="https://github.com/user-attachments/assets/6cf1469f-3251-4362-a0ec-b11b8cdff3d3" alt="957153748_1730768095148372_3414404062238770193_n" width="747" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

### 7.2 Jeu de test (personnes jamais vues)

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

> À compléter à partir de vos chiffres (filtre « incorrect » dans *Model testing*) : quels fichiers ou quels mouvements sont mal classés, et pourquoi.

- **`normal` → `chute`** (fausses alarmes) : À COMPLÉTER (ex. activités où une forte décélération est suivie d'une immobilité, comme s'asseoir brusquement).
- **`chute` → `normal`** (chutes ratées) : À COMPLÉTER (ex. chutes lentes ou amorties).
- **`marche` ↔ `normal`** : À COMPLÉTER (ex. les transitions, comme se lever puis faire un pas).

### 7.4 Améliorations essayées

| Version | Changement | Résultat |
|---|---|---|
| Modèle de base | 3 classes (`marche` / `normal` / `chute`), séparation par sujet | À COMPLÉTER (précision et F1 de la chute) |
| + vote | Chute confirmée seulement si **2 fenêtres sur les 3 dernières** dépassent le seuil (sur l'ESP32) | Moins de fausses alarmes dues à une seule fenêtre isolée (à mesurer, voir section 10) |
| + seuil réglable | Seuil de confiance réglable depuis le dashboard (0,80 par défaut) | Permet de choisir le compromis entre chutes ratées et fausses alarmes |

---

## 8. Optimisation : int8 ou float32

Edge Impulse propose deux versions du modèle :
- **float32** : les poids sont des nombres à virgule sur 32 bits ;
- **int8 (quantifié)** : les poids sont des entiers sur 8 bits, **environ 4 fois plus petits**.

Tableau à remplir avec *Deployment* (latence, RAM, Flash) et *Model testing* (précision) :

| Version | Précision (test) | F1 chute | Latence (Edge Impulse) | RAM | Flash |
|---|---|---|---|---|---|
| float32 | **À COMPLÉTER** | | | | |
| **int8** (choisi) | **À COMPLÉTER** | | | | |

<p align="center">
<img src="https://github.com/user-attachments/assets/29d073ac-e0f9-4214-9310-cb020fdbe752" alt="957150446_1898685328242837_2921784761798217729_n" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

**Notre choix : int8 avec l'EON Compiler.** À COMPLÉTER (écart de précision observé, et gain de mémoire). L'EON Compiler génère du code C++ spécifique au modèle, ce qui économise encore de la RAM et de la Flash.

*Remarque :* les estimations de latence d'Edge Impulse sont calculées pour une cible de référence. La latence **réelle sur notre ESP32** est mesurée dans la section 10.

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

Le nœud principal garde tout ce qui a été fait dans la partie Infrastructure (MAX30102, MQTT, Last Will, esclave I2C) et ajoute ces blocs :

| Bloc | Rôle |
|---|---|
| `mpuInit()` / `mpuLire()` | Configure le MPU6050 par ses registres (réveil `0x6B`, ±16 g `0x1C`, filtre `0x1A`) et lit les 3 axes, convertis en m/s² |
| `MAP_X/Y/Z` | Réoriente les axes pour retrouver l'orientation de SisFall (Y vertical) |
| Boucle d'acquisition | Lit le capteur **toutes les 20 ms**, sans `delay()`, et range les valeurs dans un buffer de 100 × 3 |
| `inferer()` | Lance le modèle, récupère la classe gagnante, sa confiance et la probabilité `chute`, applique le **vote**, puis publie en MQTT |
| Fenêtre glissante | Après chaque inférence, on garde les 75 derniers échantillons, donc une nouvelle inférence toutes les **500 ms** |
| `mesureCardiaque()` | Lecture du MAX30102 **après** l'inférence, pour ne pas perturber la cadence de 50 Hz |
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

**Protocole :** À COMPLÉTER (nombre d'essais par classe, personne qui a réalisé les essais, qui n'a pas servi à l'entraînement).

| Réel ↓ / Prédit → | marche | normal | chute | F1 |
|---|---|---|---|---|
| **marche** | | | | |
| **normal** | | | | |
| **chute** | | | | |

<p align="center">
<!-- À COMPLÉTER : capture de la page Test du modèle -->
<img src="https://github.com/user-attachments/assets/2f74411c-645b-4661-8bd3-23c2dc6d9ca4" alt="Capture d'écran de la page Test du modèle" width="760" style="max-width:100%;height:auto;object-fit:contain;display:block;margin:20px auto;" />
</p>

**Performances mesurées sur la carte :**

| | Valeur |
|---|---|
| Temps d'inférence (Serial Monitor) | **À COMPLÉTER** ms |
| Flash utilisée (compilation Arduino) | **À COMPLÉTER** octets (… %) |
| RAM utilisée (variables globales) | **À COMPLÉTER** octets (… %) |

**Comparaison avec Edge Impulse :** À COMPLÉTER. Expliquez les écarts : personne différente, capteur MPU6050 au lieu de l'ADXL345, orientation pas exactement identique.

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

À COMPLÉTER : résultat de votre test (réponse obtenue, ou code d'erreur rencontré).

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