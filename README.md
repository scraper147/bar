# Admin Agri-Garden

Application d'administration des caisses. Le menu principal a un module par activité, chacun avec ses onglets :

- **Bar** : Catalogue, Bilan, Paramètres (Caisse Bar).
- **Chlorophylle Night** : Catalogue, Stock (comptage par événement), Bilan (Caisse Soirée).
- **Gestion sapin** : Catalogue, Offres, Stock, Caisse, Commandes, Factures, Livraisons, Bilan, Résumé de ventes, Historique de vente, Ticket (Caisse Sapins).
- **Paramètres**.

Chaque Bilan et chaque Catalogue ne montre que sa caisse : un fichier d'une autre caisse est refusé avec un message qui indique où l'ouvrir.

L'accueil propose aussi des liens vers les applications des caisses (Bar, Soirée, Sapins).

Elle s'installe sur un PC ou une tablette (Chrome / Edge) et fonctionne hors ligne. La publication du catalogue demande internet.

## Mise en ligne sur GitHub Pages (une seule fois)

1. Sur https://github.com, cliquez sur **New** :
   - Repository name : `admin`
   - Cochez **Public**
   - **Create repository**
2. Cliquez sur **uploading an existing file** et glissez **tout le contenu** du dossier : `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` et le dossier `icons`.
3. **Commit changes**.
4. **Settings → Pages** : Source **Deploy from a branch**, branche **main**, dossier **/ (root)**, **Save**.
5. Après 1 à 2 minutes, l'app est à l'adresse https://scraper147.github.io/admin/

⚠️ Une fois les appareils installés, ne renommez plus le dépôt.

## Installation sur un appareil

1. Ouvrez https://scraper147.github.io/admin/ dans **Chrome** (ou Edge).
2. Menu **⋮ → Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. Lancez **« Admin »** depuis l'icône.

## Publier le catalogue depuis n'importe quel appareil

### Une seule fois par saison : la clé chiffrée

1. Dans l'app : **Paramètres → Préparer la clé chiffrée**.
2. Créez le jeton GitHub (lien dans l'app) :
   - type **Fine-grained token**, expiration : fin de saison ;
   - Repository access : **Only select repositories** → `bar`, `sapin`, `soiree`, `admin-donnees` et `ventes` ;
   - Permissions → Repository → **Contents : Read and write**. Rien d'autre.
3. Donnez un **nom** à la clé (ex. « Admin saison 2026 », pour la reconnaître ; il n'est pas secret), collez le jeton, choisissez une **phrase de passe de 4 à 5 mots**, cliquez **Chiffrer et ajouter le jeton**. La section **Clés chiffrées** liste les clés avec leur nom (**Renommer**, **Retirer** : une clé préparée sur l'appareil est effacée ; une clé installée dans l'app est seulement ignorée sur cet appareil, « Les remettre » l'annule — pour l'enlever de toutes les tablettes, demandez à Claude ; pour la rendre inutilisable, supprimez le jeton sur GitHub) ; le test d'accès indique quelle clé ouvre chaque dépôt.
4. Envoyez le texte chiffré à Claude : il le place dans `index.html` (constante `CLE_CHIFFREE`). Redéposez `index.html` et augmentez le cache de `sw.js`.

Ni le jeton ni la phrase ne sont dans le code : seule la version chiffrée y est, illisible sans la phrase.

### Sur chaque appareil

**Paramètres → Phrase de passe admin → Déverrouiller.** Ensuite, dans l'onglet **Catalogue** du module (Bar, Chlorophylle Night ou Gestion sapin) : **Publier la version N**.
**Verrouiller cet appareil** efface le jeton de l'appareil.

### Ajouter un deuxième jeton

Si un dépôt est couvert par un autre jeton, préparez une clé de plus dans **Paramètres → Préparer une clé chiffrée**, avec **la même phrase de passe**. Les clés s'ajoutent (elles ne se remplacent pas). Envoyez le texte à Claude, qui l'ajoute dans `index.html` (`CLES_SUPP`). Au déverrouillage, l'app ouvre tous les jetons et choisit pour chaque dépôt celui qui y a accès (**Tester l'accès aux dépôts** indique « jeton 1 », « jeton 2 »).

Plus simple quand c'est possible : modifier le jeton existant sur GitHub (**Edit**) pour lui ajouter le dépôt ; aucune nouvelle clé n'est alors nécessaire.

### En cas de perte d'un appareil ou de fuite de la phrase

Supprimez le jeton sur GitHub (Settings → Developer settings → Personal access tokens), puis refaites une clé chiffrée avec un nouveau jeton et une nouvelle phrase.

## Bar › Paramètres : raccourci article

Activez **« Activer le raccourci article »** et choisissez un article du catalogue du bar : sur la caisse, un bouton avec son nom remplace « + Article libre » (l'article libre reste dans le menu ⋮). Le réglage fait partie du catalogue : cliquez sur **Publier la version N** (en haut) pour l'envoyer aux caisses. Si l'article choisi est masqué ou supprimé dans le catalogue, la publication est bloquée avec un message : choisissez-en un autre ou désactivez le raccourci. Les caisses Bar l'appliquent après leur mise à jour.

## Bar › Offres (happy hour, prix promo)

**+ Nouvelle offre** ouvre un assistant en 4 étapes (1 Sur quoi ? · 2 Quelle remise ? · 3 Quand et où ? · 4 Nom et vérification), avec Suivant / Retour ; chaque étape est vérifiée avant de passer à la suivante, un nom est proposé à la fin et le récapitulatif permet de revenir à une étape (« Modifier »). Modifier une offre existante ouvre directement le récapitulatif. En résumé : donnez un nom (affiché sur la tablette), choisissez **sur quoi** : « Des articles ou catégories » (onglets des catégories, tuiles d'articles à toucher, interrupteur « Toute la catégorie », résumé « Choisi : … » avec × pour retirer ; mélange permis) ou **« Tous les articles »** (articles visibles du catalogue, pas les articles libres), puis la remise : **montant en moins**, **pourcentage** (100 % = offert) ou **prix fixe**. L'aperçu montre le prix avant → après. Avec **« X achetés, Y offerts »** (ex. 3 achetés, 1 offert), chaque fois que X + Y articles visés sont dans le panier, les Y moins chers sont offerts ; sur plusieurs articles, une catégorie ou tous les articles, choisissez **« Mélange permis »** (2 Duvel + 2 Jupiler → 1 Jupiler offerte) ou **« Même article seulement »** (il faut 4 fois le même article). Points de vente : Tous ou certains. Période et plage horaire facultatives (une journée va de 6 h à 6 h : « le 12/12 » couvre la nuit jusqu'à 6 h ; une plage peut passer minuit, fin à 00:00 = minuit). Chaque offre peut être modifiée, dupliquée, désactivée ou supprimée.

Les offres font partie du catalogue du bar : cliquez sur **Publier la version N** **avant la soirée** (les tablettes doivent avoir installé ce catalogue). Si plusieurs offres touchent un article, le prix le plus bas gagne ; une offre qui ne baisse pas le prix est ignorée. Masquer ou supprimer un article ou une catégorie utilisé par une offre bloque la publication avec un message vers Bar › Offres.

Dans le **Bilan du bar**, la section **Offres** donne par offre les articles vendus, le chiffre d'affaires et la remise accordée (par point de vente). Le CSV ajoute `bilan-offres_….csv`.

## Bar › Paramètres : gestion de caisse

**« Activer la gestion de caisse »** : les tablettes demandent le fond de caisse à l'ouverture et proposent Retrait, Ajout et Décompte final dans le menu ⋮ (part avec la prochaine publication du catalogue). Dans le Bilan du bar, la section **Caisse** montre par point de vente : fond, ventes cash, ajouts, retraits, attendu, compté et écart (vert si 0), avec les mouvements dépliables et les mentions « Fond non saisi », « Décompte non fait », « Ventes après le décompte ». Le CSV ajoute `bilan-caisse-bar_….csv`.

Les nouveaux fichiers de ventes du bar couvrent une journée de 6 h à 6 h (« Soirée du JJ/MM (de 6 h à 6 h) ») : « Charger les ventes » ne prend alors que le fichier du jour choisi.

## Chlorophylle Night › Offres et Paramètres

Mêmes écrans que pour le Bar, pour les **boissons** de la soirée (en cases) :

- **Offres** : même assistant en 4 étapes. Les remises sont **Cases en moins**, **Nombre de cases fixe** (0 = offerte) ou **X achetés, Y offerts**. Il n'y a pas de choix de point de vente : l'offre vaut pour toutes les caisses Boissons. Une soirée va de midi à midi.
- **Catalogue** : une boisson peut être à **0 case** (« offerte », par exemple l'eau). L'app soirée doit d'abord être mise à jour (consigne `prompt-soiree-boisson-0-case.md`) avant de publier une boisson à 0 case.
- **Paramètres › Raccourci article** : une boisson en bouton « + … », toujours visible dans la caisse Boissons.
- **Publication** : les deux partent avec « Publier la version N » du catalogue Chlorophylle Night.
- **Bilan** : la section **Offres** montre les boissons servies en offre, les cases barrées, les cases offertes et leur valeur.
- **App soirée** : elle doit être mise à jour avec la consigne `prompt-soiree-offres-raccourci.md`.

## Plusieurs tablettes sur un même point de vente

Depuis la v68, les bilans (Bar, Sapins), le Résumé de ventes, le Stock, les Factures, les Livraisons, les Offres et la Caisse comptent **un fichier par tablette et par jour**. Deux tablettes sur le même stand s'additionnent. Pour une même tablette et un même jour, seul le fichier le plus récent compte. La tablette est reconnue par son identifiant (`appareil` dans le fichier, sinon la fin du nom du fichier `AAAA-MM-JJ_<pdv>_<nom>_<appareil>.json`).

## Bilan depuis le dépôt des ventes

Les caisses envoient leurs exports dans le dépôt privé `ventes`. Le Bilan peut les lire directement :

1. Ajoutez le dépôt `ventes` au jeton de l'app Admin (**Settings → Developer settings → Fine-grained tokens** → votre jeton → **Edit** → Repository access → ajoutez `ventes` → **Update**). La clé chiffrée reste valable.
2. **Bar → Bilan** (dossier `bar`), **Chlorophylle Night → Bilan** (dossier `soiree`) ou **Gestion sapin → Bilan** (dossier `sapin`) → **Charger depuis le dépôt** (ou **+ Depuis le dépôt**) : les fichiers de cette caisse rangés par jour (date lue dans le nom du fichier). Cochez ceux voulus, ou **Charger les ventes** (Caisse Bar : le jour et le lendemain, pour les ventes après minuit).
3. **Chlorophylle Night → Bilan** (dossier `soiree`) : un fichier par appareil et par soirée ; « Charger les ventes » charge tous les appareils de la soirée. Le bilan montre la recette (entrées et tickets, cash et Bancontact), les entrées (payantes, préventes, VIP), les cases vendues et barrées avec l'écart, les boissons par catégorie, l'activité heure par heure, le détail par appareil (avec les tables VIP) et les enregistrements annulés. Par défaut, toutes les dates chargées sont sélectionnées ; « Retirer les fichiers » vide le Bilan. Un enregistrement présent dans deux fichiers n'est compté qu'une fois ; un export plus ancien du même appareil est ignoré.

## Chlorophylle Night → Stock (comptage par événement)

### Une seule fois : le dépôt privé des données

Le stock est enregistré dans un dépôt **privé** `admin-donnees` (un fichier par événement dans `stock/`), partagé par toutes les tablettes.

1. Sur GitHub, **New** : Repository name `admin-donnees`, cochez **Private**, cochez **Add a README file**, **Create repository**.
2. Ajoutez ce dépôt au jeton existant, sans le changer : **Settings → Developer settings → Personal access tokens → Fine-grained tokens** → votre jeton → **Edit** → Repository access : ajoutez `admin-donnees` → **Update**. La clé chiffrée de l'app reste valable.
3. Dans l'app : **Paramètres → Tester l'accès aux dépôts** doit indiquer « écriture autorisée » pour les données du stock.

### Pendant l'événement

1. **Chlorophylle Night → Stock → Nouvel événement** : nom et premier jour (vous pouvez reprendre les articles et le stock restant d'un événement précédent).
2. **Articles et stock de départ** : la liste des articles, leur unité et la quantité avant le premier jour.
3. Chaque jour, **Comptage du jour** : notez les **livraisons** et comptez le **restant** en fin de journée. Consommé = début + livré − restant. Stock réparti à plusieurs endroits : notez le premier comptage, puis le bouton **+** à côté du champ ajoute les suivants (7, puis + 8 = 15).
4. Les modifications sont gardées sur la tablette et envoyées sur GitHub quelques secondes après (ou dès le retour d'internet). Deux tablettes peuvent compter en même temps.
Dans le comptage : champ **Rechercher un article**, filtres **À compter seulement** et **Stock bas seulement**. Un article passe en **stock bas** (pastille rouge) quand ce qui a été consommé dans la journée dépasse le restant compté le même jour : pensez à réapprovisionner. Cochez **Dernier jour de l'événement** pour ne pas avoir ces alertes le dernier jour ; l'app ne propose alors plus d'ajouter un jour après celui-ci.
5. En fin d'événement : **Bilan et clôture → Clôturer l'événement**. Le bilan jour par jour s'exporte pour Excel.

## Gestion sapin

Tout ce qui concerne la vente des sapins est regroupé dans le menu **Gestion sapin**, avec cinq onglets :

- **Catalogue** : produits, prix et points de vente de la Caisse Sapins, publiés sur GitHub (dépôt `sapin`), comme dans le menu Catalogue.
- **Offres** : articles offerts automatiquement par la caisse d'un stand (ex. offre de lancement : 1 croix en bois offerte par vente, 50 au total, à Boninne). Libellé imprimé, article, stand, nombre total, maximum par vente, période ; Enregistrer et publier (fichier `offres.json` du dépôt `sapin`), Activer / Désactiver, Supprimer. Compteur « x / 50 offerts » d'après les ventes envoyées par les caisses. Les articles offerts sortent du stock et apparaissent dans le Bilan (valeur offerte). Les caisses appliquent les offres après leur mise à jour.
- **Stock** : stock de la saison (un par année, par exemple « Sapins 2026 »), enregistré dans le dépôt privé `ventes`, fichier `sapin/stock/<saison>.json`.
  - **Créer la saison** : nom et stand de stockage (Spy), une seule fois par an.
  - **Encoder une livraison** : date, puis la quantité livrée pour chaque article (articles du catalogue de la Caisse Sapins, regroupés par catégorie, avec une recherche). Touche Entrée = article suivant.
  - **Article absent du catalogue** : libellé, catégorie (ou nouvelle catégorie) et prix de vente. Il est ajouté directement au catalogue de la Caisse Sapins (nouvelle version publiée), puis on encode sa quantité.
  - **+ Transfert** : date, stand de départ, stand d'arrivée (n'importe lequel vers n'importe lequel), puis les quantités. La colonne « Dispo. » montre le stock restant au stand de départ ; si on dépasse, l'app prévient et demande de confirmer.
  - **Stock par stand** : le restant de chaque stand, article par article (livré + reçu − envoyé − vendu − commandes : en livraison au stand de stockage, en retrait au stand choisi), avec un **sous-total sapins** avant les accessoires. Cliquer un stand donne le détail (Livré, Reçu, Envoyé, Vendu, Restant). Un stock négatif est signalé en rouge.
  - **Ventes** : l'app lit les fichiers de la Caisse Sapins dans le dépôt `ventes` (dossier `sapin`) et retire ce qui a été vendu à chaque stand depuis le premier mouvement de la saison. Ventes annulées et articles libres (hors catalogue) ne sont pas retirés ; pour un même stand et un même jour, seul l'export le plus récent compte. **Relire les ventes** pour prendre les derniers envois des caisses.
  - **Mouvements** : livraisons et transferts, avec Modifier et Supprimer.
  - Un article retiré du catalogue reste visible dans le stock (« Plus dans le catalogue ») tant qu'il y en a.
  - Sans internet, la livraison est gardée sur l'appareil et envoyée au retour du réseau.
  - **Le jeton doit avoir l'écriture (Contents : Read and write) sur `ventes`** (Paramètres → Tester l'accès aux dépôts).
- **Caisse** : choisissez le jour et le point de vente, puis saisissez le **fond de caisse**, les **retraits** (dépôt au coffre, remboursement, dépense, autre), les **ajouts** (monnaie, autre) et le **décompte final** (montant total ou par billets et pièces, laissé pour demain obligatoire, Enregistrer reste grisé tant qu'il n'est pas rempli ; l'app calcule l'écart et la recette retirée). Les ventes cash viennent du fichier de ventes envoyé par la tablette. Chaque saisie est datée de l'heure de son enregistrement (non modifiable). Le journal montre toutes les saisies (Admin et tablette) et permet d'en supprimer. Tout est enregistré dans le dépôt `ventes`, fichier `sapin/caisse/<jour>_<point de vente>.json`, partagé avec la Caisse Sapins (qui doit être mise à jour pour le lire) ; le Bilan l'utilise en priorité. Sans internet, les saisies attendent sur l'appareil.
- **Commandes** : commandes de clients, par année. **+ Nouvelle commande** : nom, téléphone, e-mail, **remise au client** obligatoire : livraison (adresse, date, créneau ; l'article Livraison passe à 1 automatiquement) ou retrait sur un stand (stand, date), articles du catalogue de la Caisse Sapins avec quantités (le total se calcule), montant déjà payé et mode de paiement, remarque. Les commandes sont listées par date de livraison ou de retrait, avec le reste à payer ; filtres par statut (À traiter, À préparer, Prêtes, Livrées / retirées, Annulées, Toutes) et recherche (nom, téléphone, n°, adresse). Boutons **Marquer prête**, puis **Marquer livrée** ou **Marquer retirée**, **Marquer payée** (par virement ou au livreur, cash ou Bancontact ; montant, paiement partiel possible ; un paiement au stand s'encode sur la tablette du stand), **Modifier**, **Annuler** et **Supprimer** (avec confirmation), **Exporter pour Excel**. Enregistré dans le dépôt `ventes`, fichier `sapin/commandes/<année>.json` ; sans internet, les commandes attendent sur l'appareil. Stock (sauf commandes annulées, dès l'enregistrement) : une commande **en livraison** est retirée du stand de stockage (Spy) et apparaît dans l'onglet **Livraisons** (« Livrée » y met à jour la commande) ; une commande **en retrait** est retirée du stock du stand choisi. La Caisse Sapins de ce stand pourra l'encaisser sans la retirer une deuxième fois ; la commande affiche alors « Encaissée à la caisse ».
- **Factures** : les factures demandées à la Caisse Sapins (ventes avec données de facturation), lues dans les fichiers de ventes du dépôt `ventes`. Choisissez la saison et, si besoin, une période ; filtres par stand, paiement (non payées / payées) et facture (pas encore établie / établie). Chaque facture montre date, stand, n° de vente, société, adresse, TVA, e-mail, articles, total et statut (« Payée au stand », « Non payée · reste X € », « Payée (virement) »). **Copier** donne un texte prêt à coller dans le logiciel de facturation ; **Exporter pour Excel** donne la liste. Cochez **Facture établie** (n° de facture facultatif) et **Payée par virement** : ce suivi est enregistré à part, dans `sapin/factures/<année>.json`, jamais dans les fichiers de ventes (la tablette les réécrit). Noms, adresses et e-mails ne sont pas gardés sur l'appareil : ils sont relus à chaque ouverture (**Relire les ventes**).
- **Livraisons** : toutes les livraisons de la saison (ventes avec la ligne Livraison, et commandes en livraison), par jour, avec leur statut **À livrer** ou **Livrée** : cochez « Livrée » quand c'est fait, une remarque est possible. Chaque livraison montre l'heure, le stand, le n° de vente, le nom, l'adresse et le téléphone du client, les articles à livrer et le paiement (payée, reste à payer, payée par virement). Filtres : période, stand, statut, recherche. **Imprimer la liste** pour le livreur, ou **Exporter pour le livreur** (CSV). Le statut est enregistré à part, dans `sapin/livraisons/<année>.json`.
- **Bilan** : ventes de la Caisse Sapins, fichiers déposés ou **Charger depuis le dépôt** (dossier `sapin` du dépôt `ventes`).
  - **Caisse** : par stand et par jour, fond, ventes cash, apports, retraits (avec leurs motifs), attendu, compté, écart (vert si nul, rouge sinon), laissé pour demain, et les badges « Non comptée », « À recompter », « Comptée le lendemain », « Fond non saisi ». Toucher un jour montre les mouvements, les comptages successifs et les billets. En dessous, les totaux de la période par stand (écarts, jours non comptés ou à recompter, recettes retirées, dépôts au coffre, autres retraits et apports).
  - **Livraisons** : nombre de livraisons par stand et par jour (le bandeau indique le chiffre « Sapins et accessoires » et le nombre de livraisons).
  - **Par article** : quantités vendues par point de vente (Spy, Eghezee, Meux, Boninne), puis le total de tous les stands, le montant et la part.
  - **Remises** : total des remises par stand et par jour (sur article, sur ticket, total).
  - **À facturer** : les ventes « à facturer » non payées comptent dans le total mais ni en cash ni en Bancontact ; le bandeau et « Par point de vente » montrent « À facturer (non payé) » (et « Payé par virement » d'après le suivi des factures), avec le nombre de factures demandées. Section **Paiements par stand et par jour**.
  - Le CSV des ventes contient aussi les coordonnées de livraison et de facturation.
  - **Tiroir-caisse** : ouvertures et ouvertures sans vente, avec leurs motifs.
  - **Exporter pour Excel** donne un troisième fichier `bilan-caisse_….csv` (une ligne par stand et par jour : caisse, livraisons, tiroir).
  - Un fichier peut être renvoyé par la tablette après coup (livraison ajoutée, caisse comptée le lendemain) : en rouvrant **+ Depuis le dépôt**, l'app signale les fichiers modifiés et propose de les recharger.
  - Les anciens fichiers (sans caisse ni tiroir) s'affichent sans ces sections. Ce Bilan est séparé de celui du menu Bilan : chacun garde ses propres fichiers. Un fichier de la Caisse Bar ou Soirée déposé ici est refusé avec un message (et inversement).

- **Résumé de ventes** : choisissez une date de début, une date de fin (ou Aujourd'hui, Hier, 7 derniers jours, Toute la saison) et un ou plusieurs stands. L'app lit les ventes envoyées par les caisses et affiche le chiffre d'affaires, le nombre de ventes, le panier moyen, cash, Bancontact (et à facturer, payé à la commande, articles offerts s'il y en a), puis le détail par stand, par jour et par article, avec deux sous-totaux : **Sapins** (Nordmann, Fraseri, Épicéa, Sapins en motte) et **Autres** (accessoires, services). **Imprimer** ou **Exporter pour Excel**.

- **Historique de vente** : choisissez un fichier de ventes (liste du dossier `sapin` du dépôt `ventes`, ou **Ouvrir un fichier de l'appareil**). Les ventes s'affichent comme dans l'Historique de la Caisse Sapins, mais de la première à la dernière de la journée : heure, numéro de vente, articles (remises, articles libres), remise ticket, livraison ajoutée ou payée à part, annulation et motif, paiement, total. En tête : nombre de ventes, total, cash et Bancontact. Les ventes sont lues dans `sapin/ventes/` (caisse v42 et suivantes) et à l'ancien emplacement `sapin/` ; **Ranger les anciens fichiers de ventes** déplace ces derniers dans `sapin/ventes/`.

- **Ticket** : apparence du ticket imprimé par la Caisse Sapins : logo (taille ou image propre), nom, coordonnées, message d'en-tête, lignes affichées (n°, date, point de vente, nombre d'articles, paiement, reçu et rendu), TVA incluse, séparateurs, message de fin, message saisonnier (avec période), texte libre, QR code et son texte, mention, largeur du papier. Aperçu à côté. Chaque modification est publiée automatiquement dans `ticket.json` (dépôt `sapin`, à côté du catalogue) ; les caisses le reprennent avec le catalogue (après leur mise à jour).

## Mettre à jour l'app

Remplacez les fichiers sur GitHub (**Add file → Upload files**, puis **Commit**).
**À chaque nouvelle version, augmentez le numéro de cache dans `sw.js`** (`PREFIX + 'v1'` → `'v2'`…).
Les appareils prennent la nouvelle version à la prochaine ouverture avec du réseau.

## Bon à savoir

- Stock : un événement qui n'a pas pu être envoyé sur GitHub reste sur la tablette et apparaît dans « Pas encore enregistrés sur GitHub », avec la raison. Il est envoyé dès qu'on l'ouvre sur la tablette déverrouillée avec un jeton qui a accès à `admin-donnees`. Ne pas vider les données du navigateur avant.
- Stock, secours sans GitHub : « Exporter (fichier) » dans un événement, ou « Exporter tout » dans la liste, télécharge le stock en fichier. « Importer un fichier » sur une autre tablette (même verrouillée) le reprend ; si l'événement existe déjà, l'app montre les deux versions et demande avant de remplacer.
- Le Bilan ne garde pas les fichiers de ventes : rechargez-les à chaque ouverture. Les fichiers déposés à la main ne quittent pas l'appareil.
- Le catalogue en cours de modification est gardé sur l'appareil jusqu'à sa publication.
- L'app partage la mémoire du navigateur avec les caisses installées sur le même appareil (adresse scraper147.github.io) ; elle n'y garde que des données très légères.
