# Affaire 01 — Cas A

## Enquête

### Le commit

- **Hash** : `9f007a9`
- **Date** : 15 septembre 2026
- **Auteur** : elsamargierext (co-écrit avec Claude Sonnet 5)
- **Titre** : « Capacité & conflits de réservation : plus de surbooking, même en concurrent »

Trouvé avec `git log -S "CAPACITE_PAR_DEFAUT" --oneline main -- src/`. C'est le seul commit qui introduit la constante. `git log -G` confirme que sa valeur (100) n'a jamais changé depuis.

### La raison donnée

Le message de commit et le commentaire de `src/lib/reservation.ts` disent la même chose. Avant ce commit, une réservation ne vérifiait jamais la capacité du restaurant (ticket Notion « Capacité & conflits de réservation », P0). Pour les 31 % de fiches sans capacité renseignée, l'équipe a choisi un **plafond de sécurité de 100 couverts par créneau** « plutôt que de laisser passer sans aucun contrôle ».

### Pourquoi 40 couverts sont passés

Le restaurant n'a pas de capacité renseignée : le champ `capacite` (`Int?` dans `prisma/schema.prisma`) est vide. `capaciteEffective` lui attribue donc 100 couverts par défaut (`src/lib/reservation.ts:13`).

`reserverCreneau` additionne les couverts confirmés sur le créneau. Elle ne refuse que si le total dépasse 100. Avec 40 couverts, on est loin du plafond. La réservation est acceptée, et l'écran de réservation affiche même le créneau comme disponible (il utilise le même calcul).

Le code a fait exactement ce qu'il prévoyait. Le problème vient du choix d'une valeur par défaut de 100 : elle ne correspond pas à la taille réelle de ce restaurant.

### Réponse à la gérante

> Bonjour,
>
> Votre salle fait 28 places, mais votre fiche TheSpoon ne l'indique pas. Pour les restaurants dans ce cas, c'est notre équipe qui a fixé, le 15 septembre dernier, une limite par défaut de 100 couverts par créneau. Ce chiffre ne vient pas de vous, et il ne tient pas compte de la taille réelle de votre salle. Les 40 couverts de samedi à 20 h restaient sous cette limite : rien ne les a bloqués.
>
> Pour que ça ne se reproduise pas, indiquez vos 28 places sur votre fiche. Dès qu'un créneau aura 28 couverts, il sera fermé automatiquement. Nous allons aussi revoir ce réglage par défaut de notre côté.
>
> Toutes nos excuses pour la gêne.

### Recommandation pour l'équipe

1. **Court terme** : contacter les restaurants sans capacité (31 % des fiches) pour qu'ils la renseignent. Rendre ensuite le champ obligatoire à la création et à la modification d'une fiche.
2. **Le défaut de 100** : le remplacer par un choix explicite. Soit une valeur prudente, proche de la taille d'un petit restaurant. Soit une validation manuelle par le restaurant au-delà d'un seuil tant que la capacité n'est pas connue. Un défaut silencieux et généreux revient à ne pas avoir de contrôle.
3. **Visibilité** : signaler aux gérants, dans leur espace, que leur fiche utilise la capacité par défaut.
4. **Traçabilité** : quand une valeur métier est choisie arbitrairement, la documenter dans le ticket avec qui l'a validée (produit, pas seulement développement), pour pouvoir la retrouver et la remettre en question.
