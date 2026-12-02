# Guide de travail pour la binôme (Étudiant B) — SpamGuard

Bienvenue sur le dépôt **SpamGuard** ! Ce guide résume tout ce que tu dois faire étape par étape pour configurer ton environnement et réaliser ta partie du TP en parallèle sans conflit bloquant.

---

## 1. Répartition des rôles

| Étape | Branche | Qui | Contenu |
|---|---|---|---|
| 0 | `main`, `develop` | Étudiant A | Structure du dépôt, dataset, `.venv`, squelette Android *(fait)* |
| 1 | `feature/ml-training` | Étudiant A | Entraînement et évaluation du modèle ML |
| 2 | `feature/api` | Étudiant A | API FastAPI (`/api/sante`, `/api/modele`, `/api/analyser`) |
| **3** | `feature/android-network` | **Toi (Étudiant B)** | Dépendances Retrofit/Gson, modèles, Repository, ViewModel |
| **4** | `feature/android-analyse` | **Toi (Étudiant B)** | Thème Material 3, écran principal d'analyse |
| 5 | `feature/android-historique` | Étudiant A | Écran historique (`RecyclerView`) |
| **6** | `feature/android-modele` | **Toi (Étudiant B)** | Écran « À propos du modèle » + résolution de conflits |
| **7** | `develop → main` | **Les deux** | Release `v1.0`, `README.md`, `REPONSES.md`, 4 captures |

> **Important** : tu peux démarrer l'**Étape 3** tout de suite en parallèle des étapes 1 et 2, en te basant sur le contrat d'API ci-dessous !

---

## 2. Mise en place sur ton PC (Étape 0.7 — à faire une seule fois)

### A. Configurer Git
```bash
git config --global user.name "Ton Prénom Nom"
git config --global user.email "ton-email@utilise-sur-github.com"
```

### B. Cloner le dépôt et vérifier la branche
```bash
git clone https://github.com/Nguegni/Sheitan_Vero.git SpamGuard
cd SpamGuard
git branch
```
Tu dois voir `* develop`. Si ce n'est pas le cas :
```bash
git checkout develop
```

### C. Créer ton environnement virtuel Python (pour lancer l'API lors des tests)
Le dossier `.venv/` est ignoré par Git : chacune a le sien.

**Sous Windows (PowerShell) :**
```powershell
python -m venv .venv
.venv\Scripts\activate
```
*(Si PowerShell bloque les scripts : exécute une seule fois `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`, réponds `O`, puis relance `.venv\Scripts\activate` — ou utilise `cmd` avec `.venv\Scripts\activate.bat`.)*

**Sous Linux / macOS :**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Installer et vérifier les bibliothèques :**
```bash
pip install -r requirements.txt
python -c "import sklearn, fastapi, pandas; print('OK')"
```
Si `OK` s'affiche, c'est bon ! *(Pense à réactiver `.venv` à chaque nouveau terminal.)*

### D. Ouvrir le projet Android
1. Ouvre **Android Studio** → **Open** → sélectionne le sous-dossier **`SpamGuard/android`** (pas la racine `SpamGuard/`).
2. Laisse Gradle se synchroniser (Android Studio créera automatiquement `android/local.properties`).
3. Note : le projet utilise `build.gradle` en Groovy (et non `.kts`). Pour ajouter une dépendance, utilise la syntaxe Groovy, par exemple :
   `implementation 'androidx.recyclerview:recyclerview:1.4.0'`

---

## 3. Contrat d'API à respecter (pour ton code Android)

- **URL de base sur émulateur Android** : `http://10.0.2.2:8000/` *(ou `http://<IP_DU_PC>:8000/` sur téléphone réel sur le même Wi-Fi)*.
- `GET /api/sante` → `200` `{"statut": "ok"}`
- `GET /api/modele` → `200` JSON :
  ```json
  {
    "algorithme": "Régression logistique",
    "exactitude": 0.98,
    "precision_spam": 0.97,
    "rappel_spam": 0.90,
    "f1_spam": 0.93,
    "nb_entrainement": 4459,
    "nb_test": 1115,
    "date_entrainement": "2026-11-12 10:30"
  }
  ```
- `POST /api/analyser` avec `{"texte": "..."}` (1 à 1000 caractères) :
  - `200` : `{"spam": true, "label": "spam", "probabilite_spam": 0.97}`
  - `422` : `{"status": 422, "message": "Le texte doit contenir entre 1 et 1000 caractères."}`

---

## 4. Tes étapes pas à pas

### Relecture des Pull Requests de l'Étudiant A (Étapes 1 & 2)
1. **Étape 1 (`feature/ml-training → develop`)** : relis la PR sur GitHub et valide-la.
2. **Étape 2 (`feature/api → develop`)** : récupère la branche, lance l'API sur ton PC pour vérifier :
   ```bash
   cd api
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```
   Ouvre `http://localhost:8000/docs` et vérifie les tests **3** (message spam → `200`, `spam: true`) et **5** (texte vide `" "` → `422 + message`), puis merge la PR.
3. ⚠️ À partir de là, garde **`uvicorn`** démarré pendant tous tes tests Android !

---

### Étape 3 — Couche réseau, Repository & ViewModel (`feature/android-network`)
```bash
git checkout develop && git pull
git checkout -b feature/android-network
```
À faire (Partie 2 du sujet, section 3) :
1. Ajouter dans `android/app/build.gradle` (et/ou `android/gradle/libs.versions.toml`) : `recyclerview`, `lifecycle-viewmodel`, `lifecycle-livedata`, `retrofit`, `converter-gson`, `gson`.
2. Créer `res/xml/network_security_config.xml` et ajouter `<uses-permission android:name="android.permission.INTERNET" />` + `android:networkSecurityConfig="@xml/network_security_config"` dans `AndroidManifest.xml`.
3. Implémenter :
   - `model/` : `RequeteAnalyse`, `ReponseAnalyse`, `InfosModele`, `Analyse`
   - `network/` : `ApiService`, `RetrofitClient`
   - `data/` : `Resultat`, `Rappel`, `AnalyseRepository`
   - `viewmodel/` : `AnalyseViewModel`
4. Tester temporairement dans `MainActivity.onCreate()` via Logcat (API démarrée → `SUCCES`, API arrêtée → `ERREUR`), puis **supprimer les lignes de test** avant de commit :
```bash
git add .
git commit -m "feat(android): Retrofit, AnalyseRepository avec historique, AnalyseViewModel"
git push -u origin feature/android-network
```
Ouvre la Pull Request `feature/android-network → develop` sur GitHub (relue par A).

---

### Étape 4 — Écran d'analyse (`feature/android-analyse`)
*(Une fois l'étape 3 mergée dans `develop`)*
```bash
git checkout develop && git pull
git checkout -b feature/android-analyse
```
À faire (Partie 2 du sujet, section 4) :
1. Mettre à jour `res/values/colors.xml`, `res/values/themes.xml` (supprimer `res/values-night/themes.xml` ou y copier le même thème), `res/values/strings.xml`.
2. Ajouter les icônes Vector Asset (`ic_shield`, `ic_sms`, `ic_content_paste`, `ic_search`, `ic_check_circle`, `ic_dangerous`, `ic_history`, `ic_info`, `ic_arrow_back`, `ic_delete_sweep`, `ic_insights`, `ic_dataset`, `ic_calendar`) et les drawables `bg_header.xml`, `bg_circle.xml`.
3. Créer `res/menu/menu_main.xml` (vide avec le commentaire pour les étapes 5 et 6).
4. Écrire `res/layout/activity_main.xml` et `ui/MainActivity.java` (penser à retirer `EdgeToEdge.enable(this)` et le listener `WindowInsets` générés par le squelette).
5. Tester les 5 cas du sujet, **y compris un SMS d'arnaque en français** (note bien le résultat pour le paragraphe de `REPONSES.md` !).
```bash
git add .
git commit -m "feat(android): écran d'analyse avec exemples, presse-papiers et carte résultat animée"
git push -u origin feature/android-analyse
```
Ouvre la Pull Request `feature/android-analyse → develop` sur GitHub (relue par A).

---

### Étape 6 — Écran « À propos du modèle » + conflit (`feature/android-modele`)
*(En parallèle de l'étape 5 de l'Étudiant A)*
```bash
git checkout develop && git pull
git checkout -b feature/android-modele
```
À faire (Partie 3 du sujet, section 6) :
1. Créer `res/layout/tuile_metrique.xml`, `res/layout/activity_modele.xml`, `ui/ModeleActivity.java`.
2. Brancher l'écran dans `res/menu/menu_main.xml` (`action_modele`), `MainActivity.java` et `AndroidManifest.xml`.
3. Pousser et ouvrir la Pull Request :
```bash
git add .
git commit -m "feat(android): écran À propos du modèle avec tuiles de métriques"
git push -u origin feature/android-modele
```
4. **Résolution des conflits** : attends que A ait mergé `feature/android-historique` dans `develop`, puis sur ta branche :
```bash
git fetch origin
git merge origin/develop
```
Tu auras 3 conflits à résoudre :
- `res/menu/menu_main.xml` → garder les **deux** `<item>` (`action_historique` puis `action_modele`).
- `AndroidManifest.xml` → garder les **deux** `<activity>` (`HistoriqueActivity` et `ModeleActivity`).
- `ui/MainActivity.java` → **fusionner** les deux `if` dans un seul `toolbar.setOnMenuItemClickListener` (`if (id == R.id.action_historique) ... else if (id == R.id.action_modele) ...`).

Puis :
```bash
git add .
git commit -m "merge: intègre l'historique, résout les conflits menu, Manifest et MainActivity"
git push
```

---

### Étape 7 — Release v1.0 & Livrables (ensemble)
1. Créer la PR `develop → main` intitulée **Release v1.0**, la relire à deux et la merger.
2. Vérifier que le dépôt contient bien :
   - Le tag `v1.0` sur `main`
   - Le tableau comparatif des 2 modèles dans `README.md`
   - Les 4 captures dans `captures/` (`spam.png`, `fiable.png`, `historique.png`, `modele.png`)
   - Les réponses aux 3 questions de cours + le test du SMS en français dans `REPONSES.md`.

---

## 5. Règles d'or Git à deux
- **Ne code jamais directement sur `main` ou `develop`.** Travaille toujours sur une branche `feature/...`.
- Fais toujours `git checkout develop && git pull` avant de créer une nouvelle branche.
- En cas de doute avant un `push`, vérifie `git status` pour ne pas commiter `.venv/` ou des fichiers de build (`build/`, `.gradle/`, `local.properties`).
