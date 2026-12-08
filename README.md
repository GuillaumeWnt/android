# Android Workspace — Pont PC, Téléphone & Antigravity

Ce projet centralise la configuration, les guides et l'environnement de travail pour :
1. **Développer des applications mobiles Android** (via `android` CLI et `adb`).
2. **Piloter et manipuler le téléphone à distance** depuis le PC et **Antigravity** (tri de fichiers via Termux + SSH, automatisation et inspection UI via ADB sans fil).

---

## Architecture mise en place

- **PC hôte (Windows) :** `PC_GuillaumeWnt` (`C:\Users\guill`)
  - **Antigravity** (agent principal + plugin `android-cli`)
  - **Android CLI :** `C:\Users\guill\AppData\AndroidCLI\android.exe`
  - **ADB (Platform-Tools) :** installé via `winget install Google.PlatformTools`
  - **Clé SSH :** `C:\Users\guill\.ssh\id_ed25519.pub`
- **Téléphone Android :** Samsung Galaxy A34 5G (`SM-A346B`, Android 16)
  - **Termux + OpenSSH :** utilisateur `u0_a176`, port `8022`, IP Wi-Fi `192.168.1.10`, stockage partagé dans `~/storage/shared` (`/storage/emulated/0`)
  - **ADB sans fil :** associé via débogage sans fil (`adb-RFCWA1LWPXW-ymvpEO._adb-tls-connect._tcp`)

---

## Documentation détaillée

1. [Remote Control & Modes d'exécution](docs/01-remote-control-et-modes.md) — Pilotage d'Antigravity depuis le téléphone, mode *Sur mon ordi* vs *En ligne*, veille/arrêt et envoi de fichiers.
2. [Configuration Termux & SSH (Accès fichiers)](docs/02-setup-termux-ssh.md) — Installation F-Droid, miroir Cloudflare, `termux-setup-storage`, clé SSH et accès aux dossiers Android.
3. [Configuration Android CLI & ADB sans fil](docs/03-setup-android-cli-et-adb.md) — Installation `android` CLI, `android init`, `winget`, débogage USB/sans fil et démonstration complète.
4. [Tips, Astuces & Bonnes Pratiques](docs/04-tips-et-bonnes-pratiques.md) — Garder `adb` actif (`start-server` / `kill-server`), Wi-Fi vs 4G, limites Android et coût en tokens.

---

## Démarrage rapide

```powershell
# 1. Garder le serveur ADB actif en arrière-plan (dans un terminal PowerShell dédié)
adb start-server

# 2. Tester l'accès SSH aux fichiers du téléphone (Wi-Fi requis)
ssh -p 8022 u0_a176@192.168.1.10 "ls -la ~/storage/shared/Download"

# 3. Arrêter le serveur ADB en fin de session
adb kill-server
```
