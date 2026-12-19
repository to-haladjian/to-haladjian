# Bonjour, je suis Thomas-Oshagan (il/lui) 👋

**Data scientist** en région parisienne, je travaille sur des produits de données à base de LLM dans le secteur de l'assurance santé.

**Objectif :** un CDI de data scientist dans mon entreprise actuelle, pour faire passer des produits LLM du prototype à la production

🗣️ Français · Anglais

**Sur cette page :** [Ce que je fais](#ce-que-je-fais) · [Projet phare](#projet-phare) · [Projets de formation](#projets-de-formation) · [Ma conduite de projet](#ma-conduite-de-projet) · [Compétences](#bilan-de-compétences) · [Soft skills](#soft-skills) · [Contact](#me-contacter)

## Ce que je fais

Je construis des chaînes de traitement de données et de LLM pensées pour la production. Au quotidien :

- 🧠 **Classification par LLM** : une chaîne de classification des réclamations avec des prompts en français, l'optimisation des prompts (DSPy : MIPROv2, GEPA…) et le suivi du coût et de la qualité avec Langfuse
- 🗄️ **Pipelines de données** : SQL et Python dans Snowflake et Dataiku DSS (traitement des e-mails et des formulaires, dédoublonnage, qualité des données)
- 📄 **IA documentaire** : OCR, classification de documents et extraction de données sur des documents de santé et dentaires (détection d'objets, moteurs de règles)
- 📊 **Outils internes** : applications web Dash pour les processus de qualification et la mise à disposition des données

## Projet phare

### Métro Malin

**Un assistant pour le métro parisien, qui propose des itinéraires évitant les perturbations en direct et la foule prévue, et explique ses conseils en français.**

[Démo en ligne](https://metromalin.streamlit.app/) · [Dépôt](https://github.com/to-haladjian/metro_malin) · [Rapport de conduite de projet](https://github.com/to-haladjian/metro_malin/blob/main/docs/rapport/rapport.md)

- **Le problème.** Les calculateurs d'itinéraire optimisent le seul temps de trajet et affichent les messages d'info trafic en texte brut. Quand une ligne est coupée, le voyageur le découvre sur le quai.
- **Ce que j'ai construit**, seul, de bout en bout, avec des données ouvertes et des services gratuits uniquement (0 €) :
  - un collecteur qui enregistre les messages d'info trafic toutes les 15 minutes, car aucun historique n'existe en open data ;
  - une prévision d'affluence par station (régression quantile LightGBM, validation chronologique) ;
  - un graphe du réseau qui contourne les tronçons perturbés, avec un arbitrage entre temps et affluence ;
  - la compréhension des messages : règles, CamemBERT affiné et LLM comparés sur 60 messages annotés à la main, le LLM alimentant désormais les itinéraires en direct ;
  - un agent LLM à outils (Pydantic AI, Gemini), une API FastAPI, une interface Streamlit, une image Docker publiée par la CI, 323 tests.
- **Principaux enseignements.**
  - Sur 75 perturbations réelles, 40 % des itinéraires habituels étaient coupés ; l'assistant les évite tous. Éviter les impasses compte plus qu'éviter la foule (−3 à −6 % d'exposition).
  - La prévision bat les références naïves en validation et sur les jours particuliers, mais perd le pli de test sur les jours ordinaires, car la croissance du réseau a ralenti. Ce résultat est expliqué et documenté, pas caché.
  - Le LLM lit le mieux les messages : il est retenu, avec les règles en secours.
- **Méthode.** Delivery par incrément (branches, intégration continue, un jalon à chaque étape), besoins priorisés par MoSCoW et matrice impact-effort, indicateurs de succès et scénario de coûts pour le passage à l'échelle (environ 70 à 460 $ par mois en offres payantes). Le détail est dans le rapport.

## Projets de formation

Parcours OpenClassrooms *Data Scientist – Machine Learning*. Chaque projet part d'un besoin métier et se conclut par une présentation à un interlocuteur.

| Projet | Ce que j'ai fait | Outils |
|---|---|---|
| [**Données éducatives**](https://github.com/to-haladjian/OC_projet_DS_2) | Évalué si les données éducatives de la Banque mondiale peuvent guider l'expansion internationale d'une EdTech ; construit un score pondéré par pays | pandas, missingno, Plotly |
| [**Énergie des bâtiments**](https://github.com/to-haladjian/OC_projet_DS_3) | Prédit la consommation d'énergie des bâtiments non résidentiels de Seattle à partir de leurs seules caractéristiques | scikit-learn, XGBoost, GridSearchCV |
| [**Départ des salariés**](https://github.com/to-haladjian/OC_projet_DS_4) | Expliqué et prédit les démissions à partir de trois sources RH, en quatre phases de modélisation | scikit-learn, SMOTE, Optuna, SHAP |
| [**API de prédiction des départs**](https://github.com/to-haladjian/OC_projet_DS_5) | Exposé le modèle de départ des salariés par une API REST sécurisée et testée ([API en ligne](https://torphinator-deploy-churn-prediction-model.hf.space/)) | FastAPI, ONNX, PostgreSQL, GitHub Actions |
| [**Scoring crédit**](https://github.com/to-haladjian/OC_projet_DS_6) | Construit un modèle de risque de défaut fondé sur un coût métier (un défaut non détecté coûte 10 fois un crédit refusé à tort) | MLflow, LightGBM, XGBoost, Optuna |
| [**Imagerie cérébrale**](https://github.com/to-haladjian/OC_projet_DS_7) | Classé des IRM cérébrales avec seulement 7 % d'images annotées : clustering, pseudo-labels, fine-tuning | PyTorch, ResNet, scikit-learn |
| [**Scoring crédit en production**](https://github.com/to-haladjian/OC_projet_DS_8) | Déployé et surveillé le modèle de scoring | Hugging Face Spaces, Evidently, ONNX, Streamlit |
| [**RAG d'événements culturels**](https://github.com/to-haladjian/OC_projet_DS_9) | Construit un assistant qui répond aux questions sur les événements culturels à venir | Mistral, FAISS, LangChain, FastAPI, Ragas |
| [**Évaluation de LLM (SportSee)**](https://github.com/to-haladjian/OC_projet_DS_10) | Audité un assistant RAG, ajouté un outil SQL pour les questions chiffrées, évalué l'ensemble selon des seuils documentés | Pydantic AI, Ragas, Logfire |
| **Cadrage d'un projet IA** | Cadré une preuve de concept d'IA pour un comité de direction : besoins, architecture Azure, coûts, planning, RGPD (support de présentation, pas de dépôt) | API de tarification Azure, PowerPoint |
| [**Recommandation de cultures**](https://github.com/to-haladjian/OC_projet_DS_12) | Construit une application qui estime le rendement des cultures et classe les plus productives selon les conditions d'un agriculteur | MLflow, FastAPI, Streamlit, Docker |

## Ma conduite de projet

1. **Cadrer le besoin** avec les parties prenantes et le prioriser (MoSCoW, impact-effort).
2. **Écrire le protocole d'évaluation avant de modéliser** : une référence naïve, une validation fidèle à la production (chronologique quand le temps compte), des intervalles de confiance sur les petits jeux de test.
3. **Livrer par incréments** : une branche, des tests et l'intégration continue à chaque étape, un jalon à chaque fois.
4. **Mesurer, puis itérer.** Exemples tirés de mes projets :
   - quatre phases de modélisation pour le départ des salariés, chacune justifiée par les résultats de la précédente ;
   - une évaluation passée de 2 seuils sur 4 non atteints à 4 sur 4 atteints (SportSee) ;
   - suivi de la dérive des données et profilage avant d'optimiser (scoring crédit en production) ;
   - trois approches de lecture des messages comparées, puis la meilleure mise en production (Métro Malin).
5. **Rendre compte honnêtement**, y compris des résultats défavorables, avec leur explication.

## Bilan de compétences

Auto-évaluation, de 1 à 5.

| Domaine | Niveau | Où |
|---|---|---|
| Préparation et analyse de données (pandas, SQL, statistiques) | ■■■■□ 4/5 | Travail, données éducatives, départ des salariés, Métro Malin |
| Machine learning supervisé | ■■■■□ 4/5 | Énergie des bâtiments, départ des salariés, scoring crédit |
| IA générative : RAG, agents, évaluation de LLM | ■■■■□ 4/5 | Travail, RAG d'événements culturels, SportSee, Métro Malin |
| API et développement logiciel | ■■■□□ 3/5 | API de prédiction des départs, scoring crédit en production, Métro Malin |
| MLOps (MLflow, CI/CD, Docker, monitoring) | ■■■□□ 3/5 | Scoring crédit, recommandation de cultures, Métro Malin |
| NLP (annotation, fine-tuning, extraction) | ■■■□□ 3/5 | Travail, Métro Malin |
| Prévision et validation chronologique | ■■■□□ 3/5 | Recommandation de cultures, Métro Malin |
| Cadrage, coûts, RGPD | ■■■□□ 3/5 | Cadrage d'un projet IA, Métro Malin |
| Deep learning et vision par ordinateur | ■■□□□ 2/5 | Imagerie cérébrale |
| Algorithmes de graphe et optimisation | ■■□□□ 2/5 | Métro Malin |

**Prochains axes de progrès :** itinéraires dépendant du temps, supervision en production avec alertes, deep learning au-delà du transfer learning, prise de parole en public.

📄 [Carte mentale de mon parcours (PDF)](https://github.com/to-haladjian/to-haladjian/blob/main/carte_mentale.pdf) : chaque projet avec ses compétences, ses outils, ses axes d'amélioration et ma vision du métier.

## Soft skills

- **Esprit d'analyse et résolution de problèmes** : analyse des missions pour définir un plan d'action
- **Honnêteté scientifique** : présenter les résultats défavorables et les limites des petits jeux de test
- **Autonomie et gestion de projet** : savoir définir des objectifs avec els contraintes imposées de façon autonome
- **Communication** : transformer des résultats en recommandations pour des équipes non-techniques

## Stack technique

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Dataiku](https://img.shields.io/badge/Dataiku-2AB1AC?logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

| Domaine | Outils |
|---|---|
| **LLM et IA générative** | DSPy, LiteLLM, Langfuse, LangChain, Pydantic AI, FAISS, Mistral, Gemini, Ragas |
| **ML / DL** | scikit-learn, LightGBM, XGBoost, PyTorch, Hugging Face Transformers, MLflow, Optuna, SHAP |
| **Données** | pandas, SQL, Snowflake, Dataiku DSS, Supabase, Label Studio |
| **Applications et API** | FastAPI, Streamlit, Dash |
| **Ingénierie** | Docker, GitHub Actions (CI/CD), pytest, API REST, Grafana, Jenkins |

## En dehors du code

🧗 Escalade de bloc · 🏙️ Urbanisme et projets d'aménagement parisiens · 🪴 Plantes d'intérieur

## Me contacter

- 💼 [LinkedIn](https://www.linkedin.com/in/tohaladjian)
- ✉️ thomas.haladjian@gmail.com
