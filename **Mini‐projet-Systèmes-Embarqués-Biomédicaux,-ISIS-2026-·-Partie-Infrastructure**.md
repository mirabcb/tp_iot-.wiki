# ❤️ Moniteur cardiaque connecté : ESP32, I2C, MQTT et Node-RED

**Mini-projet Systèmes Embarqués Biomédicaux, ISIS 2026 · Partie Infrastructure**
**Thème choisi : douleurs thoraciques**

> 📸 **À AJOUTER : PHOTO PRINCIPALE DU PROTOTYPE**
![alt](url)
> Une belle photo, prise de haut, où l'on voit **les 3 ESP32, le capteur au doigt, la LED allumée et le dashboard sur l'écran du PC**.

Ce prototype mesure en continu la **fréquence cardiaque (BPM)** et la **saturation en oxygène (SpO2)** d'un patient avec un capteur optique posé sur le doigt. Les mesures sont envoyées sans fil, par **MQTT**, à un **Raspberry Pi** qui les affiche en temps réel sur un **dashboard Node-RED**.

Quand le BPM dépasse un seuil réglable, ou en cas de panne (capteur débranché, nœud hors ligne), **une alarme se déclenche**. Elle se manifeste de trois façons : une LED s'allume sur un second ESP32, une popup apparaît et une sirène sonne sur le dashboard. Un **bouton physique** permet d'acquitter l'alarme. Un troisième ESP32, relié en **I2C**, joue le rôle de **valise de diagnostic**.

---

## Sommaire
1. [Project overview](#1-project-overview)
2. [Prérequis](#2-prérequis)
3. [Composants nécessaires (parts required)](#3-composants-nécessaires-parts-required)
4. [Schémas électriques](#4-schémas-électriques)
5. [Fonctionnement de chaque nœud](#5-fonctionnement-de-chaque-nœud)
6. [Communication MQTT](#6-communication-mqtt)
7. [Flow Node-RED et dashboard](#7-flow-node-red-et-dashboard)
8. [Explications sur le code](#8-explications-sur-le-code)
9. [Démonstration et tests](#9-démonstration-et-tests)
10. [Difficultés rencontrées et solutions](#10-difficultés-rencontrées-et-solutions)
11. [Améliorations et perspectives](#11-améliorations-et-perspectives)
12. [Code source](#12-code-source)
13. [Références](#13-références)


## 1. Project overview

Architecture du système :

(architecture image)

Le système est composé de **5 éléments** :

| Élément | Rôle | Liaisons |
|---|---|---|
| **ESP32 n°1 : nœud principal** | Lit le capteur cardiaque, publie BPM et SpO2 en JSON, calcule un code d'erreur | I2C (capteur) · I2C (diagnostic) · WiFi/MQTT |
| **ESP32 n°2 : nœud de diagnostic** | Interroge le nœud principal toutes les 2 s et affiche son état sur le Serial Monitor | I2C · USB vers le PC |
| **ESP32 n°3 : nœud de pilotage** | LED commandée à distance, bouton qui envoie son état | WiFi/MQTT |
| **Raspberry Pi 4** | Broker MQTT (Mosquitto), Node-RED et dashboard, logique d'alarme | WiFi · HTTP · SSH |
| **PC** | Affiche le dashboard, programme les ESP32, lit le diagnostic | HTTP · SSH · USB |

### Principe général
1. Le **nœud principal** lit le capteur toutes les 4 s et publie un message JSON sur `projet/principal/data`.
2. **Node-RED** reçoit ce message : il trace les courbes, met à jour la jauge et exécute la **logique d'alarme**.
3. Si le BPM dépasse le seuil, Node-RED publie `on` sur `esp32/output` : la **LED du nœud de pilotage s'allume**, une popup s'affiche et une sirène sonne sur le dashboard.
4. Un **appui court sur le bouton** du nœud de pilotage acquitte l'alarme. Un **appui long** démarre ou arrête l'enregistrement des mesures.
5. En parallèle, le **nœud de diagnostic** lit en I2C le code d'erreur du nœud principal et l'affiche en clair : « Aucune erreur », « Perte du Wifi », « Capteur non connecte »…

**Choix d'architecture :** toute l'**intelligence** (seuil, alarme, acquittement, enregistrement) est **centralisée dans Node-RED**. Les ESP32 restent simples : l'un **mesure**, l'autre **exécute**. On peut ainsi modifier le seuil ou la logique depuis le dashboard sans reprogrammer aucune carte.


## 2. Prérequis

Avant de reproduire ce projet, il faut avoir installé :

| Outil | Tutoriel |
|---|---|
| Carte ESP32 dans l'Arduino IDE | [Installing the ESP32 Board in Arduino IDE (Random Nerd Tutorials)](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/) |
| Broker MQTT Mosquitto sur Raspberry Pi | [Install Mosquitto Broker on Raspberry Pi (Random Nerd Tutorials)](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/) |
| Node-RED sur Raspberry Pi | [Running Node-RED on a Raspberry Pi (nodered.org)](https://nodered.org/docs/getting-started/raspberrypi) |
| Dashboard Node-RED | [node-red-dashboard](https://flows.nodered.org/node/node-red-dashboard) (Menu ☰ → Gérer la palette → Installer) |
| Exemple ESP32 + MQTT | [ESP32 MQTT Publish Subscribe (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/) |
| Base du TP | [AlCoISIS/TpMqttNodeRed (wiki du cours)](https://github.com/AlCoISIS/TpMqttNodeRed/wiki) |

**Bibliothèques Arduino** (Croquis → Inclure une bibliothèque → Gérer les bibliothèques) :
- **PubSubClient** (Nick O'Leary) : client MQTT
- **DFRobot_BloodOxygen_S** (DFRobot) : capteur SEN0518
