# Projet Data Engineering E4 DSIA 2026-2027 - Évaluation

## 1. Contexte et objectifs

Vous allez construire, en binôme, un **moteur de recherche alimenté en continu par des données scrapées sur le web**.
Ce n'est pas un projet d'analyse : c'est un système qui collecte, stocke, indexe et répond à des requêtes.

**Compétences visées**

- Concevoir un pipeline de collecte robuste et incrémental.
- Choisir et justifier un modèle de stockage pour des données structurées ou semi-structurées.
- Construire un index de recherche et régler sa pertinence.
- Utiliser un cache et une file d'attente à bon escient.
- Faire tourner plusieurs services ensemble (Docker Compose).
- Diagnostiquer et réparer un pipeline qui casse.

**Usage de l'IA : autorisé, et même attendu.** Utilisez Claude Code, Cursor, Copilot ou ce que vous voulez, comme en
entreprise. En contrepartie, **ce n'est pas votre code qui est noté**, mais votre capacité à l'expliquer, à justifier
vos choix et à répondre aux questions lors de la présentation. Un projet parfait que vous ne savez pas expliquer aura
une mauvaise note.

## 2. Ce que vous allez construire

```mermaid
flowchart LR
    web["Sites web<br/>pages HTML paginées"]

    subgraph compose["docker compose up"]
        scrapy["Scrapy<br/>spiders + pipelines"]
        mongo[("MongoDB<br/>brut + nettoyé")]
        es[("Elasticsearch<br/>index de recherche")]
        redis_urls[("Redis<br/>URLs déjà vues")]
        redis_cache[("Redis<br/>cache des requêtes")]
        api["API FastAPI<br/>/search, /suggest"]
        front["Interface<br/>recherche + filtres"]
    end

    web --> scrapy --> mongo --> es
    scrapy <--> redis_urls
    es <--> api
    api <--> redis_cache
    front <--> api
```

*Architecture cible du projet : Mongo garde la donnée, Elasticsearch la rend cherchable.*

Scrapy collecte les pages et s'appuie sur Redis pour ne jamais retraiter une URL. Mongo conserve tout, Elasticsearch
rend tout cherchable, et l'API sert les résultats en passant par un cache Redis.

| Brique | Rôle | Exigence minimale |
| --- | --- | --- |
| Scrapy | Collecter les documents | Source paginée avec suivi de liens, gestion des erreurs (404, 429, champs absents), collecte incrémentale |
| MongoDB | Stocker la donnée de référence | Document brut ET version nettoyée, dédoublonnage par clé métier, index justifiés |
| Redis | Accélérer et coordonner | Au moins deux usages parmi : set des URLs vues, file d'URLs à traiter, cache des recherches avec TTL justifié, rate limiting de l'API |
| Elasticsearch | Rendre la donnée cherchable | Mapping explicite, analyzer adapté à la langue, recherche plain texte et filtres |
| API | Exposer la recherche | Toutes les routes API dont vous avez besoin pour votre projet |
| Interface | Montrer que ça marche | Une page : barre de recherche, résultats, filtres avec leurs compteurs. Pas de point sur la beauté du front, mais avec l'IA vous devriez pouvoir faire quelque chose de pas trop mal niveau UI |
| Docker Compose | Tout lancer d'un coup | `docker compose up` démarre l'ensemble des services sans étape manuelle |

**Fonctionnalités avancées Elasticsearch au choix** : autocomplétion, tolérance aux fautes de frappe, boost d'un champ,
« documents similaires » (`more_like_this`), surlignage des termes trouvés, recherche sémantique par embeddings (bonus).

## 3. Choisir son thème

Choisissez un domaine qui produit **du texte à chercher** : c'est ce qui rend Elasticsearch indispensable. Venez nous
voir pour valider votre projet et le domaine que vous avez choisi.

Quelques exemples de thèmes dont vous pouvez vous inspirer (toute idée originale est la bienvenue !)

| Thème | Exemples de sources | Exemple de requête utilisateur | Fonctionnalité avancée possible |
| --- | --- | --- | --- |
| Offres d'emploi et de stage tech | Welcome to the Jungle, sites carrières d'entreprises, HelloWork | « stage data engineer Paris python, télétravail » | Filtres par ville, contrat, stack ; alerte sur nouvelles offres |
| Veille d'articles tech | Blogs d'équipes tech, Hacker News, Journal du Net | « retours d'expérience kafka en production » | « Articles similaires », tri par fraîcheur |
| Recettes de cuisine | Marmiton, 750g, blogs culinaires | « plat végétarien sans gluten avec courgette » | Recherche par ingrédients inclus et exclus |
| Livres, jeux ou films | Books to Scrape, wikis, catalogues publics | « roman science-fiction voyage temporel » | Autocomplétion, tolérance aux fautes |
| Veille scientifique ou réglementaire | arXiv, Légifrance, sites publics | « retrieval augmented generation évaluation » | Facettes par auteur, année, catégorie |
| Produits e-commerce | Sites de démonstration, petits e-shops | « casque bluetooth réduction de bruit < 100 € » | Suivi des prix, comparaison entre sites |

**Règles de validation du thème**

- Au moins **une source paginée** avec au moins **100 documents**.
- Chaque document contient **du texte libre** (description, contenu, résumé), pas seulement des chiffres.
- **Le site ne bloque pas le scraping** (utilisez certaines techniques présentées dans le cours pour pouvoir contourner
  certains blocages, mais ça ne fonctionne pas avec tous). Pas de contenu derrière une connexion.

Surtout, amusez vous sur le thèmes que vous choisirez. Prenez vos passions, des sujets que vous aimez bien, etc... Le but c'est que vous ayez un réel intérêt à construire quelque chose autour de ce thème

## 4. Contraintes et exigences techniques

Ces exigences sont celles d'un vrai pipeline en production. Elles seront vérifiées lors de la présentation.

1. **Tout démarre avec une seule commande.** `docker compose up` lance Mongo, Redis, Elasticsearch, l'API et
   l'interface.
2. **Collecte incrémentale.** Relancer le scraper ne re-télécharge pas tout et ne crée pas de doublons.
   - Exemple : 1 200 offres collectées lundi, 40 nouvelles mardi. La relance de mardi télécharge 40 pages, pas 1 240.
3. **Données sales gérées.** Champs manquants, dates dans plusieurs formats, encodages, espaces parasites, doublons
   entre sources.
   - Exemple : « 12/01/2027 », « il y a 3 jours » et « 2027-01-12 » deviennent tous une date ISO.
4. **Rejouabilité.** On peut supprimer l'index Elasticsearch et le reconstruire entièrement depuis Mongo, sans
   re-scraper.
5. **Résistance au changement de source.** Le site cible change (structure HTML, nouveau champ). Votre pipeline doit
   détecter le problème (logs, compteur d'erreurs) plutôt qu'insérer silencieusement des documents vides.
6. **Mapping explicite.** Pas de mapping dynamique par défaut : chaque champ indexé a un type choisi et justifié.

## 5. Livrables

Tout est rendu dans un repo GitHub consultable en public. Vous ajouterez le lien de ce repo dans un fichier Gsheet qu'on vous partagera ultérieurement

## 6. Évaluation

La note repose sur une **présentation du projet par chaque binôme**, suivie de questions posées à l'un ou l'autre des
membres. Les deux membres d'un binôme peuvent avoir des notes différentes en fonction de leurs réponses et de leur
compréhension du projet réalisé.

PAS BESOIN DE SLIDES, vous montrez en live votre projet, rien d'autre, le reste c'est des explications de votre part ou
la réponse à des questions.

**Déroulé (15 minutes par binôme)**

1. Présentation et démo (~10 min) : explication de l'architecture, des choix techniques, démonstration de la recherche
   et de sa pertinence.
2. Questions (~5 min) : on vous posera des questions sur le projet et vos choix. Chaque membre du binôme doit pouvoir
   répondre sur l'ensemble du projet.

**Exemples de questions**

- « Que devient le mot "ingénieurs" une fois passé dans ton analyzer ? »
- « Pourquoi ce champ est-il en `keyword` ? Que se passerait-il en `text` ? »
- « Comment tu évites les doublons quand on relance le scraper ? »
- « Que se passe-t-il si Redis s'arrête ? L'API plante-t-elle ? »
- « Le site change le nom d'une classe CSS demain : comment vous en rendez-vous compte ? »

**Niveaux attendus**

| Niveau | Note | Le projet | La présentation et les questions |
| --- | --- | --- | --- |
| Insuffisant | moins de 10 | Le pipeline ne tourne pas de bout en bout, ou une brique manque | Tu ne sais pas expliquer les choix techniques et les technos |
| Socle | 10 à 12 | Pipeline complet lancé avec `docker compose up` : scraping, stockage dans Mongo, indexation dans Elasticsearch, recherche plain texte depuis l'interface | Tu sais expliquer le rôle de chaque brique et le parcours d'une donnée, du site web jusqu'au résultat de recherche |
| Intermédiaire | 13 à 16 | En plus du socle : collecte incrémentale sans doublons, données nettoyées, mapping explicite, filtres, Redis réellement utile (cache ou URLs déjà vues) | Tu sais justifier tes choix (types des champs, clé de dédoublonnage, durée du cache) |
| Avancé | 17 à 20 | En plus de l'intermédiaire : reconstruction de l'index depuis Mongo sans re-scraper, détection des changements de source, au moins une fonctionnalité avancée d'Elasticsearch (autocomplétion, tolérance aux fautes, « similaires », surlignage) | Tu maîtrises tout le projet et sais dire ce qui casserait dans un cas donné et comment le corriger en théorie. Tu connais les limites de ce que tu as construit |

Un projet techniquement complet dont une personne du binôme ne sait pas expliquer le code et les choix plafonne pour
cette personne au niveau de 10-12.

## 7. FAQ

**Peut-on vraiment tout faire générer par l'IA ?** Oui. Mais chaque ligne générée est une ligne que vous devrez savoir
expliquer lors de la présentation. Utilisez l'IA pour aller plus vite, pas pour ne pas comprendre.

**Peut-on travailler seul ou à trois ?** Non, uniquement en binôme.

**Le site que je voulais scraper bloque mes requêtes. Que faire ?** Réduisez la cadence (`DOWNLOAD_DELAY`,
`AUTOTHROTTLE`), faites une sélection aléatoire de `USER_AGENTS` à chaque requête. Si ça bloque toujours, changez de
source : certains sites ont des bloqueurs trop puissants pour être bypassés.

**Peut-on ajouter un dashboard ou un frontend stylé ?** Oui, c'est toujours bien de soigner l'affichage de sa web app,
surtout si vous voulez montrer ça lors d'entretiens pour des stages. Mais n'oubliez pas de mettre aussi du temps dans
la pertinence de la recherche.

**Peut-on utiliser PostgreSQL en plus de Mongo ?** Oui si c'est justifié et que vous savez expliquer pourquoi.

**Combien de documents faut-il ?** 100 minimum, si vous en avez plus c'est encore mieux, mais faites attention à votre
machine et aux ressources que vous avez.
