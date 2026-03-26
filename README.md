# 🌱 Water-System

Système de surveillance intelligente pour plantes

---

## 🎯 À quoi ça sert

Water-System permet de surveiller automatiquement vos plantes et d’agir en fonction de leur état :

* 💧 **Humidité** : active un moteur ou une pompe si le sol est trop sec
* ☀️ **Lumière** : détecte le jour et la nuit (LED indicateur)
* 📏 **Distance** : capteur ultrasonique + alarme (buzzer) si un objet est trop proche
* 📱 **Bluetooth HC-05** : contrôle complet à distance via une application mobile

---

## 🌍 Utilisations

* 🌿 Serre intelligente (arrosage automatique)
* 🏠 Plantes d’intérieur (gestion jour/nuit)
* ✈️ Contrôle à distance (vacances)
* 🎓 Projet éducatif (électronique + Arduino)

---

## 🛠️ Matériel requis

* Arduino (UNO / Nano / Mega)
* Capteur humidité du sol → **A0**
* Capteur lumière (LDR) → **A2**
* Capteur ultrasonique Grove → **A3**
* Moteur / pompe + transistor → **Pin 9**
* 2 LEDs (moteur ON/OFF) → **Pins 3 et 4**
* Buzzer → **Pin 13**
* LED jour/nuit → **Pin 6**
* Module Bluetooth HC-05 → **Serial1**

---

## 📚 Bibliothèques Arduino

❌ Aucune bibliothèque externe requise

Code 100% Arduino natif :

* `tone()`
* `pulseIn()`
* `Serial` / `Serial1`

---

## 🔌 Drivers (optionnel)

Si ton Arduino n’est pas reconnu :

* CH340 / CH341 → WCH drivers (CH341SER)
* CP2102 → https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers

---

## 🚀 Installation

1. Connecter tous les composants selon le schéma
2. Télécharger le fichier **SmartPlantGuardian.ino**
3. Upload sur Arduino
4. Ouvrir le Serial Monitor (**9600 bauds**)

---

## 📱 Commandes Bluetooth (HC-05)

### 💧 MOTEUR

* `'1'` → ON
* `'2'` → OFF
* `'3'` → AUTO (selon humidité)

### ☀️ LUMIÈRE

* `'4'` → ON
* `'5'` → OFF
* `'6'` → AUTO (selon LDR)

### 🔊 BUZZER

* `'7'` → ON continu
* `'8'` → OFF
* `'9'` → AUTO (selon distance)

---

## 📡 Données envoyées

Format envoyé via Bluetooth :

```
H:350 L:620 D:25cm
```

* H → Humidité
* L → Lumière
* D → Distance

---

## 🧠 Logique automatique

* 💧 Humidité < 200 → Moteur ON (arrosage)
* ☀️ Lumière > 600 → LED "Jour" ON
* 📏 Distance < 50 cm → Buzzer aléatoire (détection)

---

## ⚙️ Seuils réglables

```cpp
int humidityThresholdLow = 200;   // Sol sec
int humidityThresholdHigh = 400;  // Sol humide
int lightThreshold = 600;         // Lumière jour
```

---

## 📊 Sortie Serial (debug)

```
Humidity: 180
Distance: 42.3 cm
Light: 750
Received command: 1
```

---

## ⚠️ Conseils

* Calibrer les seuils selon vos capteurs
* Utiliser une alimentation externe pour le moteur
* Utiliser une application Bluetooth série (ex: Serial Bluetooth Terminal)

---

## ✨ Améliorations possibles

* 📺 Écran LCD (affichage des valeurs)
* 🌐 ESP32 (WiFi + notifications)
* ⚡ Relais (pompe plus puissante)
* ⏰ RTC (arrosage programmé)

---
