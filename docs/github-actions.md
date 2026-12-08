# Guide complet : GitHub Actions

## 1. Qu'est-ce que GitHub Actions ?

**GitHub Actions** est la plateforme d'intégration et de déploiement continus (**CI/CD**) intégrée à GitHub. Elle permet d'exécuter automatiquement des tâches sur des serveurs cloud (Linux, macOS, Windows) dès qu'un événement survient sur votre dépôt.

---

## 2. Les concepts clés

| Concept | Rôle | Exemple dans notre projet |
| :--- | :--- | :--- |
| **Workflow** | Fichier YAML dans `.github/workflows/` décrivant l'automatisation | `.github/workflows/build.yml` |
| **Event (`on:`)** | Événement qui déclenche le workflow | `push` sur `main`, `pull_request`, `workflow_dispatch` (manuel) |
| **Job** | Ensemble d'étapes exécutées sur une même machine | `build-android`, `build-ios` |
| **Runner (`runs-on:`)** | Machine virtuelle cloud qui exécute le job | `ubuntu-latest` (Linux), `macos-latest` (Mac) |
| **Step** | Commande shell (`run:`) ou action réutilisable (`uses:`) | `flutter build apk --release` |
| **Artifact** | Fichier produit par un job et conservé pour téléchargement | `app-release.apk`, `Runner-unsigned.ipa` |

---

## 3. Comment fonctionne notre workflow `build.yml` ?

```mermaid
flowchart LR
    A[git push sur main] --> B[build-android sur ubuntu-latest]
    A --> C[build-ios sur macos-latest]
    B --> D[Artifact: app-release-apk]
    C --> E[Artifact: app-ios-unsigned-ipa]
```

Les deux jobs s'exécutent **en parallèle** :
1. **`build-android`** : installe Java 17 + Flutter, télécharge les dépendances (`flutter pub get`), compile `app-release.apk`, puis le publie dans les **Artifacts**.
2. **`build-ios`** : sur une machine macOS, installe Flutter, compile `Runner.app` avec `--no-codesign`, l'empaquette dans `Runner-unsigned.ipa`, puis le publie dans les **Artifacts**.

---

## 4. Tout ce que GitHub Actions permet de faire

- **Tests automatiques :** lancer `flutter test`, `pytest`, `jest`, linters et vérifications de formatage à chaque Pull Request.
- **Compilation multiplateforme :** compiler pour Linux, Windows et macOS/iOS sans posséder toutes les machines.
- **Déploiement continu (CD) :** publier automatiquement sur Google Play, App Store / TestFlight, GitHub Releases, Firebase, Vercel, etc.
- **Tâches planifiées (`schedule:`) :** exécuter des scripts via `cron` (sauvegardes, rapports, mises à jour).
- **Sécurité :** stocker des clés API ou certificats chiffrés dans **Settings > Secrets and variables > Actions** (`${{ secrets.MON_SECRET }}`).
