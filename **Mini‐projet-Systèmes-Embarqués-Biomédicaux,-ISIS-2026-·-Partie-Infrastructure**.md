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

