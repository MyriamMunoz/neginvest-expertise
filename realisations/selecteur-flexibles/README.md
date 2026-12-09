# Sélecteur de flexibles hydrauliques

*Réalisation décembre 2026 · construite avec l'IA · démo testable*

**Tester la démo** : https://myriammunoz.github.io/neginvest-candidature/realisations/selecteur-flexibles/ (ou ouvrir [index.html](index.html) dans un navigateur)

## Le besoin

Sur un catalogue de flexibles hydrauliques, un acheteur professionnel combine une norme de tuyau, un diamètre, deux embouts, une longueur et une protection. Toutes les combinaisons ne sont pas fabricables. Un configurateur qui laisse passer une combinaison impossible génère des devis à reprendre et des retours.

Conçu initialement pour un projet de site industriel, ce sélecteur est présenté ici sous une marque neutre.

## Ce que fait la démo

- **Choix guidé en 4 étapes** : norme, diamètre, embouts, puis orientation, longueur et protection
- **Règles de compatibilité appliquées en direct** : une option incompatible reste visible, grisée, avec la condition qui la rend possible (exemple : « EN 856 4SH · à combiner avec DN19 et plus », « Bride SAE 3000 · à partir de DN12 »)
- **Nettoyage automatique** : si un choix rend un choix précédent impossible, celui-ci est retiré et l'utilisateur voit pourquoi
- **Référence générée** à partir de la configuration (exemple : `FX-2SN-DN8-JICF-ORFS-D-1000`)
- **Vue compte pro** : prix net HT après remise, montants masqués car propres à chaque compte
- **Demande de devis** multi-lignes avec quantités
- **Version mobile** incluse

## Les choix produit

1. **Montrer plutôt que cacher** : l'acheteur comprend la gamme et sait quoi changer pour obtenir l'option voulue
2. **Les règles vivent dans les données** : normes, diamètres et embouts portent leurs plages de compatibilité, comme des attributs dans un PIM. Ajouter une norme ou un embout ne demande aucun changement d'interface
3. **Une référence lisible** : elle sert de pivot entre le site, le devis et la fabrication

## Transposition à un socle multi-marques

Le même modèle s'applique à toute gamme configurable : attributs et règles de compatibilité portés par le PIM, interface générique déclinée par thème de marque, devis transmis à l'OMS.

## Données utilisées

Les normes, diamètres et embouts reprennent des standards publics (EN 853, EN 856, EN 857, embouts JIC, BSP, ORFS, DIN, brides SAE). Sur un projet réel, la table de compatibilité se cale sur le catalogue et l'atelier du fabricant.

---

© Myriam Munoz 2026, reproduction ou réutilisation soumise à accord
