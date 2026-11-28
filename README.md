# Ciblage d'une campagne d'appels bancaires

Auteur : **Komi EKPON**.

## Problème

Une banque appelle ses clients pour leur proposer un dépôt à terme. Un appel coûte 5 €, une souscription rapporte 50 €. Objectif : décider, avant d'appeler, quels clients contacter. On appelle si la probabilité de souscription dépasse 5 / 50 = **0,10**.

## Données

- *Bank Marketing*, UCI : https://archive.ics.uci.edu/dataset/222/bank+marketing (CC BY 4.0)
- Fichier : `data/bank-additional-full.csv` (41 188 appels, 2008-2010), inclus dans le dépôt.
- Citation : S. Moro, P. Cortez et P. Rita (2014). *A Data-Driven Approach to Predict the Success of Bank Telemarketing*. Decision Support Systems. https://doi.org/10.1016/j.dss.2014.03.001

## Installation et exécution

```bash
git clone https://github.com/Phanio/ciblage_campagne_bancaire
cd ciblage_campagne_bancaire
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab ciblage_campagne_bancaire.ipynb
```

Puis "Restart" ensuite  "Run All".

## Résultats

- Modèle retenu : **gradient boosting**, seuil 0,10 (`duration` exclue : fuite de données).
- Sur le test : **21 %** des clients appelés, **68 %** des souscriptions obtenues, **2,77 €** de profit par client contre **0,63 €** en appelant tout le monde.
- La règle « appeler si p > coût / gain » reste valable si les coûts changent.
- Limite : entraîné sur 2008-2009, le modèle prédit mal 2010 (AUC 0,66). Il faudrait le réentraîner régulièrement.

## Usage de l'IA

Je me suis appuyé sur l'IA (Claude) pour mieux comprendre certaines parties du code Python et avoir un bon format des textes du notebook.
