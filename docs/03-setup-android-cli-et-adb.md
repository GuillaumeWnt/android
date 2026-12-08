# 3. Configuration Android CLI & ADB sans fil

## Rôle d'Android CLI vs Termux
- **Termux + SSH :** accès direct aux fichiers et exécution de scripts Linux sur le téléphone.
- **Android CLI + ADB :** développement d'applications Android, gestion d'émulateurs (AVD), inspection/pilotage d'interface et débogage. Android CLI s'installe **uniquement sur le PC**.

---

## Installation sur le PC Windows

1. **Installation d'Android CLI :**
   La commande d'origine utilisait `%TEMP%` (syntaxe CMD). En **PowerShell**, il faut utiliser `$env:TEMP` :
   ```powershell
   curl.exe -fsSL https://dl.google.com/android/cli/latest/windows_x86_64/install.cmd -o "$env:TEMP\i.cmd"; & "$env:TEMP\i.cmd"
   ```
   Puis rouvrir le terminal pour recharger le `PATH`.

2. **Initialisation (`android init`) :**
   Décompresse l'outil dans `C:\Users\guill\AppData\AndroidCLI\android.exe` et installe la skill `android-cli` dans :
   - `C:\Users\guill\.gemini\config\skills\android-cli`
   - `C:\Users\guill\.gemini\antigravity\skills\android-cli`
   - `C:\Users\guill\.gemini\antigravity-cli\skills\android-cli`
   - ainsi que `.cline`, `.gemini`, `.copilot`.

3. **Installation d'ADB (Platform-Tools) :**
   ```powershell
   winget install Google.PlatformTools
   ```

---

## Configuration sur le téléphone Android
1. **Activer les Options pour les développeurs :** *Paramètres → À propos du téléphone → (Informations sur le logiciel) → appuyer 7 fois sur Numéro de build*.
2. **Activer :**
   - **Débogage USB**
   - **Débogage sans fil**
   - *(Optionnel recommandé pour le pilotage à distance)* **Désactiver l'expiration de l'autorisation ADB** pour éviter la révocation automatique après 7 jours.

---

## Association & Démonstration réalisée
- Association sans fil via `adb pair 192.168.1.10:<port> <code_6_chiffres>` → appareil détecté : `adb-RFCWA1LWPXW-ymvpEO._adb-tls-connect._tcp` (**SM-A346B**, Android 16, `1080x2340`).
- **Séquence automatisée validée :**
  1. Retour à l'accueil (`input keyevent 3`)
  2. Ouverture puis fermeture du volet de notifications (`cmd statusbar expand-notifications` / `collapse`)
  3. Ouverture de Messenger (`monkey -p com.facebook.orca ...`)
  4. Recherche de *Guillaume Winant* et envoi du message de test `Test Antigravity ADB`.
