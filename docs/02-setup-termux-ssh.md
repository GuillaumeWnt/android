# 2. Configuration Termux & SSH (Accès fichiers)

## Pourquoi Termux + SSH ?
Pour trier et manipuler les fichiers du téléphone (`Download`, `DCIM`, `Documents`) depuis le PC **sans tout déplacer dans Google Drive** et **sans activer le mode développeur**, Termux + OpenSSH est la solution la plus légère, rapide et économique.

---

## Étapes d'installation retenues

1. **Source d'installation :** **F-Droid** (`com.termux`, *Terminal emulator with packages* par Fredrik Fornwall) — et non le Play Store (obsolète), ni *TermuC* / *Termux Hub*.
   - *Note :* l'avertissement Android « conçue pour une ancienne version d'Android » est normal (Termux cible l'API 28 pour pouvoir exécuter des binaires Linux).
2. **Mise à jour des paquets :**
   ```bash
   pkg update && pkg upgrade -y
   ```
   Lors de la question sur `/data/data/com.termux/files/usr/etc/apt/sources.list`, le choix **`Y`** (miroir **Cloudflare** `packages-cf.termux.dev`) a été retenu pour de meilleurs débits et une meilleure stabilité qu'un miroir universitaire distant.
3. **Accès au stockage Android :**
   ```bash
   termux-setup-storage
   ```
   - Crée des raccourcis (liens symboliques) dans `~/storage/shared` vers `/storage/emulated/0`.
   - **Sans danger pour les données :** ne supprime aucun fichier existant sur le téléphone.
4. **Installation et démarrage d'OpenSSH :**
   ```bash
   pkg install openssh -y
   passwd
   sshd
   ```
   - Utilisateur détecté (`whoami`) : `u0_a176`
   - Port d'écoute par défaut : `8022`
   - IP Wi-Fi (`ifconfig` → `wlan0`) : `192.168.1.10`

---

## Authentification par clé SSH (sans mot de passe)
Pour éviter de saisir un mot de passe à chaque commande depuis le PC, la clé publique du PC (`C:\Users\guill\.ssh\id_ed25519.pub`) a été ajoutée dans `~/.ssh/authorized_keys` sur le téléphone :

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIEzTtw7bMT13HPIFwE4YcHNW0afGQi6TeG10ZYpERnU6 guillaume.winant@gmail.com" >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
```

### Vérification effectuée
```powershell
ssh -p 8022 -o BatchMode=yes u0_a176@192.168.1.10 "ls -lht ~/storage/shared/Download/ | head -n 16"
```
Accès validé en lecture/écriture sur `/storage/emulated/0`.
