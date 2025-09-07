# Context
📊 **Détection de fraude – Test technique Data Scientist (Chargemap)**

## 👋 Présentation
Dans le cadre du test technique pour le poste d’alternant Data Scientist chez Chargemap, ce projet vise à développer un modèle de **détection proactive de fraude**. L’objectif est de fournir un outil capable de distinguer les comportements frauduleux des comportements légitimes, afin de sécuriser les transactions et optimiser la gestion des risques.

## 🧱 Méthodologie
Le projet s’articule autour de quatre étapes clés, intégrant les meilleures pratiques en **data science et machine learning** :

### 1. Génération et simulation des données
- 21 000 profils utilisateurs simulés (1 000 fraudeurs, 20 000 légitimes) avec Faker.  
- Simulation de comportements frauduleux : partage d’informations sensibles, dettes anormales, transactions atypiques.  
- Variables clés : factures, feedbacks, temps de paiement, statut professionnel, etc.  
- Injection volontaire de **valeurs manquantes (~1,4 %)** pour refléter les contraintes réelles.

### 2. Nettoyage et préparation des données
- Traitement des valeurs manquantes et conversion des dates.  
- Encodage des variables booléennes et création de nouvelles métriques (`PAID_RATIO`) pour renforcer la signalétique.

### 3. Feature Engineering
- **Analyse initiale sans variables catégorielles** : extraction des composantes temporelles (année, mois, jour, jour de la semaine) et création de métriques dérivées (ex. `PAID_RATIO`) pour identifier les tendances générales et les signaux de fraude.  
- **Analyse enrichie avec encodage des variables catégorielles** : noms, adresses, emails, pays ont été encodés afin de capturer les patterns spécifiques liés aux comportements frauduleux.  
- **Variables dérivées supplémentaires** : détection de chiffres dans les emails, domaine de messagerie, nom, prenom,ratio de paiement de facture,street,city,state,year,month,weekday., pour renforcer la capacité discriminative du modèle.  
- Cette approche progressive a permis de **quantifier l’impact des variables catégorielles** sur la performance des modèles et de justifier leur inclusion dans la Random Forest finale.

### 4. Modélisation et évaluation
- **Régression linéaire** : R² = 0,54 — utile pour l’explication mais limité pour la détection.  
- **Régression logistique** : accuracy ≈ 99 %, F1-score ≈ 0,87 — bonne performance mais sensible au déséquilibre.  
- **Arbre de décision** : F1-score ≈ 0,97, recall ≈ 0,94 — efficace et interprétable.  
- **Random Forest** : accuracy ≈ 99,8 % — robuste et capable de gérer la complexité des interactions.

## ✅ Résultats stratégiques

| Modèle               | Accuracy | F1-score (fraude) | R² |
|----------------------|---------|-----------------|----|
| Régression linéaire   | —       | —               | 0,54 |
| Régression logistique | 0,99    | 0,87            | — |
| Arbre de décision     | 0,997   | 0,97            | — |
| Random Forest         | 0,998   | >0,97           | — |

**Insights clés :**  
- Les variables les plus discriminantes pour détecter la fraude sont : `CURRENT_DEBT_AMOUNT`, `FEEDBACK_COUNT`, `PAYMENT_TIME_AVG`, `STREET`, `CITY`, `PAID_RATIO`.  
- Les données temporelles et le **statut professionnel** ont un impact marginal, ce qui permet de simplifier la surveillance opérationnelle.  
- L’inclusion des variables catégorielles encodées a significativement renforcé la capacité de détection du modèle.  
- Le modèle Random Forest est suffisamment robuste pour une **mise en production immédiate** avec un faible risque d’erreurs critiques.

## 🔧 Recommandations opérationnelles
1. **Optimisation du modèle** : se concentrer sur les 3 à 6 variables les plus discriminantes pour accélérer le scoring et faciliter l’interprétation métier.  
2. **Gestion des déséquilibres** : utiliser SMOTE ou ajuster les poids pour améliorer la détection des fraudes rares.  
3. **Transparence et confiance** : intégrer SHAP ou LIME pour expliquer les décisions du modèle aux équipes métier.  
4. **Déploiement industrialisé** : mettre en place une **pipeline de scoring** avec monitoring en temps réel pour détecter toute dérive du modèle.  
5. **Enrichissement futur** : ajouter des données historiques ou comportementales pour améliorer la performance et anticiper de nouveaux types de fraude.

## 📁 Livrables
- `Chargemap_ml.ipynb` : notebook principal contenant les scripts d’encodage et de modélisation, ainsi que les graphiques et matrices de corrélation pour suivi et reporting.  
- `Chargemap_ml_data.csv` : jeu de données simulé.  
- `README.md` : documentation resumé.  
- `README.pdf` : version pdf du readme.  
- `Chargemap_ml_data.pdf` : version pdf du notebook.  
- `Chargemap_ml_data.html` : version html du notebook.  
- `requirements.txt` : les dependances à installer pour faire fonctionner le script. 

## 🔮 Perspectives
Dans une optique d’amélioration continue du modèle et de mise en place d’indicateurs de suivi pertinents, plusieurs axes d’analyse complémentaires peuvent être explorés :  

- **Montant moyen dû par facture** : `CURRENT_DEBT_AMOUNT / INVOICES_COUNT`  
  → Cet indicateur permet d’évaluer si certains utilisateurs accumulent des dettes disproportionnées par rapport à leur activité. Une concentration de dettes élevées sur un faible nombre de factures peut être un signe fort de fraude ou de comportement à risque.  

- **Vitesse de paiement** : `INVOICES_COUNT / PAYMENT_TIME_AVG`  
  → Mesurer la rapidité moyenne des règlements permet de distinguer les utilisateurs réguliers (paiements constants et rapides) des comportements suspects (retards chroniques, paiements irréguliers). Cette métrique peut enrichir les signaux de fraude en croisant la fréquence des transactions et la ponctualité des paiements.  

- **Analyse comportementale temporelle**  
  → Étudier la régularité ou l’irrégularité des transactions dans le temps (pics d’activité, variations soudaines, périodes d’inactivité suivies d’un volume anormal) peut révéler des comportements atypiques liés à la fraude.  

- **Segmentation des profils utilisateurs**  
  → Créer des clusters basés sur les habitudes de paiement, les montants moyens et les types de factures permet d’identifier des profils “à risque” et d’adapter la détection en fonction des segments.  

- **Surveillance en temps réel**  
  → Mettre en place des alertes opérationnelles (détection en streaming) afin de bloquer ou signaler immédiatement des transactions jugées suspectes avant leur validation.  

- **Enrichissement par données externes**  
  → Croiser les données simulées ou internes avec des sources externes (ex. bases publiques, comportements agrégés) pourrait améliorer la robustesse du modèle et anticiper de nouveaux types de fraude.  

Ces perspectives offrent une base pour renforcer le suivi opérationnel, en identifiant des **indicateurs métier simples mais révélateurs**, utilisables autant pour l’entraînement futur du modèle que pour la **surveillance en production**.

## 🔒 Gestion des données sensibles
La détection de fraude implique l’utilisation de données personnelles et financières, dont la manipulation doit être encadrée par des règles strictes afin de garantir la **sécurité** et la **conformité réglementaire** .  

### Principes à respecter
1. **Minimisation des données** : ne collecter et n’utiliser que les informations strictement nécessaires à la détection de fraude.  
2. **Anonymisation & pseudonymisation** : remplacer les identifiants directs (nom, email, adresse exacte) par des représentations encodées afin de limiter les risques de ré-identification.    
3. **Conformité réglementaire** : s’assurer que le traitement est conforme aux exigences légales (RGPD, CNIL) et aux bonnes pratiques de l’industrie.  

### Impact pour le projet
- Les variables sensibles comme `EMAIL`, `NAME`, `ADDRESS` ou `COUNTRY` doivent être **traitées par encodage catégoriel ou hachage** voire **anonymisées ou pseudonymisées,**.  
- La mise en production doit intégrer un **pipeline de nettoyage/anonymisation** en amont de la modélisation.  

## 👤 Auteur

**Péyanan TRAORE**  
Alternant Data Scientist – Instant-System  
Étudiant MSc Data Science & IA – Data ScienceTech Institute 
- [LinkedIn](https://www.linkedin.com/in/peyanan-traore/)
- **Tel.** 0698818444
- **Email:** ptraore97@gmail.com / alternancedatascience@gmail.com


## 📚 Sources de littérature

- [Inside Machine Learning – Precision, Recall, F1-score](https://inside-machinelearning.com/recall-precision-f1-score/)
- Géron, Aurélien. *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*. O'Reilly Media.
- Kuhn, Max & Johnson, Kjell. *Applied Predictive Modeling*. Springer.
- Documentation officielle :
  - [Scikit-learn](https://scikit-learn.org/stable/)
  - [Statsmodels](https://www.statsmodels.org/)
  - [Category Encoders](https://contrib.scikit-learn.org/category_encoders/)
- [Google colabs](https://colab.research.google.com/) 
- [SMOTE](https://www.jair.org/index.php/jair/article/view/10302)
- [SHAP](https://arxiv.org/abs/1705.07874)


