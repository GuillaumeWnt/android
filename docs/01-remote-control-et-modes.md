# 1. Remote Control & Modes d'exécution

## Pilotage à distance depuis le téléphone (Remote Control)
L'application mobile Antigravity sert d'**interface de contrôle à distance** vers l'agent qui tourne sur le PC Windows (`PC_GuillaumeWnt`) :
- Depuis le téléphone, il est possible d'envoyer des instructions, de recevoir les réponses et de **joindre des images ou fichiers** directement dans la conversation.
- En revanche, l'application mobile **n'expose pas directement** le système de fichiers du téléphone à l'agent : c'est pour cela qu'un pont réseau local (**Termux + SSH** ou **ADB**) a été mis en place.

---

## Mode « Sur mon ordi » vs Mode « En ligne »

| Critère | Mode « Sur mon ordi » | Mode « En ligne » (Cloud) |
| :--- | :--- | :--- |
| **Où tourne l'agent ?** | Sur le PC Windows (`PC_GuillaumeWnt`) | Sur les serveurs cloud |
| **PC éteint ?** | ❌ Ne répond plus | ✅ Fonctionne même PC éteint |
| **Accès disques locaux & réseau privé** | ✅ Accès complet (`C:\Users\guill`, Wi-Fi, SSH, ADB) | ❌ Aucun accès au PC ni au réseau local |
| **Cas d'usage principal** | Travail local, tri de fichiers, ADB, scripts | Dépôts GitHub connectés, questions générales, analyse de fichiers envoyés dans le chat |

---

## Veille, arrêt du PC et comportement
- **Veille connectée (Modern Standby) :** le PC peut rester joignable ou se réveiller brièvement pour traiter une commande.
- **Arrêt complet ou veille prolongée (hibernation) :** l'agent local ne peut plus répondre tant que le PC n'est pas rallumé.
