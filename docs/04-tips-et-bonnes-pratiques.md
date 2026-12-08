# 4. Tips, Astuces & Bonnes Pratiques

## 1. Garder le serveur ADB actif (`start-server` / `kill-server`)
Les commandes lancées par l'agent ferment leurs processus enfants en se terminant, ce qui coupe le daemon `adb` entre deux tours.
- **Astuce :** lancer une fois dans un terminal PowerShell classique sur le PC :
  ```powershell
  adb start-server
  ```
  Le serveur reste actif en arrière-plan et la connexion sans fil ne se perd plus.
- **Pour l'arrêter proprement en fin de session :**
  ```powershell
  adb kill-server
  ```

---

## 2. Wi-Fi (`wlan0`) vs Données mobiles (`rmnet0`)
- L'IP locale `192.168.1.10` n'est joignable que lorsque le téléphone est sur le **même réseau Wi-Fi** que le PC (`wlan0`).
- Si le téléphone bascule en 4G/5G (`rmnet0`, ex. `10.207.x.x`), le PC ne peut plus le joindre directement (sauf via un VPN privé comme **Tailscale**).

---

## 3. Arrière-plan vs Premier plan
- **En arrière-plan total (invisible à l'écran) :** tout ce qui passe par **Termux + SSH** ou `adb shell` (tri de fichiers, scripts, infos système).
- **Au premier plan obligatoire :** le pilotage d'applications tierces (clics dans Messenger, etc.).

---

## 4. Limites de sécurité Android
- Les écrans protégés par `FLAG_SECURE` (banques, mots de passe) apparaissent **noirs** et bloquent les captures/saisies.
- La biométrie (empreinte/visage) ne peut pas être validée à distance.

---

## 5. Coût en tokens
- **Termux + SSH (fichiers/scripts) :** très économique.
- **Pilotage UI ADB (`uiautomator dump` + clics) :** beaucoup plus gourmand en tokens à cause de la lecture répétée de l'arbre d'interface.
