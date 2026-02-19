
# Analyse - Avidan Benguigui

## Intro
### Why performance is important
L'optimisation est l'ensemble des techniques et outils visant un objectif précis, basés exclusivement sur des données et non sur du ressenti. Elle consiste à partir d'une base mesurable pour atteindre un objectif clair et vérifiable.
La performance web a un impact direct sur tous les aspect d'un site : 
- le business -> une page lente entraine un taux de rebond élevé -> moins de conversions -> baisse du CA
- le SEO -> Google favorise les pages respectant les Core Web Vitals (LCP, INP, CLS). Une baisse des performances entraine une perte d'indexation, donc de traffic et du CA.
- Infrastructure -> le choix de l'hébergeur, de la localisation du VPS, du modèle ( monolithe / microservice )

## Hypothesis
### What is wrong with the application
À partir de l'analyse du code et des premiers test, plusieurs problèmes osnt identifiés : 
- Gros problème lié aux médias -> format pas optimisé (JPG), à remplacer par des formats plus moderne WebP / AVIF. Absence de lazy loading, toutes les images chargent en même temps. Images affichées en w-full avec hauteur 640px -> poids total élevé vu le nombre d'images de la page.
- Problème de quantité -> Absence de pagination, plus le carousel sera chargé et plus la page sera volumineuse, donc prendra du temps à charger. Le poids du HTML va augmenter, le nombre d'images également donc le temps de rendu sera plus long.
- Problème backend -> Boucle sur item.files -> 121x la même requête doctrine.
- Absence de cache -> Les mêmes données doivent être chargées à chaque requête.
- SEO -> utilisation de |raw peut entrainer un risque. L'indexation de la page est bloquée. Absence de meta description. Absence d'attribut alt sur les images. Absence de lang sur l'attribut <html> et de <meta name="viewport">. 

## Tests and measurements
### What metrics confirm your hypothesis
Lighthouse : 
    - Performance 66
    - Accessibilité : 84
    - Bonnes pratiques : 96
    - SEO : 36
Core Web Vitals : 
    - First contentful Paint : 0.8 s
    - Largest Content Paint : 23.1 s (très élevé)
    - Total blocking Time : 270 ms
    - CLS : 0.002
    - Speed Index : 0.9 s
Backend : 
    - Profiler -> 164 requêtes
    - 121x la même requête SQL -> boucle

Ces métriques confirment donc : 
    - Images trop lourdes
    - Absences de dimensions fixes
    - Problèmes SEO majeurs
    - Relation frontend-backend mal configuré pour l'affichage.

### What tools you will use to measure/test
Outils frontend : 
LightHouse
Chrome devtools (Network / Performance)

Outils backend :
Symfony Profiler
EXPLAIN ANALYSE sur PostgreSQL

## Solutions
### what immediate programming solutions could fix the application
Optimisation des images :
    - Conversion en Webp/AVIF avec <picture> en fallback
    - Ajout de lazy loading sur toutes les images sauf la première
    - Ajour d'attributs width et height
    - fetchPriority="high" pour l'image LCP

Pagination :
    - Mise en place d'un LIMIT OFFSET
    - Réduction du nombre d'éléments affichés
    -> Réduction du poids HTML et du nombre d'images chargés

Requêtes :
    - Mise en place d’index
    - Préchargement des relations
    -> Baisse drastique du nombre de requêtes.

Cache : 
    - Mise en place dans les headers HTTP Symfony
    - Utilisation de REDIS

SEO : 
    - Supprimer le noindex pour permettre à Google d'indexer les pages
    - Ajout de meta-description
    - AJout de lang="fr"
    - AJout de <meta name="viewport">
    - Ajout de alt aux balises images
    - Supprimer | raw -> remplacer par striptags

Accessibilité : 
    - Couleurs d'arrière plan ne sont aps assez contrastéss

## conclusion
### new measurements to confirm your solutions
Mesures du nouveau test lighthouse :
    - Performance : 90 (+24)
    - Accessibilité : 96 (+12)
    - Bonnes pratiques : 100 (+4)
    - SEO : 45 (+9)

Core Web Vitals : 
    - FCP : 0,5 s (-0.3s) -> plus rapide
    - LCP : 2.1 s (-21s) -> amélioration majeure
    - CLS : 0.016 -> légère amélioration
    - Total blocking Time -> 110 ms -> amélioration
    - Speed index -> 0.6 s

Ces nouvelles mesures montrent que les actions portées sur le frontend ont eu un effet direct sur es Core Web Vitals.

### what could be done in the future to improve the performances again
Optimisation des médias :
    - Moderniser les formats
    - Éviter le w-full des images.
Mise en place d'un cache
Activer Blotli/Gzip pour compresser le texte.
Seo : 
    - Débloquer l'indexation
    - Ajouter des liens explorables
Infrastructure : 
    - Choisir la localisation du CDN en fonction de la majorité des clients pour réduire la distance, et donc la latence.

Pour finir, les modifications apportées ont clairement améliorés les performances de la page /carousel. Les principaux axes d'amélioration ont été explorés, mais il reste encore des leviers pour rendre la page plus performante. 