#  SentixRAG : Un assistant qui a du cœur (et de la mémoire)

###  Pourquoi ce projet ?
En tant qu'enseignante, je vois chaque jour que l'apprentissage ne s'arrête pas à la porte de la classe. Mais une fois chez eux, les élèves (et leurs parents) se retrouvent souvent seuls face aux difficultés. 

J'ai créé **SentixRAG** avec une idée simple : transformer l'IA froide en un assistant capable de **comprendre le fond** (répondre avec précision grâce au RAG) mais aussi **la forme** (capter l'émotion de l'élève). Si un enfant dit *"Je n'y arrive pas, c'est trop dur"*, il n'a pas seulement besoin d'une définition, il a besoin d'encouragement.

---

##  Ce que le chatbot sait faire

Mon chatbot ne se contente pas de "deviner" la réponse. Il fait deux choses en même temps :
1. **Il fouille dans les documents (RAG)** : Il va chercher la réponse exacte dans les fichiers que je lui donne (cours, fiches, extraits). Ça évite qu'il dise n'importe quoi (les fameuses "hallucinations").
2. **Il capte l'humeur** : Grâce à l'analyse de sentiment, il sait si l'utilisateur est content ❤️, perdu 😐 ou frustré 😞.
3. **Il adapte son ton** : Il change sa manière de parler selon l'émotion détectée.

---

##  Ce qu'il y a "sous le capot"

Pour que ça tourne sans faire exploser la mémoire de Google Colab, j'ai dû faire des choix stratégiques :
* **Le cerveau (LLM)** : `Gemma-2b-it`. Petit, rapide et efficace pour le format conversationnel.
* **Le détecteur d'émotions** : `DistilCamemBERT`. Un modèle spécialisé dans les nuances de la langue française.
* **La mémoire (Embeddings)** : `Sentence Transformers` pour transformer mes textes en vecteurs mathématiques.
* **Le moteur de recherche** : Une implémentation maison de la similarité cosinus (plus fiable dans Colab qu'une base de données externe).

---

##  Comment ça marche ? 

1. **L'élève pose sa question.**
2. **Double vérification** : L'IA analyse l'émotion ET cherche les passages importants dans les documents.
3. **Le mélange** : On donne le contexte et l'émotion au modèle Gemma.
4. **La réponse** : L'assistant répond avec précision en adaptant son ton.

---

##  Ce que j'ai observé (Les vrais résultats)

###  Ce qui marche super bien :
* **La fin des inventions** : Avec le RAG, l'IA ne s'invente plus de vie, elle s'en tient aux documents.
* **Le côté humain** : Recevoir un *"Je comprends que ce soit difficile, voici une explication simple"* au lieu d'une réponse brute change tout.

###  Les galères rencontrées :
* **L'ironie** : Le sarcasme reste le point faible. Si un élève dit *"C'est génial, ma connexion a encore coupé"*, l'IA voit le mot "génial" et pense que tout va bien.
* **La mémoire vive** : Faire tourner deux ou trois modèles d'IA en même temps sur Colab, c'est un sport de haut niveau ! Il a fallu optimiser le code pour éviter les crashs.

---

##  Et après ?

Ce projet n'est qu'un début. Pour que ce soit vraiment utile en classe ou à la maison, j'aimerais :
* Créer une vraie **interface web** (avec Streamlit) pour que ce soit joli et facile à utiliser.
* Ajouter une **mémoire de conversation** pour que l'IA se souvienne de ce qu'on a dit 5 minutes avant.
* Rendre le système encore plus accessible pour les parents qui veulent aider leurs enfants mais qui ne sont pas experts du sujet.

---

##  L'équipe
* **Houleymatou Diallo** : Architecture RAG & Intégration LLM.
* **Chérif Tamba** : Analyse de sentiments & Prompts.

---

##  Note finale
On oublie souvent que derrière la technologie, il y a des gens. **SentixRAG**, c'est ma façon de mettre l'IA au service d'une éducation plus inclusive et plus attentive à l'autre.
