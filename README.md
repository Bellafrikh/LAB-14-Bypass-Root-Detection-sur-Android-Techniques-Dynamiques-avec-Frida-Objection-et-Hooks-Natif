# LAB-14-Bypass-Root-Detection-sur-Android-Techniques-Dynamiques-avec-Frida-Objection-et-Hooks-Natif
**Auteur :** Zaynab Bellafrikh (4IIR-G2)  
**Institution :** EMSI - École Marocaine des Sciences de l'Ingénieur  

> **Objectif :** Contourner la détection de root sur des applications Android en utilisant des outils d'instrumentation dynamique (Frida, Objection, Medusa) sans modifier l'APK.

---

## Table des matières

1. [Étape 1 — Préparer l'environnement](#étape-1--préparer-lenvironnement)
2. [Étape 2 — Démarrer frida-server sur l'appareil](#étape-2--démarrer-frida-server-sur-lappareil)
3. [Étape 3 — Frida : comprendre en 10 minutes](#étape-3--frida--comprendre-en-10-minutes)
4. [Étape 4 — Bypass Root Detection avec Frida](#étape-4--bypass-root-detection-avec-frida)
5. [Étape 5 — Objection](#étape-5--objection)
6. [Étape 6 — Medusa](#étape-6--medusa)
7. [Étape 7 — Quand préférer Magisk](#étape-7--quand-préférer-magisk)

---

## Étape 1 — Préparer l'environnement

### 1.1. Installer Python et les outils Frida côté PC

```bash
# Vérifier Python et pip
python --version
pip --version

# Installer Frida client + CLI
pip install --upgrade frida frida-tools

# Vérifier l'installation
frida --version
python -c "import frida; print(frida.__version__)"
```

> **Conseils Windows (PowerShell) :**
> - Si `frida` n'est pas reconnu, ajoutez le dossier `Scripts` de Python au PATH :
>   `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`
> - Pour être sûr d'utiliser le bon Python : `python -m pip install --upgrade frida frida-tools`

<img width="1478" height="600" alt="image" src="https://github.com/user-attachments/assets/69bb2dcf-f2c6-4ade-822a-bfc57aff4036" />

> *Frida 17.9.6 installé avec succès côté PC*

---

### 1.2. Installer ADB (Android Platform Tools)

- Téléchargez : https://developer.android.com/tools/releases/platform-tools
- Ouvrez un terminal dans le dossier `platform-tools` (ou ajoutez-le au PATH).
- Branchez le téléphone en USB, activez le **Débogage USB** et validez l'empreinte.

```bash
adb version
adb devices
```

<img width="997" height="242" alt="image" src="https://github.com/user-attachments/assets/b3ee8a8c-4f67-41e9-9a7b-4310366b24e4" />

> *ADB version 1.0.41 — émulateur-5554 détecté et connecté*

#### Activer le Débogage USB

1. **Paramètres** > **À propos du téléphone** > tapez **7×** sur "Numéro de build"
2. **Paramètres** > **Système** > **Options développeur** > activez **"Débogage USB"**
3. Rebranchez le câble et acceptez la boîte de dialogue "Autoriser le débogage USB"

> **Drivers Windows :** Installez le driver OEM (Samsung/Google/OnePlus/Xiaomi) ou le Google USB Driver via l'Android SDK Manager si l'appareil n'apparaît pas.

---

## Étape 2 — Démarrer frida-server sur l'appareil

### 2.1. Trouver l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
```

| Valeur | Architecture |
|--------|-------------|
| `arm64-v8a` | Téléphones récents (64-bit) |
| `armeabi-v7a` | Anciens appareils (32-bit) |
| `x86_64` | Émulateurs Android |
| `x86` | Émulateurs Android (32-bit) |

---

### 2.2. Télécharger frida-server

- Allez sur : https://github.com/frida/frida/releases
- Téléchargez `frida-server-<version>-android-<arch>.xz`

> **La version de `frida-server` doit correspondre exactement à `frida --version` côté PC.**

**Décompression :**
```bash
# Windows : utilisez 7-Zip (clic droit > Extraire ici)
# macOS/Linux :
tar xf frida-server-*.xz
```

---

### 2.3. Pousser et lancer frida-server

<img width="1386" height="237" alt="image" src="https://github.com/user-attachments/assets/23673fa2-90ef-425d-aaf2-ec078d2d02b5" />

> *frida-server-17.9.1-android-x86 poussé dans /data/local/tmp/ et rendu exécutable*

```bash
# Pousser le binaire sur l'appareil
adb push frida-server /data/local/tmp/frida-server

# Rendre exécutable
adb shell chmod 755 /data/local/tmp/frida-server

# Lancer frida-server (laisser tourner)
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"

# En arrière-plan (optionnel)
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"

# Forwarding de ports si nécessaire
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

**Validation côté PC :**
```bash
frida-ps -Uai
```

<img width="736" height="612" alt="image" src="https://github.com/user-attachments/assets/339e9873-9d90-4ff1-b1b1-89fa939aaa28" />

> *Liste des processus et applications détectés sur l'émulateur — frida-server fonctionne correctement*

---

## Étape 3 — Frida : comprendre en 10 minutes

### Commandes essentielles

| Flag | Description |
|------|-------------|
| `-U` | Cible un appareil USB/émulateur |
| `-f <package>` | **Spawn** : démarre l'app et injecte au démarrage |
| `-n <ProcessName>` | **Attach** : s'attache à un processus déjà lancé |
| `-l <script.js>` | Script Frida à injecter |
| `--no-pause` | Ne pas mettre en pause après le spawn |

### Test minimal — hello.js

<img width="562" height="133" alt="image" src="https://github.com/user-attachments/assets/7e39fba8-d921-4abb-ae8f-0cb1aa5981ed" />

> *Script hello.js dans VS Code — vérifie que Java.perform fonctionne*

```javascript
Java.perform(function () {
  console.log("[+] Script injecté: Java.perform OK");
});
```

**Lancer l'injection :**
```bash
frida -U -f <package> -l hello.js --no-pause
```

<img width="1067" height="341" alt="image" src="https://github.com/user-attachments/assets/0cdc307b-6bed-49f7-9598-360e6d5c3ba4" />

> *Frida 17.9.6 connecté à l'émulateur 5554 — script injecté avec succès dans com.pwnsec.firestorm*

> **Astuce timing :** Si l'app crashe en `-f`, ouvrez l'app d'abord, puis utilisez `-n` :
> ```bash
> frida -U -n "NomDuProcessus" -l hello.js
> ```

---

## Étape 4 — Bypass Root Detection avec Frida

### Mécanismes de détection courants (Java)

| Méthode | Description |
|---------|-------------|
| `android.os.Build.TAGS` | Cherche `test-keys` |
| `java.io.File.exists()` | Vérifie la présence de `su`, `busybox` |
| `Runtime.getRuntime().exec(...)` | Tente d'exécuter `su` / `which su` |
| `RootBeer.isRooted()` | Bibliothèque tierce de détection |

### Script bypass_root_basic.js

<img width="1422" height="926" alt="image" src="https://github.com/user-attachments/assets/5c59b0e3-ee6b-498b-b9e5-bc6b5fdef63b" />

> *Script complet de bypass root avec hooks sur Build.TAGS, RootBeer, File.exists() et Runtime.exec()*

```javascript
// Hooks simples pour neutraliser des checks Java basiques
const suspiciousPaths = [
  "/system/bin/su", "/system/xbin/su", "/sbin/su", "/system/su",
  "/system/app/Superuser.apk", "/system/app/SuperSU.apk",
  "/system/bin/busybox", "/system/xbin/busybox"
];

function lc(s){ try { return (""+s).toLowerCase(); } catch(_) { return ""; } }

Java.perform(function () {

  // 1) Build.TAGS → retour propre
  try {
    const Build = Java.use('android.os.Build');
    Object.defineProperty(Build, 'TAGS', { get: function() { return 'release-keys'; } });
    console.log('[+] Build.TAGS -> release-keys');
  } catch (e) { console.log('[-] Build.TAGS hook failed:', e); }

  // 2) RootBeer (si présent)
  try {
    const RB = Java.use('com.scottyab.rootbeer.RootBeer');
    RB.isRooted.implementation = function(){ console.log('[+] RootBeer.isRooted -> false'); return false; };
    if (RB.isRootedWithBusyBoxCheck)
      RB.isRootedWithBusyBoxCheck.implementation = function(){ return false; };
  } catch(e) { console.log('[*] RootBeer non présent'); }

  // 3) File.exists() → dire "non" pour chemins suspects
  try {
    const File = Java.use('java.io.File');
    File.exists.implementation = function () {
      const p = this.getAbsolutePath();
      if (suspiciousPaths.indexOf(p) !== -1) {
        console.log('[+] File.exists bypass:', p);
        return false;
      }
      return this.exists.call(this);
    };
  } catch (e) { console.log('[-] File.exists hook failed:', e); }

  // 4) Runtime.exec → bloquer su/which/busybox
  try {
    const Runtime = Java.use('java.lang.Runtime');
    const JString = Java.use('java.lang.String');
    const StringArray = Java.use('[Ljava.lang.String;');

    function suspicious(cmd){
      const s = lc(Array.isArray(cmd)? cmd.join(' ') : cmd);
      return s.startsWith('su') || s.includes(' which su') || s.includes(' busybox') || s.includes(' su ');
    }

    Runtime.exec.overload('java.lang.String').implementation = function (cmd) {
      if (suspicious(cmd)) { console.log('[+] Blocked Runtime.exec:', cmd); return this.exec(JString.$new('echo')); }
      return this.exec(cmd);
    };
    Runtime.exec.overload('[Ljava.lang.String;').implementation = function (arr) {
      const js = arr? Array.from(arr) : [];
      if (suspicious(js)) {
        console.log('[+] Blocked Runtime.exec:', js.join(' '));
        const repl = StringArray.$new(1); repl[0] = JString.$new('echo');
        return this.exec(repl);
      }
      return this.exec(arr);
    };
    console.log('[+] Runtime.exec hooks installés');
  } catch (e) { console.log('[-] Runtime.exec hooks failed:', e); }

  console.log('[+] Bypass Java installé');
});
```

### Exécution

```bash
frida -U -f com.pwnsec.firestorm -l bypass_root_basic.js --no-pause
```

<img width="1076" height="397" alt="image" src="https://github.com/user-attachments/assets/c6bfe3c4-d119-45db-a9c8-57b0a0dd1179" />

> *Bypass actif : Build.TAGS → release-keys | RootBeer absent | Runtime.exec hooks installés | Bypass Java installé*

✅ L'application ne détecte plus le root pour les checks purement Java.

---

## Étape 5 — Objection

Objection est une surcouche à Frida avec des commandes prêtes à l'emploi — aucun script à écrire.

### 5.1. Installation

```bash
# Méthode recommandée (isolation via pipx)
pip install --user pipx
pipx ensurepath
pipx install objection

# Ou directement
pip install --upgrade objection
```

<img width="591" height="78" alt="image" src="https://github.com/user-attachments/assets/2dc08567-f8a1-4b6d-a8d2-3767d839acef" />

> *Objection version 1.12.4 installé correctement*

---

### 5.2. Désactiver la détection root

>  Assurez-vous que `frida-server` est démarré (Étape 2) avant de continuer.

```bash
# Spawn de l'app avec root disable au démarrage
objection -g com.pwnsec.firestorm explore --startup-command "android root disable"

# Ou s'attacher sur une app déjà ouverte
objection -g com.pwnsec.firestorm explore
# Puis dans l'invite Objection :
android root disable
```

<img width="1385" height="401" alt="image" src="https://github.com/user-attachments/assets/e47d5c25-d495-43d8-a4fa-09bda5dda7e6" />

> *Objection 1.12.4 connecté à com.pwnsec.firestorm sur Android 11 — job root-detection-disable enregistré (516213)*

### Ce que fait `android root disable`

| Action | Détail |
|--------|--------|
| `Build.TAGS` | Forcé à une valeur non suspecte |
| `File.exists()` | Retourne `false` pour `su` / `busybox` |
| `Runtime.exec()` | Bloque `su`, `which su`, `busybox` |
| Libs tierces | Patch de RootBeer et autres quand supportées |

> **Note :** Si l'app utilise du code natif agressif, combinez avec les hooks Frida natifs (Étape 4).

---

## Étape 6 — Medusa

Medusa est un framework modulaire qui automatise les techniques d'analyse dynamique Android.

### Installation

```bash
# Cloner le dépôt
git clone <URL_Medusa>
cd medusa
pip install -r requirements.txt

# Aide
python medusa.py --help
```

<img width="1450" height="465" alt="image" src="https://github.com/user-attachments/assets/f9a81b94-278f-41d0-a89f-ea0ed8e1131a" />

> *Medusa — 124 modules disponibles, framework extensible pour l'analyse dynamique Android*

### Exécution avec root bypass

```bash
python medusa.py -p com.pwnsec.firestorm
```

<img width="920" height="697" alt="image" src="https://github.com/user-attachments/assets/b949ec53-e3cd-4b72-acf0-0ed55e9fd367" />

> *Medusa connecté à l'émulateur-5554 — propriétés du device affichées, 3rd party apps listées*

**Dans l'invite interactive :**
```
(emulator-5554) medusa> use helpers/root_bypass
```

---

## Étape 7 — Quand préférer Magisk

| Outil | Usage |
|-------|-------|
| **Frida / Objection / Medusa** | Contournement à l'exécution (in-app, par session) |
| **Magisk** | Masquage au niveau système (global, persistant) |

### Choisissez Magisk si :

- L'app détecte le root via **Google Play Integrity / SafetyNet**
- Elle vérifie des **propriétés système profondes**
- Vous voulez un masquage **global** (plusieurs apps) sans injecter à chaque démarrage

### Étapes résumées

1. Rooter avec Magisk (boot image patchée)
2. Activer **Zygisk**
3. Configurer la **DenyList** (inclure l'app cible + Play Services/Play Store)
4. Modules recommandés :
   - `Play Integrity Fix`
   - `MagiskHide Props Config`
   - `Shamiko` (Zygisk)
5. Nettoyer les données Play Store/Services, redémarrer, tester

>  **Limite :** `Strong Integrity` (attestation matérielle) est généralement **non contournable** sans vulnérabilité hardware spécifique.

---


*LAB réalisé dans un cadre pédagogique — à des fins d'analyse de sécurité mobile uniquement.*
