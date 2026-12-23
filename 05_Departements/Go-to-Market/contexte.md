# contexte.md : comment vous prospectez

> Le profil de prospection. `02_Contexte/` dit qui vous êtes, ce que vous vendez, qui vous visez et comment vous parlez : ce fichier ne le recopie pas, il le traduit en critères de prospection (scoring, personas par taille, signaux, canaux, garde-fous). Le niveau opérationnel (décisionnaires par taille, requêtes booléennes, mots-clés d'exclusion) vit dans `Ciblage/`. Tous les skills du module GTM lisent ce fichier avant d'agir ; aucun ne contient de donnée sur vous. Rempli par `installer-gtm` ("Installe ma prospection"), une question à la fois. Pour changer une chose : modifier la ligne. Tant qu'il reste un crochet `[...]` dans les sections 2 et 3, l'OS n'est pas installé. Les exemples en commentaire `<!-- ex : ... -->` ne sont pas des valeurs par défaut : un champ inconnu reste vide, jamais inventé.

## 1. Offre et preuves

Source : `02_Contexte/Offer-Positioning.md` (rempli par le second cerveau). Les champs ci-dessous ne servent que si ce fichier est vide ; sinon ils restent vides, on ne recopie pas.

- Ce que vous vendez, en une phrase dite à l'oral : "Je trouve les techniciens que votre annonce n'attire pas, pour les usines de Normandie et du Grand Ouest."
- Le problème que ça règle, dans les mots du client : "Un poste technique ouvert depuis plusieurs semaines et les candidatures ne viennent pas." (formule du profil LinkedIn)
- Format et prix : recrutement au poste, du cadrage à la prise de poste. [à valider : honoraires, échéancier, garantie ?]
- Preuve 1 (client, résultat, chiffre) : Philippe Joye, direction d'usine agroalimentaire : dix ans de collaboration avec Progressis, "une dizaine de profils techniques" (recommandation LinkedIn, 2021-08-27)
- Preuve 2 et preuve 3 : Progressis, 80 salariés et 140 entreprises (profil LinkedIn) / [à valider : un recrutement mené par Agilemploi, avec le poste, la durée et l'accord du client ?]
- Ce que vous ne faites pas (pour couper court en appel) : [à valider : pas d'intérim, pas de poste hors industrie ?]

## 2. Client idéal (ICP) en 3 couches, scoring sur 100

Source pour la cible : `02_Contexte/Clients-Problems-and-Messages.md` (secteurs, tailles, postes, problèmes dans leurs mots). Ici, sa traduction en grille de points : c'est cette grille que `qualifier-liste` applique.

Le score sert à trier : un compte sous le seuil est écarté, un compte entre deux est appelé en dernier. Les pondérations de ce fichier sont adaptées à Agilemploi (50 / 0 / 50). `qualifier_liste` applique ce barème et écrit `score_icp` et `tier`.

### Couche 1 : firmographique (50 points, barème adapté)

| Critère | Valeur cible | Points si exact | Points si adjacent | Sinon |
|---|---|---|---|---|
| Secteur | Mécanique, usinage, chaudronnerie, plasturgie, agroalimentaire, équipements industriels. Adjacent : logistique, imprimerie, bureaux d'études techniques | 20 | 10 | 0 |
| Effectif | 20 à 200 salariés. Adjacent : 10 à 19, ou 201 à 500 | 12 | 6 | 0 |
| Zone géographique | Orne, Sarthe, Calvados, Eure. Adjacent : Manche, Mayenne, Seine-Maritime, reste du Grand Ouest | 12 | 6 | 0 |
| Organisation du recrutement | Aucun recruteur dédié sur le site. Adjacent : un RH généraliste seul | 6 | 3 | 0 |

### Couche 2 : technographique (0 point, couche neutralisée)

| Critère | Valeur cible | Points si présent | Neutre | Sinon |
|---|---|---|---|---|
| Outil ou stack qui rend votre offre pertinente | sans objet : l'offre ne dépend d'aucun outil | 0 | 0 | 0 |
| Outil concurrent en place | sans objet | 0 | 0 | 0 |

Adjacent = un cran à côté de la cible. Les 20 points de la couche 2 sont répartis à parts égales entre les couches 1 et 3, parce qu'aucun logiciel ne dit si un atelier manque d'un technicien.

### Couche 3 : comportementale (50 points, barème adapté)

| Critère | Points |
|---|---|
| Signal prioritaire n°1 de la section 4, daté de moins de [60] jours | 20 |
| Signal prioritaire n°2 à n°5, daté de moins de [60] jours | 13 |
| Deux signaux ou plus qui s'empilent | 12 |
| Engagement direct avec vous (commentaire, réponse passée, présent à un de vos events) | 5 |

### Tiers (modifiables)

| Tier | Score | Ce qu'on en fait |
|---|---|---|
| A | [75] à 100 | contact cette semaine, message écrit à la main, téléphone en priorité |
| B | [55] à [74] | séquence multicanal standard |
| C | [35] à [54] | nurturing, pas de téléphone |
| D | sous [35] | exclu, colonne `exclu = oui` |

### Exclusions (jamais dans une liste, quel que soit le score)

- B2C : non, ne pas exclure un fabricant parce qu'il vend aussi aux particuliers. Exclure les commerces et les services aux particuliers sans atelier.
- Concurrents (nommer) : BlueDocker, Nextep HR, Randstad, Michael Page, et tout cabinet de recrutement ou agence d'intérim
- Secteurs exclus : intérim, organismes de formation, secteur public. [à valider : le bâtiment ?]
- Tailles exclues, autres : moins de 10 salariés sauf maintenance itinérante, plus de 1 000 salariés, groupes avec une équipe de sourcing interne

## 3. Personas : ATL, BTL et comité d'achat

Source pour qui ils sont : `02_Contexte/Clients-Problems-and-Messages.md`. Ici, le résumé en dix lignes ; le détail par tranche d'effectif dans `Ciblage/decisionnaires-par-taille.md`. ATL (above the line) : la personne qui signe et porte le résultat. BTL (below the line) : celle qui vit le problème tous les jours et devient votre champion. On contacte les deux, avec un angle différent. `trouver_personnes` cherche ces titres ; `cold-email` et `cold-call` adaptent le message.

### ATL : le décideur

- Titres à chercher : gérant, président, directeur général, directeur de site, directeur industriel
- Ce qui l'empêche de dormir : des commandes que l'atelier ne peut pas sortir faute de technicien. [à valider avec vos clients]
- Ce qu'il mesure : la production livrée, la marge, les heures supplémentaires
- Angle d'approche : le coût du poste vide et la date à laquelle il doit être tenu
- Canal qui marche le mieux : téléphone, puis email. [à valider]

### BTL : celui qui vit le problème

- Titres à chercher : responsable de production, responsable maintenance, responsable RH, responsable SAV
- Ce qu'il vit au quotidien : il couvre le poste vacant lui-même et trie des candidatures le soir. [à valider avec vos clients]
- Ce qu'il mesure : le TRS, les pannes, les astreintes
- Angle d'approche : le métier : la machine, les horaires, l'autonomie demandée
- Canal qui marche le mieux : téléphone, puis LinkedIn. [à valider]

### Comité d'achat chez vos clients

| Rôle | Qui c'est chez vos clients (titre) | Ce qu'il attend de vous | Poids dans la décision |
|---|---|---|---|
| Champion (porte le sujet en interne) | Responsable de production ou de maintenance | Quelqu'un qui comprend le poste | [ ] |
| Décideur économique (signe) | Dirigeant ou directeur de site | Un coût clair et une garantie | [ ] |
| Utilisateur (vit le résultat) | Chef d'équipe, tuteur | Une personne qui tient le poste et s'intègre | [ ] |
| Évaluateur (technique, achats, juridique) | RH ou comptable | Un contrat court, une facturation lisible | [ ] |
| Bloqueur possible | Siège du groupe, agence d'intérim en place | Le respect des accords existants | à surveiller |

Dans une TPE, décideur et champion sont souvent la même personne : ne remplir que les lignes qui existent vraiment.

## 4. Les 5 signaux prioritaires

Un signal dit "c'est le bon moment". Choisir cinq signaux parmi ces dix, les classer, dire pourquoi chacun compte pour votre offre. `detecter-signaux` ne surveille que ceux-là. Les trois derniers (visite de profil, abonnés de la page, a publié) demandent Sales Navigator et coûtent le prix de l'abonnement : ce sont les moins chers à mettre en place.

| Signal | Ce que c'est | Fenêtre utile | Verbe |
|---|---|---|---|
| Changement de poste | un décideur arrive dans une nouvelle fonction | jours 14 à 45 (pic), jusqu'à 90 | detecter_signal |
| Levée de fonds | budget neuf, plan de croissance | semaines 2 à 4 (pic), jusqu'à 8 ; Série C et plus : semaines 5 à 12 | detecter_signal |
| Recrutement | une offre ouverte sur un poste lié à votre offre | jours 14 à 30 après publication, frais 60 jours | scraper_offres_emploi |
| Événement | salon, conférence, webinaire, live où votre cible est | 7 jours avant à 7 jours après | scraper_engagement |
| Techno | adopte ou abandonne un outil lié à votre offre | jours 0 à 30 (pic), frais 60 jours | detecter_techno |
| Engagement contenu | like, commentaire sur votre sujet | jours 0 à 7 (pic), frais 30 jours | scraper_engagement |
| Concurrents | engagement sur leurs posts (7 jours), avis négatif (60 jours), client identifié (permanent), pub active (tant qu'elle tourne) | selon le cas | scraper_engagement, scraper_pubs, detecter_techno |
| Visite de profil | quelqu'un de votre cible a consulté votre profil LinkedIn | jours 0 à 7 après la détection, frais 30 jours | construire_requete_salesnav, trouver_personnes |
| Abonnés de la page | quelqu'un de votre cible suit votre page entreprise | jours 0 à 2 pour un nouvel abonné | construire_requete_salesnav, trouver_personnes |
| A publié | quelqu'un de votre cible a publié sur LinkedIn ce mois-ci : joignable, et son post donne l'accroche | jours 0 à 7 après le post | construire_requete_salesnav, trouver_personnes |

| Rang | Signal choisi | Pourquoi il compte pour cette offre | Fraîcheur max |
|---|---|---|---|
| 1 | Annonce technique ouverte depuis plus de 30 jours, ou republiée | Le besoin est écrit, et l'annonce seule n'a pas suffi | 60 jours |
| 2 | Rencontre dans un réseau du territoire | La confiance existe avant l'appel | 30 jours |
| 3 | Investissement, extension, nouvel actionnaire industriel | De nouveaux équipements demandent des techniciens | 90 jours |
| 4 | Entreprise qui prenait des alternants au CFA de Damigny | Fermeture annoncée pour la rentrée 2026 : la relève vient de plus loin | jusqu'à la rentrée 2027 |
| 5 | Nouveau directeur de site ou responsable de production | Il découvre les postes vacants en arrivant | 90 jours |

## 5. Canaux et volumes

Les plafonds absolus sont dans `05_Departements/Go-to-Market/GARDE-FOUS.md`, le choix technique (LinkedIn via Unipile ou Lemlist) dans `05_Departements/Go-to-Market/OUTILS.md`. Ici, ce que vous voulez faire chaque semaine.

| Canal | Actif | Volume par semaine | Rôle dans la séquence |
|---|---|---|---|
| LinkedIn (invitations et messages) | oui | 15 invitations | premier contact quand le numéro manque |
| Email | oui | 15 emails | trace écrite, le jour de l'appel |
| Téléphone | oui | 2 sessions d'une heure | premier contact, réservé aux tiers A et B |

- Nouveaux prospects entrés en séquence par semaine : 15 (recommandation, tenable seul). [à valider]
- Rendez-vous visés par semaine : [à valider : combien ?]
- Séquence de référence, multicanal : LinkedIn J0, email J+2, email J+5, LinkedIn J+7, téléphone J+9 à J+12 (détail dans `10_Skills/cold-call/ressources/sequence-multicanal.md`). Email seul : 3 emails au plus (J0, J+3, J+10). Jamais plus de 3 relances après silence, tous canaux confondus. Variante voulue : [ ]
- Jours et heures d'envoi : [ ] <!-- ex : mardi à jeudi, 8h30 à 11h et 14h à 17h -->

## 6. Voix

Source : `02_Contexte/Tone-and-Voice.md` et `01_About-Me/anti-ai-voice.md`. Ici, seulement ce qui est propre à la prospection.

- Tutoiement ou vouvoiement en prospection : [vouvoiement] <!-- défaut : vouvoiement -->
- Longueur d'un premier message : 300 caractères en invitation LinkedIn, 80 à 120 mots par email
- Trois expressions à vous, qu'on entend quand vous parlez : "un premier regard sur le marché candidat", "un partenaire recrutement de proximité", "recruter, former, fidéliser"
- Mots et tournures interdits : "CVthèque", "talents", "garanti". [à valider]
- Signature d'email (nom, fonction, une ligne de preuve) : Jean-Luc Connan, Agilemploi, recrutement de profils techniques pour l'industrie

## 7. Garde-fous propres à vous

Les règles générales sont dans `05_Departements/Go-to-Market/GARDE-FOUS.md`. Ici, ce qui ne s'applique qu'à vous. Une ligne vide vaut mieux qu'une ligne fausse.

- Clients actuels et passés à ne jamais contacter (domaines ou entreprises) : les dix références du site reçoivent un appel personnel, jamais une séquence. [à valider : la liste des clients en cours]
- Partenaires, apporteurs d'affaires, investisseurs : Essor MPI Orne-Est, Chance, Communauté urbaine d'Alençon, IUT d'Alençon (source : page d'accueil du site)
- Listes ou fichiers à croiser avant tout envoi (chemin) : [ ] <!-- ex : 05_Departements/Go-to-Market/Listes-prospection/ne_plus_contacter.csv -->
- Zones ou pays exclus : [ ]
- Limite de volume plus basse que le défaut : [ ] <!-- ex : 15 invitations par jour, compte LinkedIn récent -->
- Sujets, angles ou mots à ne jamais utiliser en message : la fermeture du CFA présentée comme une aubaine, le nom d'un ancien employeur comme fichier de contacts
- Qui valide avant envoi si ce n'est pas vous : [ ]

## 8. Précisions libres

Ce qui ne rentre pas au-dessus et que Claude doit savoir avant d'agir : saisonnalité, événement à venir, campagne en cours ailleurs, compte LinkedIn qui sort d'une restriction, changement d'offre prévu.

- Un contrat de recrutement signé prend du temps de chasse. Baisser le volume de prospection à 5 entreprises par semaine pendant une mission, sans l'arrêter.

Rempli le : 2026-12-23, à partir de sources publiques. Dernière revue : [à valider]. À relire à chaque changement d'offre, de cible ou de canal.
