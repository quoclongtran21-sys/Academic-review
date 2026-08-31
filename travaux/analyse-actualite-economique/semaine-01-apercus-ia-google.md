# Revue d'article d'actualité économique — Web analytique

**Article analysé :** Agence France-Presse, « Près de 300 quotidiens français contestent le déploiement des résumés de Google faits par intelligence artificielle devant l'Autorité de la concurrence », *Le Devoir*, section Économie, 11 août 2026.

## Définition

Le sujet central de l'article est l'**Aperçu IA** (*AI Overview*), déployé par Google en France le 22 juillet 2026 : un résumé produit par le modèle Gemini, affiché en tête de page de résultats et construit à partir de contenus tiers, dont ceux de la presse. Pour l'analytique Web, cette fonctionnalité attaque la définition même de la **session** : l'interaction d'un individu avec un site, composée d'une ou plusieurs requêtes de page. L'Aperçu IA satisfait l'intention de recherche sans jamais déclencher de requête vers le site source. Aucune session, aucune page vue, aucun tag exécuté, aucun cookie déposé.

## Pertinence

La séance 2 a décrit la chaîne du *on-site tracking* : un tag s'exécute dans une page chargée par le visiteur, un cookie le reconnaît, une session est enregistrée. Cette chaîne repose sur une condition qu'on énonce rarement, parce qu'elle allait de soi : le visiteur doit d'abord arriver. L'Aperçu IA rompt cette condition en amont du tag. L'instrument de mesure reste intact, mais le phénomène qu'il mesure sort de son champ de vision.

## Importance

Les ordres de grandeur avancés autour de la saisine sont lourds : l'Arcom évalue la perte de trafic entre 33 % et 38 % sur les marchés européens où la fonctionnalité est déjà active. Le Pew Research Center mesurait de son côté, en mars 2025, un taux de clic de 8 % en présence d'un résumé IA contre 15 % en son absence.

Le problème conceptuel dépasse toutefois la perte de volume. Une baisse de sessions devient ambiguë : désintérêt de l'audience, ou réponse livrée ailleurs ? Google Analytics ne peut pas trancher, puisque la non-visite ne laisse aucune trace ; on ne mesure que les survivants. Le taux de rebond et le nombre de pages par session peuvent même *s'améliorer* pendant que l'entreprise se dégrade, l'audience restante étant plus qualifiée. C'est exactement l'avertissement « attention au contexte avant de juger » vu en classe. La session devient ainsi un indicateur *lagging* d'une décision prise ailleurs, dans une interface que l'entreprise n'instrumente pas.

## Application

Sur le Business Model Canvas d'un média, la recherche organique est un canal dont dépend directement le flux de revenus publicitaires. L'Aperçu IA coupe le lien entre ces deux blocs sans toucher à la proposition de valeur : le contenu est toujours consommé, mais la consommation est monétisée par un tiers. D'où la voie choisie par l'Apig — faute de correctif technique, on attaque le contrat, ici les engagements pris par Google en 2022 sur les droits voisins.

Pour l'analyste, la méthode de rétro-ingénierie de la séance 1 se lit à l'envers : une érosion de 35 % des entrées organiques déplace mécaniquement ce volume vers le budget payant, au CPC en vigueur. La réponse stratégique est celle annoncée pour la séance 11 : bâtir une base propriétaire et des cookies *1st-party* (infolettres, comptes, applications), des canaux où la visite appartient à l'entreprise et où le tag se déclenche de nouveau.
