# Classification de produits alimentaires

Ce projet présente deux notebooks pour la prédiction du score NOVA de produits alimentaires à partir de textes :  

- **`t3_classifier_produits.ipynb`** : Utilise des méthodes classiques de classification (Naive Bayes et Régression Logistique) avec Scikit-learn.  
- **`t1_classification_nova.ipynb`** : Utilise des modèles encodeurs de type Transformer (BERT-base-uncased et un encodeur multilingue).  

Les performances obtenues montrent que **BERT-base-uncased offre les meilleurs résultats**, mais l’écart avec les autres méthodes n’est pas très important. Pour plus de détails sur les métriques et l’analyse des erreurs, consultez les notebooks respectifs.


## Jeux de données

Le corpus de textes contient trois partitions :  

- **Entraînement** : `data/t1_nova_train.json`  
- **Validation** : `data/t1_nova_dev.json`  
- **Test** : `data/t1_nova_test.json`  

Chaque fichier contient des textes de produits alimentaires et leur score NOVA associé.

## Méthodologie

Nous avons utilisé quatre approches pour comparer les performances de classification :

1. **Naive Bayes (NB)**  
   - Classificateur bayésien multinomial classique  
   - Prétraitement : tokenisation simple, vectorisation TF-IDF  

2. **Régression logistique (LR)**  
   - Classificateur linéaire  
   - Prétraitement similaire à NB  
   - Vectorisation TF-IDF et normalisation  

3. **BERT-base-uncased**  
   - Modèle pré-entraîné `bert-base-uncased` de Hugging Face  
   - Tokenisation fournie par le tokenizer officiel  
   - Fine-tuning sur les données d’entraînement  
   - Plongements de mots intégrés au modèle  

4. **Modèle encodeur multilingue**  
   - Choix du modèle `bert-base-multilingual-uncased`  
   - Tokenisation adaptée au modèle  
   - Fine-tuning sur les données d’entraînement  
   - Comparaison avec BERT pour évaluer la robustesse multilingue  

## Prétraitement et tokenisation

- **NB / LR** :  
  - Nettoyage minimal des textes (minuscules, suppression ponctuation si nécessaire)  
  - Vectorisation TF-IDF  

- **Transformers (BERT / multilingue)** :  
  - Tokenisation par le tokenizer officiel du modèle  
  - Texte mis en minuscules pour BERT (`bert-base-uncased`)  
  - Fine-tuning directement sur les plongements de mots générés  


## Analyse des résultats

Pour chaque approche :  

- Mesurer la **précision**, le **recall**, le **F1-score**  
- Comparer les modèles entre eux  
- Identifier les erreurs fréquentes et les types de textes où les modèles échouent  
- Discuter des différences entre les méthodes classiques (NB, LR) et les modèles Transformers  

L’objectif est de comprendre :  

- Les avantages de l’apprentissage profond pour la classification de texte  
- L’impact du choix du modèle pré-entraîné  
- La robustesse des modèles aux données multilingues ou variées  

## Conclusion

Ce projet permet de :  

- Mettre en pratique des techniques de NLP et d’apprentissage automatique en Python  
- Comparer des méthodes classiques et avancées  
- Interpréter les performances des modèles pour des tâches de classification de texte réelle  

