# Compte à rebours emailing : comment l'ajouter dans vos e-mails, quel outil choisir et quels pièges éviter (avec le détail des forfaits)

Un compte à rebours emailing, c'est une image animée insérée dans votre e-mail qui affiche le temps exact restant avant la fin d'une offre, au moment où le destinataire ouvre le message. La méthode la plus rapide pour en avoir un : créer un minuteur sur un outil dédié comme Sendtric, copier le code généré et le coller dans un bloc HTML de votre plateforme d'envoi. L'opération prend quelques minutes et le forfait gratuit couvre 10 000 vues par mois.

> **En résumé :** pour une promotion à date fixe, le forfait gratuit de Sendtric suffit dans la majorité des cas — minuteur Standard illimité dans le temps, 10 000 vues par mois, filigrane uniquement en cas de dépassement. Il faut passer au payant (Micro à 8,25 $/mois en facturation annuelle) dès que vous voulez un minuteur evergreen, des modèles ou 900 polices. Si votre besoin est un décompte différent pour chaque destinataire, le bloc « Permanent » intégré à GetResponse fait ça sans outil tiers.
> 👉 [Créer un minuteur gratuit sur Sendtric](https://sendtric.com/?via=794S6q)

## Les forfaits Sendtric en un coup d'œil

Sendtric facture à la vue (view) : chaque affichage du minuteur consomme un crédit. Voici la grille actuelle, en dollars, telle que la reflète la comparaison la plus récente disponible ; les tarifs restent à confirmer sur la page officielle avant paiement, les promotions ayant souvent une durée limitée.

| Forfait | Prix | Vues incluses | Ce qu'il ajoute | Lien |
| --- | --- | --- | --- | --- |
| **Free** | 0 $ | 10 000/mois | Minuteur Standard (date fixe), fuseau horaire, langue, lien cliquable, 1 police. Filigrane si les 10 000 vues sont dépassées | [ Essayer gratuitement](https://sendtric.com/pricing?via=794S6q) |
| **Micro** | 8,25 $/mois (facturation annuelle) | 1,8 million/an | Minuteurs « début à l'ouverture » (evergreen), 900+ polices, modèles, libellés personnalisés, image de fond personnalisée, masquage du minuteur sur Apple Mail | [ Voir Micro](https://sendtric.com/pricing?via=794S6q) |
| **Standard** | 35 $/mois (annuelle) | 12 millions/an | + minuteurs animés et verticaux, image ou message d'expiration personnalisé, fonds transparents | [ Voir Standard](https://sendtric.com/pricing?via=794S6q) |
| **Power** | 62,50 $/mois (annuelle) | 60 millions/an | + image de secours Apple Mail, minuteurs evergreen déclenchés à l'envoi, liens dynamiques, historique d'analytique complet | [ Voir Power](https://sendtric.com/pricing?via=794S6q) |
| **Enterprise** | Sur devis | Jusqu'à illimité (annuel) | + polices de marque, minuteurs multilingues, sous-comptes, API | [ Demander un devis](https://sendtric.com/pricing?via=794S6q) |

Deux arbitrages ressortent de ce tableau. Free → Micro est le saut le plus rentable : pour 8,25 $ par mois, vous débloquez les minuteurs evergreen et surtout l'option « masquer le minuteur sur Apple Mail », utile si une partie de votre liste ouvre ses e-mails sur iPhone. Au-delà, Standard et Power ne valent la dépense que si vous utilisez les options d'expiration personnalisées ou les liens dynamiques — sinon, inutile de payer pour des fonctions que vous ne toucherez pas.

## Comment ajouter un compte à rebours à un e-mail : deux méthodes

### Méthode 1 : le bloc natif de votre plateforme

Certaines plateformes intègrent un bloc compte à rebours directement dans l'éditeur, sans outil externe. C'est le cas de GetResponse, qui propose deux types : **Date fixe** (même échéance pour tous) et **Permanent** (décompte individuel qui démarre à l'ouverture du message par chaque destinataire), avec réglages de police, couleurs, bordures et libellés. Le minuteur fonctionne aussi dans les landing pages et les pop-up.

Omnnisend propose également un bloc natif, mais avec une restriction importante : il n'est disponible que sur les forfaits Standard et Pro. Les forfaits gratuit et anciens doivent passer à un forfait payant pour l'utiliser. Autre limite : le minuteur natif d'Omnisend n'accepte qu'une date de fin fixe, identique pour tous les destinataires ; pour un décompte individuel, la documentation officielle renvoie vers un bloc HTML associé à un minuteur tiers et aux balises de personnalisation.

Si votre plateforme n'a pas de bloc natif — ou si le vôtre est bridé — la méthode 2 s'applique.

### Méthode 2 : un GIF généré par un outil tiers

Sendtric, outil spécialisé dans les minuteurs pour e-mails, génère une image animée qui affiche le temps restant dès l'ouverture. La procédure officielle tient en quatre étapes :

1. Dans le tableau de bord, créez un minuteur via **Minuteries → Nouveau minuteur**, puis nommez-le (par exemple « Soldes d'été — fin le 31 juillet ») ; ce nom reste invisible pour les abonnés.
2. Dans **Configuration du Minuteur**, choisissez le type : **Standard** pour un décompte vers une date et une heure précises (le cas de la plupart des campagnes, avec fuseau horaire à régler), ou **Début à l'ouverture de l'e-mail** pour une durée relative en jours, heures, minutes et secondes.
3. Passez les cinq onglets de l'éditeur : configuration, design visuel (taille, couleurs, arrière-plan), texte et libellés (langue, unités affichées, polices), liens, et paramètres avancés. L'onglet design contient aussi l'option d'expiration : des zéros, une image personnalisée, un texte personnalisé ou rien du tout.
4. Cliquez **Enregistrer**, choisissez un alignement, puis **Copier le code**, et collez le code dans un bloc HTML de votre plateforme avant de vous envoyer un e-mail de test.

Le détail complet, captures incluses, est dans la documentation officielle : 👉 [le guide pas à pas pour créer un minuteur Sendtric](https://sendtric.com/fr/help/comment-creer-un-minuteur-de-compte-a-rebours?via=794S6q).

InboxTimer suit la même logique (GIF inséré par URL ou bloc HTML) avec un positionnement différent : 100 % gratuit, illimité, sans filigrane, avec les 64 langues et des minuteurs evergreen inclus. Attention à une erreur fréquente signalée dans sa documentation : n'importez jamais le fichier GIF lui-même dans votre e-mail, car une copie importée ne se met plus à jour. Passez toujours par l'URL ou le bloc HTML.

## Quel outil pour quel cas : le comparatif honnête

| Outil | Types de minuteur | Coût | À retenir |
| --- | --- | --- | --- |
| Sendtric | Standard (date fixe) + evergreen dès Micro | Gratuit jusqu'à 10 000 vues/mois, puis payant à la vue | Personnalisation poussée, modifiable après l'envoi, fonctionne avec toute plateforme acceptant un bloc HTML |
| GetResponse | Date fixe + Permanent (par destinataire) | Inclus dans l'abonnement GetResponse | Le seul des quatre avec un evergreen natif, mais suppose d'être client GetResponse |
| Omnisend | Date fixe uniquement (natif) | Réservé aux forfaits Standard et Pro | Pas d'evergreen natif ; renvoie vers un outil tiers pour la personnalisation individuelle |
| InboxTimer | Date fixe + evergreen | Gratuit et illimité, sans filigrane | Personnalisation plus limitée, mais aucune contrainte de volume |

Si vous êtes déjà sur GetResponse et voulez des décomptes individuels, son bloc Permanent fait le travail sans ajout. Si vous êtes sur Omnisend en forfait gratuit, le bloc natif est hors de portée et un outil externe devient la seule option. Pour tous les autres cas, le choix se joue entre un outil gratuit aux fonctions plus simples (InboxTimer) et un outil freemium plus complet (Sendtric).

## Les pièges à connaître avant d'envoyer

C'est la partie que la plupart des tutoriels passent sous silence, et pourtant c'est elle qui décide si votre minuteur affichera le bon temps.

**Apple Mail peut afficher un compte à rebours obsolète.** Le mécanisme vient d'Apple Mail Privacy Protection : le client pré-télécharge les images à distance en arrière-plan, avant même que l'abonné n'ouvre l'e-mail. Résultat, reconnu dans la documentation de Sendtric lui-même, à la réouverture d'un e-mail le minuteur peut afficher un état mémorisé plutôt que le temps restant réel. Deux parades : activer les options Apple Mail dans les paramètres avancés (le masquage du minuteur est disponible à partir de Micro, l'image de remplacement à partir de Power), et créer un nouveau minuteur pour chaque campagne.

**Créez un minuteur par campagne, même s'il ressemble au précédent.** Sendtric le recommande explicitement, avec l'option **Dupliquer** : chaque campagne garde son propre compteur de vues, et Apple Mail a moins de chances de ressortir un minuteur mémorisé depuis un e-mail précédent. Le gain est double : fiabilité d'affichage et statistiques propres à chaque envoi.

**Certaines versions d'Outlook pour Windows n'affichent que la première image du GIF.** Ce n'est pas dramatique : cette première image montre le temps restant correct au moment de l'ouverture. Le décompte ne s'anime simplement pas chez ces destinataires.

**L'animation redémarre après 60 secondes.** À chaque ouverture, Sendtric affiche d'abord un décompte de 60 secondes, puis l'animation recommence. C'est une limite technique des GIF dans les e-mails, pas un bug : un e-mail est rarement lu plus d'une minute d'affilée.

**Une erreur après l'envoi n'est pas définitive.** Vous avez fixé la mauvaise date ou fait une faute dans un libellé ? Modifiez le minuteur et enregistrez : les e-mails déjà envoyés se mettent à jour à la prochaine ouverture, puisque l'image est régénérée à chaque consultation. C'est un vrai avantage des minuteurs externes sur les éléments figés dans le code de l'e-mail.

Un dernier point sur la facturation : la pré-télécharge des images par Apple Mail consomme des vues même quand l'abonné n'a jamais ouvert l'e-mail. Sur une grande liste très « Apple », votre quota s'épuise plus vite que votre volume d'ouvertures réelles. Estimez vos vues avec cette marge avant de choisir un forfait — 👉 [la page des forfaits Sendtric](https://sendtric.com/pricing?via=794S6q) détaille les plafonds de chaque palier.

## Où le compte à rebours porte vraiment ses fruits

Selon des données citées par GetResponse (à prendre comme chiffres d'un éditeur défendant sa propre méthode, pas comme une étude indépendante), l'ajout d'un compte à rebours augmenterait les conversions de 8 à 20 % en moyenne, et les annotations Gmail — qui affichent badge d'offre, code promo et date d'expiration dans l'aperçu de l'onglet Promotions — s'accompagneraient d'un taux d'ouverture moyen pondéré supérieur d'environ 5,6 %. Parmi les cas clients de GetResponse, l'enseigne de meubles Selsey a rapporté +202 % de conversion sur ses e-mails de panier abandonné après ajout d'avis clients, et +239 % avec avis et code de réduction combinés ; la marque cosmétique Eveline Cosmetics a généré 13 000 dollars de ventes avec une seule campagne sur un mois.

Les campagnes où le minuteur a le plus d'effet, d'après les mêmes sources : ventes flash, inscriptions à des webinaires (rappels « dernière chance » et « ça commence bientôt »), lancements produit avec tarif early bird, e-mails de panier abandonné, alertes de fin d'essai gratuit, et promotions saisonnières.

Le calendrier francophone offre des échéances idéales, souvent fixées d'avance :

- **Black Friday** (fin novembre), le rendez-vous des promotions en France, Belgique et Suisse.
- **Les soldes** d'hiver et d'été (janvier et fin juin en France), dont les dates légales sont connues longtemps à l'avance.
- **French Days** (printemps et automne), avec début et fin définis.
- **Noël**, où le compte à rebours se règle sur la dernière date de commande pour une livraison avant le réveillon.
- **Fête des mères** (fin mai ou début juin en France, date mobile ; deuxième dimanche de mai au Québec).

Côté exécution, trois règles reviennent dans toutes les recommandations. La date limite doit être vraie : une fausse échéance se voit et détruit la confiance pour les campagnes suivantes. Le minuteur se place juste au-dessus ou à côté du bouton d'action, dans une structure du type titre → description → compte à rebours → CTA. Et le corps du texte précise le fuseau horaire, par exemple « jusqu'à dimanche 23 h 59 (heure de Paris) », avec un texte alternatif en français pour les lecteurs qui bloquent les images.

## Lequel choisir, au final

Le tri se fait en trois questions. Date de fin unique et liste modeste ? Le forfait gratuit de Sendtric couvre le besoin, jusqu'à 10 000 vues par mois. Besoin d'un décompte différent par destinataire avec la plateforme que vous avez déjà ? Regardez le bloc Permanent de GetResponse si vous y êtes abonné, sinon un minuteur evergreen externe. Volume important, besoin d'analytique complète, de liens dynamiques ou d'une image de secours Apple Mail ? Les paliers Standard et Power existent pour ça, mais ne montez un palier que pour une fonction que vous allez réellement activer.

Avant de cliquer sur « payer », deux vérifications de trente secondes : estimez vos vues mensuelles (taille de liste × envois par mois, majorés du pré-téléchargement Apple Mail) pour choisir entre Micro, Standard et Power, et contrôlez le tarif affiché sur la page officielle, les prix cités ici provenant d'un comparatif daté et pouvant évoluer.

👉 [Ouvrir un compte gratuit sur Sendtric et créer votre premier minuteur](https://sendtric.com/?via=794S6q)
