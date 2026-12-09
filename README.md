# SpamGuard

Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic, Licence 3).

## 1. Entraîner le modèle

```bash
python -m venv .venv && source .venv/bin/activate  # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py
```

## 2. Lancer l'API

```bash
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation Swagger : http://localhost:8000/docs
```

## 3. Lancer l'app

Ouvrir `android/` dans Android Studio, démarrer un émulateur, Run.

## Résultats obtenus (jeu de test)

| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
|---|---|---|---|---|
| Naive Bayes *(retenu)* | 0.987 | 0.993 | 0.913 | 0.951 |
| Régression logistique | 0.983 | 0.939 | 0.933 | 0.936 |

## Captures

| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) | ![](captures/modele.png) |

| Serveur en ligne | Serveur hors ligne |
|---|---|
| ![](captures/serveur_en_ligne.png) | ![](captures/serveur_hors_ligne.png) |

## Données

Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository.  
https://doi.org/10.24432/C5CC84 — licence CC BY 4.0.

## Auteurs

- Nguegni (Étudiant A)
- Tangatai (Étudiant B)

## Partie Finale — Questions de compréhension (Nguegni Ongolo Antoine)

1. **Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé. Pourquoi le reste du code (modèles, ViewModel, écrans) n'a-t-il pas eu besoin d'être modifié ?**  
   Grâce à l'architecture **MVVM** et à Retrofit : l'adresse du serveur est isolée dans `RetrofitClient.BASE_URL`. Les routes (`/api/analyser`, `/api/modele`, `/api/sante`) et la structure JSON renvoyée restent identiques entre le PC local et le serveur hébergé, donc les modèles Gson, le `AnalyseRepository`, le `AnalyseViewModel` et les `Activity` continuent de fonctionner sans aucune modification.

2. **Pourquoi l'adresse `10.0.2.2` fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?**  
   `10.0.2.2` est une adresse virtuelle propre à l'émulateur Android qui redirige vers l'interface `localhost` (`127.0.0.1`) du PC hôte. Sur un vrai téléphone en Wi-Fi ou en 4G, cette redirection n'existe pas : l'appareil ne peut pas joindre le PC via `10.0.2.2`.

3. **Quelle est la différence entre un appel qui arrive dans `onFailure` et une réponse 404 ou 422 qui arrive dans `onResponse` ?**  
   `onFailure` est déclenché lorsque la requête n'a pas pu aboutir au niveau réseau ou transport (absence de connexion, résolution DNS impossible, HTTP en clair bloqué, timeout). `onResponse` est appelé dès que le serveur a bien reçu la requête et renvoyé une réponse HTTP, même s'il s'agit d'un code d'erreur `404` ou `422` (`response.isSuccessful()` vaut alors `false`).

4. **Pourquoi n'avez-vous plus besoin du fichier `network_security_config.xml` ?**  
   Android autorise nativement les communications chiffrées en **HTTPS** et ne bloque que le trafic **HTTP** non chiffré (*cleartext*) à partir d'Android 9 (API 28). Comme le serveur hébergé utilise `https://spamguard.sikapal.org/`, aucune exception de sécurité locale n'est nécessaire.
