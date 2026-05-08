# TP Olist E-Commerce - Questions et consignes pour agent IA VSCode

## Objectif du fichier

Ce fichier recense toutes les questions demandees dans le document du TP **Analyse de l'E-Commerce Bresilien avec Python & Pandas - Dataset Olist**.

Il est prepare pour etre donne a un agent IA dans VSCode afin de l'aider a produire un notebook Jupyter complet, propre, structure et executable.

---

## Contexte general du TP

Le TP consiste a analyser le dataset e-commerce bresilien **Olist** avec Python et Pandas.

L'etudiant doit jouer le role d'un analyste de donnees junior charge d'explorer environ 100 000 commandes passees entre 2016 et 2018.

Les objectifs metier principaux sont :

- analyser les delais de livraison ;
- analyser la satisfaction client ;
- analyser la performance par categorie de produit ;
- produire des visualisations claires ;
- formuler des recommandations concretes pour l'equipe produit d'Olist.

---

## Contraintes generales du rendu

Le rendu final doit etre un notebook Jupyter :

```text
tp_olist_NOM_PRENOM.ipynb
```

Contraintes importantes :

- chaque partie doit commencer par une cellule Markdown de titre ;
- chaque question doit avoir une cellule Markdown dediee pour la reponse ou l'interpretation ;
- chaque graphique doit avoir :
  - un titre ;
  - des axes nommes ;
  - une legende si necessaire ;
- apres chaque visualisation, ajouter 1 a 2 phrases d'interpretation ;
- le notebook doit s'executer sans erreur de bout en bout avec `Kernel -> Restart & Run All` ;
- les graphiques doivent etre sauvegardes dans le dossier `visuals/` en `.png` avec une resolution minimale de 150 dpi ;
- les donnees traitees doivent etre exportees dans `data/processed/`.

---

## Structure de projet recommandee

```text
olist_analysis/
|
|-- data/
|   |-- raw/          # fichiers CSV originaux Kaggle, non modifies
|   |-- processed/    # donnees nettoyees exportees en fin de TP
|
|-- notebooks/
|   |-- tp_olist_NOM_PRENOM.ipynb
|
|-- visuals/          # graphiques sauvegardes en PNG, 150 dpi minimum
```

Bonne pratique : ne jamais modifier les fichiers du dossier `data/raw/`. Toutes les transformations doivent etre faites dans le notebook, puis exportees dans `data/processed/`.

---

## Fichiers CSV a utiliser

Le dataset est compose de 8 fichiers CSV :

| Fichier CSV | Contenu principal | Colonnes cles |
|---|---|---|
| `olist_orders_dataset.csv` | Commandes : statut, dates d'achat et de livraison | `order_id`, `customer_id`, `order_status`, `order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date` |
| `olist_order_items_dataset.csv` | Articles commandes : prix, frais de port, vendeur | `order_id`, `product_id`, `seller_id`, `price`, `freight_value` |
| `olist_products_dataset.csv` | Produits : categorie, poids, dimensions | `product_id`, `product_category_name`, `product_weight_g` |
| `olist_customers_dataset.csv` | Clients : ville, etat bresilien | `customer_id`, `customer_city`, `customer_state` |
| `olist_order_reviews_dataset.csv` | Avis clients : note et commentaire | `order_id`, `review_score`, `review_comment_message` |
| `olist_sellers_dataset.csv` | Vendeurs : ville, etat | `seller_id`, `seller_city`, `seller_state` |
| `olist_order_payments_dataset.csv` | Paiements : type, versements, montant | `order_id`, `payment_type`, `payment_installments`, `payment_value` |
| `product_category_name_translation.csv` | Traduction des categories du portugais vers l'anglais | `product_category_name`, `product_category_name_english` |

---

## Jointures recommandees

| Table gauche | Table droite | Cle de jointure | Type conseille |
|---|---|---|---|
| `orders` | `items` | `order_id` | `inner` |
| `items` | `products` | `product_id` | `inner` |
| `items` | `sellers` | `seller_id` | `inner` |
| `orders` | `customers` | `customer_id` | `left` |
| `orders` | `reviews` | `order_id` | `left` |
| `orders` | `payments` | `order_id` | `left` |
| `products` | `categories` | `product_category_name` | `left` |

Rappel Pandas :

```python
df = pd.merge(gauche, droite, on='cle', how='inner')
```

ou :

```python
df = pd.merge(gauche, droite, on='cle', how='left')
```

---

# Questions officielles du document

## Partie 1 - Chargement & Exploration des Donnees - 4 pts

### 1.1 - Imports et chargement

Avant les questions, creer une cellule Markdown de titre, puis importer les bibliotheques et charger les 8 fichiers CSV.

Code de depart recommande :

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style='whitegrid')
pd.set_option('display.max_columns', None)

BASE = '../data/raw/'

orders = pd.read_csv(BASE + 'olist_orders_dataset.csv')
items = pd.read_csv(BASE + 'olist_order_items_dataset.csv')
products = pd.read_csv(BASE + 'olist_products_dataset.csv')
customers = pd.read_csv(BASE + 'olist_customers_dataset.csv')
reviews = pd.read_csv(BASE + 'olist_order_reviews_dataset.csv')
sellers = pd.read_csv(BASE + 'olist_sellers_dataset.csv')
payments = pd.read_csv(BASE + 'olist_order_payments_dataset.csv')
categories = pd.read_csv(BASE + 'product_category_name_translation.csv')
```

---

## Question 1 - 1 pt

Afficher les 5 premieres lignes de chaque DataFrame avec `.head()`.

Completer ensuite le tableau suivant avec les dimensions de chaque table.

| DataFrame | Lignes | Colonnes | Cle principale |
|---|---:|---:|---|
| `orders` | ... | ... | `order_id` |
| `items` | ... | ... | `order_id + product_id` |
| `products` | ... | ... | `product_id` |
| `customers` | ... | ... | `customer_id` |
| `reviews` | ... | ... | `order_id` |
| `sellers` | ... | ... | `seller_id` |
| `payments` | ... | ... | `order_id` |
| `categories` | ... | ... | `product_category_name` |

Indications utiles :

```python
orders.head()
orders.shape
```

---

## Question 2 - 1 pt

Utiliser `.info()` sur le DataFrame `orders`.

Repondre aux questions suivantes :

- Quels sont les types des colonnes de dates ?
- Ces types sont-ils corrects ?
- Justifier la reponse.

Indication : les dates chargees depuis un CSV sont souvent au type `object` avant conversion. Pour calculer des delais, elles doivent etre converties en `datetime64[ns]`.

---

### 1.2 - Valeurs manquantes

Pour chaque DataFrame, calculer le pourcentage de valeurs manquantes par colonne.

Code propose dans le document :

```python
def missing_report(df, name):
    pct = round(df.isna().sum() / len(df) * 100, 2)
    pct = pct[pct > 0].sort_values(ascending=False)
    print(f'--- {name} ---')
    print(pct if len(pct) else 'Aucune valeur manquante')
    print()

for name, df in [('orders', orders), ('items', items), ('products', products),
                 ('customers', customers), ('reviews', reviews),
                 ('sellers', sellers), ('payments', payments), ('categories', categories)]:
    missing_report(df, name)
```

---

## Question 3 - 1 pt

Identifier les colonnes qui presentent le plus de valeurs manquantes.

Expliquer dans quel contexte metier ces valeurs manquantes sont logiques.

Exemple attendu : une commande non livree n'a pas de date de livraison.

---

### 1.3 - Statistiques descriptives

Utiliser :

```python
items.describe()
```

---

## Question 4 - 1 pt

Repondre aux questions suivantes :

- Quel est le prix moyen d'un article ?
- Y a-t-il des valeurs aberrantes visibles en observant le minimum, le maximum et l'ecart-type ?
- Completer l'analyse avec un boxplot sur la colonne `price`.

Graphique attendu : boxplot de `items['price']`.

---

# Partie 2 - Nettoyage, Feature Engineering & Fusion - 4 pts

## 2.1 - Suppression des colonnes inutiles

Avant toute analyse, identifier et supprimer les colonnes qui n'apportent pas de valeur analytique.

Colonnes a conserver / supprimer :

| Table | Colonnes a conserver | Colonnes a ignorer ou supprimer |
|---|---|---|
| `orders` | `order_id`, `customer_id`, `order_status`, `order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date` | `order_approved_at` optionnel, `order_delivered_carrier_date` optionnel |
| `items` | `order_id`, `product_id`, `seller_id`, `price`, `freight_value` | `order_item_id`, `shipping_limit_date` |
| `products` | `product_id`, `product_category_name`, `product_weight_g` | `product_name_lenght`, `product_description_lenght`, `product_photos_qty`, `product_length_cm`, `product_height_cm`, `product_width_cm` |
| `customers` | `customer_id`, `customer_state`, `customer_city` | `customer_unique_id`, `customer_zip_code_prefix` |
| `reviews` | `order_id`, `review_score` | `review_id`, `review_comment_title`, `review_comment_message`, `review_creation_date`, `review_answer_timestamp` |
| `sellers` | `seller_id`, `seller_state`, `seller_city` | `seller_zip_code_prefix` |
| `payments` | `order_id`, `payment_type`, `payment_installments`, `payment_value` | `payment_sequential` |
| `categories` | `product_category_name`, `product_category_name_english` | aucune |

Exemples :

```python
items = items.drop(columns=['order_item_id', 'shipping_limit_date'])
```

```python
reviews = pd.read_csv(
    BASE + 'olist_order_reviews_dataset.csv',
    usecols=['order_id', 'review_score']
)
```

---

## 2.2 - Conversion des types temporels

Convertir les colonnes de dates en type datetime.

Code propose :

```python
date_cols = [
    'order_purchase_timestamp',
    'order_approved_at',
    'order_delivered_customer_date',
    'order_estimated_delivery_date'
]

orders[date_cols] = orders[date_cols].apply(pd.to_datetime)
orders.dtypes[date_cols]
```

Attention : si `order_approved_at` a ete supprimee avant cette etape, l'enlever de `date_cols` pour eviter une erreur.

---

## 2.3 - Calcul des delais de livraison

Creer deux nouvelles colonnes dans le DataFrame `orders` :

- `delivery_days` : nombre de jours entre la date d'achat et la date de livraison effective ;
- `delay_days` : retard par rapport a la date estimee.

Interpretation de `delay_days` :

- valeur positive = livraison en retard ;
- valeur negative = livraison en avance ;
- valeur egale a 0 = livraison exactement a la date estimee.

Code propose :

```python
orders['delivery_days'] = (
    orders['order_delivered_customer_date']
    - orders['order_purchase_timestamp']
).dt.days

orders['delay_days'] = (
    orders['order_delivered_customer_date']
    - orders['order_estimated_delivery_date']
).dt.days
```

---

## Question 5 - 1 pt

Repondre aux questions suivantes :

- Quelle est la mediane du delai de livraison `delivery_days` ?
- Quel pourcentage de commandes sont livrees en retard, c'est-a-dire avec `delay_days > 0` ?

---

## 2.4 - Fusion des tables avec `merge`

Construire le DataFrame analytique principal `df` en enchainant les jointures dans l'ordre suivant.

Verifier les dimensions apres chaque etape avec `.shape`.

### Etape 1 - Commandes + articles

```python
df = orders.merge(items, on='order_id', how='inner')
print(f'Apres orders+items : {df.shape}')
```

### Etape 2 - Ajouter les produits avec traduction de categorie

```python
products = products.merge(categories, on='product_category_name', how='left')

# Version corrigee sur une seule instruction valide
df = df.merge(
    products[['product_id', 'product_category_name_english', 'product_weight_g']],
    on='product_id',
    how='inner'
)

print(f'Apres +products : {df.shape}')
```

### Etape 3 - Ajouter les vendeurs

```python
df = df.merge(
    sellers[['seller_id', 'seller_state']],
    on='seller_id',
    how='inner'
)
print(f'Apres +sellers : {df.shape}')
```

### Etape 4 - Ajouter les clients

```python
df = df.merge(
    customers[['customer_id', 'customer_state', 'customer_city']],
    on='customer_id',
    how='left'
)
print(f'Apres +customers : {df.shape}')
```

### Etape 5 - Ajouter la note de satisfaction

```python
df = df.merge(
    reviews[['order_id', 'review_score']],
    on='order_id',
    how='left'
)
print(f'Apres +reviews : {df.shape}')

df.head(3)
```

---

## Question 6 - 1 pt

Repondre aux questions suivantes :

- Combien de lignes contient `df` apres toutes les jointures ?
- Pourquoi ce chiffre peut-il etre superieur au nombre de commandes initiales ?

Indication : une commande peut contenir plusieurs articles.

---

## Question 7 - 1 pt

Apres la fusion, utiliser :

```python
df.isna().sum()
```

Repondre aux questions suivantes :

- Y a-t-il des valeurs `NaN` residuelles ?
- Pour chaque colonne concernee, documenter le choix de traitement :
  - `dropna` ;
  - `fillna` ;
  - ou ignorer.

---

# Partie 3 - Analyse Descriptive & Agregations - 6 pts

## 3.1 - Evolution du chiffre d'affaires mensuel

Creer une colonne `month` au format `YYYY-MM`, puis agreger le chiffre d'affaires mensuel.

Code propose :

```python
df['month'] = df['order_purchase_timestamp'].dt.to_period('M').astype(str)

ca_mensuel = (
    df.groupby('month')
    .agg(ca_total=('price', 'sum'), nb_commandes=('order_id', 'nunique'))
    .reset_index()
)

ca_mensuel.head()
```

---

## Question 8 - 2 pts

Produire une visualisation et une interpretation :

- tracer un `lineplot` de l'evolution du chiffre d'affaires mensuel `ca_total` ;
- ajouter un second axe ou un second graphique pour le nombre de commandes ;
- indiquer s'il existe une tendance generale ;
- indiquer s'il existe des anomalies comme des pics ou des creux.

---

## 3.2 - Top categories de produits

Code propose :

```python
ca_cat = (
    df.groupby('product_category_name_english')
    .agg(ca_total=('price', 'sum'), nb_ventes=('order_id', 'count'))
    .sort_values('ca_total', ascending=False)
    .reset_index()
)

ca_cat.head(10)
```

---

## Question 9 - 2 pts

Produire une visualisation et une interpretation :

- afficher un barplot horizontal des 10 meilleures categories par chiffre d'affaires ;
- identifier les categories qui dominent ;
- verifier si la categorie la plus vendue en volume est la meme que celle qui domine en chiffre d'affaires ;
- interpreter l'ecart eventuel entre volume de ventes et chiffre d'affaires.

---

## 3.3 - Delai de livraison par region

Code propose :

```python
delai_etat = (
    df.groupby('customer_state')['delivery_days']
    .mean()
    .sort_values(ascending=False)
    .reset_index()
    .rename(columns={'delivery_days': 'delai_moyen_j'})
)

print(delai_etat.head(5))  # etats les plus lents
print(delai_etat.tail(5))  # etats les plus rapides
```

---

## Question 10 - 1 pt

Repondre aux questions suivantes :

- Quel est l'etat bresilien avec le delai moyen de livraison le plus eleve ?
- Quel est l'etat bresilien avec le delai moyen de livraison le plus faible ?
- Proposer une explication geographique : taille du pays, proximite des entrepots, distance avec les vendeurs, etc.
- Completer l'analyse avec un barplot horizontal des 10 etats extremes.

---

## 3.4 - Satisfaction client et delai de livraison

Code propose :

```python
bins = [0, 7, 14, 21, 999]
labels = ['0-7j', '7-14j', '14-21j', '21j+']

df['delivery_bucket'] = pd.cut(df['delivery_days'], bins=bins, labels=labels)

satisfaction = (
    df.groupby('delivery_bucket', observed=True)['review_score']
    .mean()
    .reset_index()
)

print(satisfaction)
```

---

## Question 11 - 1 pt

Produire une visualisation et une interpretation :

- tracer un barplot de la note moyenne par tranche de delai ;
- dire s'il existe une correlation claire entre la duree de livraison et la satisfaction client ;
- interpreter le resultat en 2 a 3 phrases.

---

# Partie 4 - Visualisations Avancees & Synthese - 6 pts

## Exercice 1 - Heatmap de correlation - 2 pts

Calculer la matrice de correlation entre :

- `price` ;
- `freight_value` ;
- `delivery_days` ;
- `review_score`.

Afficher une heatmap annotee avec Seaborn.

Code propose :

```python
corr_cols = ['price', 'freight_value', 'delivery_days', 'review_score']
corr = df[corr_cols].corr()

plt.figure(figsize=(7, 5))
sns.heatmap(
    corr,
    annot=True,
    fmt='.2f',
    cmap='RdYlGn',
    vmin=-1,
    vmax=1,
    square=True
)
plt.title('Matrice de correlation - Variables cles')
plt.tight_layout()
plt.savefig('../visuals/heatmap_correlation.png', dpi=150)
plt.show()
```

---

## Question 12 - 1 pt

Repondre aux questions suivantes :

- Quelle variable est la plus correlee a la note client `review_score` ?
- Est-ce surprenant ?
- Commenter le signe du coefficient : positif ou negatif.
- Commenter la force du coefficient : faible, moyenne ou forte.

---

## Exercice 2 - Distribution des prix - 2 pts

Tracer la distribution de `price` avec un histogramme et une courbe KDE.

Filtrer ensuite au 95e percentile pour mieux visualiser la distribution principale, sans les prix extremes.

Code propose :

```python
fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# Distribution complete
sns.histplot(df['price'], kde=True, ax=axes[0], color='steelblue')
axes[0].set_title('Distribution complete des prix')
axes[0].set_xlabel('Prix (BRL)')

# Distribution filtree au P95
p95 = df['price'].quantile(0.95)
sns.histplot(df[df['price'] < p95]['price'], kde=True, ax=axes[1], color='seagreen')
axes[1].set_title(f'Distribution filtree (< P95 = {p95:.0f} BRL)')
axes[1].set_xlabel('Prix (BRL)')

plt.tight_layout()
plt.savefig('../visuals/distribution_prix.png', dpi=150)
plt.show()
```

---

## Question 13 - 1 pt

Repondre aux questions suivantes :

- Decrire la forme de la distribution des prix.
- La distribution est-elle symetrique ?
- Qu'est-ce que cela implique pour les analyses statistiques ?
- Faut-il plutot utiliser la moyenne ou la mediane pour representer les prix ? Justifier.

---

## Exercice 3 - Analyse libre - 2 pts

Choisir une question business que les donnees permettent d'explorer.

Exemples possibles :

- Quel mode de paiement est le plus utilise ?
- Quel est le panier moyen par mode de paiement ?
- Les vendeurs de Sao Paulo livrent-ils plus vite que ceux d'autres etats ?
- Y a-t-il une saisonnalite dans les ventes : jours de la semaine, mois ?
- Les commandes avec plusieurs articles ont-elles de meilleures notes ?
- Le frais de port influence-t-il la note client ?

Contraintes :

- produire au moins une visualisation originale ;
- sauvegarder cette visualisation dans le dossier `visuals/` ;
- interpreter le resultat.

---

## Question 14 - 2 pts

Rediger dans une cellule Markdown une conclusion de 5 a 8 phrases.

La conclusion doit :

- resumer les 3 principaux enseignements de l'analyse ;
- formuler 2 recommandations concretes pour l'equipe produit d'Olist.

---

# Partie 5 - Exportation et Rendu Final

## Sauvegarde des donnees traitees

A la fin du notebook, exporter le DataFrame enrichi dans `data/processed/`.

Code demande :

```python
df.to_csv('../data/processed/olist_df_processed.csv', index=False)
print(f'Export OK - {df.shape[0]} lignes, {df.shape[1]} colonnes')
```

---

# Checklist finale avant rendu

Verifier que :

- [ ] le notebook s'execute sans erreur avec `Kernel -> Restart & Run All` ;
- [ ] les colonnes inutiles ont ete supprimees avant la fusion ;
- [ ] les colonnes temporelles sont bien au type `datetime64` apres conversion ;
- [ ] les colonnes `delivery_days` et `delay_days` sont presentes dans `orders` ;
- [ ] tous les graphiques ont un titre, des axes nommes et une legende si necessaire ;
- [ ] tous les graphiques sont sauvegardes dans `visuals/` avec une resolution d'au moins 150 dpi ;
- [ ] le fichier `olist_df_processed.csv` est exporte dans `data/processed/` ;
- [ ] chaque question est repondue dans une cellule Markdown dediee ;
- [ ] le fichier final est nomme `tp_olist_NOM_PRENOM.ipynb`.

---

# Resume des questions a traiter

| Question | Theme | Points |
|---|---|---:|
| Q1 | Afficher les premieres lignes et dimensions des tables | 1 |
| Q2 | Examiner les types des colonnes de dates dans `orders` | 1 |
| Q3 | Identifier et expliquer les valeurs manquantes | 1 |
| Q4 | Analyser les prix et produire un boxplot | 1 |
| Q5 | Calculer mediane du delai et pourcentage de retards | 1 |
| Q6 | Expliquer le nombre de lignes apres jointures | 1 |
| Q7 | Identifier et traiter les NaN apres fusion | 1 |
| Q8 | Visualiser l'evolution du chiffre d'affaires mensuel | 2 |
| Q9 | Visualiser le top 10 des categories par CA | 2 |
| Q10 | Analyser les delais de livraison par etat bresilien | 1 |
| Q11 | Analyser satisfaction client et delai de livraison | 1 |
| Q12 | Interpreter la correlation avec `review_score` | 1 |
| Q13 | Interpreter la distribution des prix | 1 |
| Q14 | Rediger la conclusion finale et les recommandations | 2 |

---

# Recommandation pour l'agent IA

Produire un notebook complet, clair et pedagogique. Le notebook doit alterner cellules Markdown et cellules de code.

Pour chaque question :

1. afficher le code necessaire ;
2. afficher les resultats ;
3. rediger une interpretation claire ;
4. sauvegarder les graphiques demandes ;
5. verifier que le code reste executable de bout en bout.

