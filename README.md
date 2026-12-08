# Caisse Bar

Caisse de vente de boissons pour tablette ou smartphone Android. Elle fonctionne hors ligne une fois installée.

## Mise en ligne sur GitHub Pages (une seule fois)

1. Connectez-vous sur https://github.com.
2. Cliquez sur **New** (nouveau dépôt) :
   - Repository name : `bar`
   - Cochez **Public**
   - Cliquez sur **Create repository**
3. Sur la page du dépôt, cliquez sur **uploading an existing file** (ou **Add file → Upload files**).
4. Dézippez `caisse-bar-github.zip` sur votre PC, puis glissez **tout le contenu** dans la page :
   `index.html`, `manifest.webmanifest`, `sw.js`, `catalogue.json`, `README.md` et le dossier `icons`.
5. Cliquez sur **Commit changes**.
6. Allez dans **Settings → Pages** :
   - Source : **Deploy from a branch**
   - Branch : **main**, dossier **/ (root)**
   - Cliquez sur **Save**
7. Attendez 1 à 2 minutes. L'adresse s'affiche en haut de la page Pages :
   `https://scraper147.github.io/bar/`

## Installation sur une tablette ou un smartphone

1. Connectez la tablette à internet (wifi ou partage de connexion).
2. Ouvrez l'adresse dans **Chrome**.
3. Menu **⋮ → Installer l'application** (ou **Ajouter à l'écran d'accueil**).
4. Lancez l'app depuis l'icône Caisse Bar.
5. Le catalogue se charge tout seul. Dans **Paramètres de la tablette**, choisissez le **point de vente** de la tablette, puis **Enregistrer**.

À partir de là, l'app fonctionne sans internet.

## Catalogue (géré par l'app Admin)

Le catalogue (points de vente, catégories, articles, prix) est **géré et publié par l'app Admin** dans `catalogue.json`. Il ne se modifie plus sur les tablettes (v19 : ajout d'article, désactivation et prix modifié retirés ; les anciens réglages des tablettes sont effacés à la mise à jour).

- À chaque ouverture avec du réseau, la caisse compare le `catalogue.json` en ligne avec le sien (numéro de `version` **ou contenu**) ; s'il est différent, « Nouveau catalogue disponible » (**Installer** ou **Plus tard** ; le panier en cours est vidé à l'installation). Pendant le service, elle ne le propose que sur demande.
- **⋮ → Vérifier le catalogue** : la tuile indique la version installée, ou « Mise à jour disponible ». Sinon : « Le catalogue est à jour », ou « Pas de réseau ».
- L'ordre d'affichage suit l'attribut `ordre`. Les IDs des articles ne doivent plus changer une fois des ventes faites.
- **Raccourci article** (v20) : choisi dans l'app Admin (**Bar › Paramètres**), publié dans `catalogue.json` sous `parametres.raccourciArticle` (`{ "actif": true, "produitId": "…" }`). La caisse affiche alors, au bout de la barre des catégories (sur téléphone : sur une ligne sous la barre), un bouton « + <article>  <prix> » qui ajoute cet article au panier. Pas de bouton si le raccourci est désactivé, absent, ou si l'article est masqué ou inconnu.

## Envoi des ventes sur GitHub (automatique)

Dépôt **privé** `scraper147/ventes`, dossier `bar/`. Le jeton GitHub des caisses (limité au dépôt `ventes`, *Contents : Read and write*) est intégré **chiffré** (`CLE_CHIFFREE`, même clé et même phrase de passe que les autres caisses ; clé renouvelée le 03/11 après expiration de l'ancienne le 27/10).

- **Déverrouiller une tablette (une seule fois)** : toucher le bandeau **☁** de l'accueil (ou la tuile **Envoyer maintenant**, ou Paramètres de la tablette → **Envoi des ventes sur GitHub → Déverrouiller**), saisir la phrase de passe (majuscules et espaces sans importance). La phrase n'est jamais enregistrée ; **Verrouiller cet appareil** efface le jeton de la tablette.
- **Envoi automatique** : dès que la tablette a internet, chaque jour modifié depuis son dernier envoi part tout seul, sans message (environ 15 s après une vente ou une annulation, au plus une fois par minute ; aussi au démarrage, au déverrouillage, au retour du réseau, au retour de l'app au premier plan, puis vérification chaque minute). Sans réseau, les envois attendent.
- **État** : bandeau **☁** sur l'accueil et mention **☁** dans l'en-tête de la caisse (« À jour 14:32 », « Envoi prévu », « En attente de réseau », « Envoi auto inactif » en rouge). Toucher le bandeau ou la mention ouvre la fenêtre GitHub.
- **Envoyer à la main** : **⋮ → Envoyer maintenant** (ventes du jour), ou **Envoyer sur GitHub / Renvoyer sur GitHub** dans « Ventes des jours précédents » (à côté de **Télécharger**).
- Fichier : `bar/AAAA-MM-JJ_<point de vente>_<nom>_<appareil>.json` (même contenu que l'export) ; un renvoi remplace le fichier de cette tablette pour ce jour.
- **Jeton refusé** (expiré ou révoqué) : la tablette oublie le jeton, le bandeau devient rouge. Installer une nouvelle version de la caisse avec la nouvelle clé (préparée dans l'app admin, Paramètres → Préparer la clé chiffrée), puis déverrouiller à nouveau.

## Menu ⋮

Tuiles : **Article libre** (groupe Caisse, v20 : libellé et prix au choix ; ouvre la caisse si l'Historique était affiché), **Gestion de caisse** (si activée dans l'Admin), **Envoyer maintenant** (si l'envoi est verrouillé : « toucher pour déverrouiller »), **Ventes des jours précédents** (Télécharger, Envoyer sur GitHub, Effacer), **Vérifier le catalogue**, puis **Retour à l'accueil** (paramètres de la tablette). Le fichier du jour se télécharge dans « Ventes des jours précédents » (tuile « Exporter les ventes du jour » retirée en v19).

## Journée de vente (v20)

La journée va de **6 h à 6 h** : une vente faite à 1 h du matin compte dans la soirée de la veille (même fichier `bar/…`, même date, Historique « Aujourd'hui »). L'en-tête affiche la date de la journée. Le fichier de ventes indique `"debutJournee": "06:00"`.

## Écran toujours allumé (v20)

Tant que la caisse est au premier plan, la tablette ne se met pas en veille (navigateurs compatibles : Chrome / Edge). Brancher la tablette pendant le service.

## Gestion de caisse (v20, à activer dans l'Admin)

Activée dans l'app Admin (**Bar › Paramètres › Gestion de caisse**, publiée dans `catalogue.json` sous `parametres.gestionCaisse.actif`). Quand elle est active :
- à l'ouverture de la caisse, la tablette demande le **fond de caisse** du jour (« Plus tard » possible) ;
- menu **⋮ → Gestion de caisse** : fond (modifiable), ventes en cash, **Ajout**, **Retrait** (montant + motif), **cash attendu dans le tiroir** (fond + ventes cash + ajouts − retraits ; ventes annulées exclues) et **Décompte final** (montant compté → écart). Le décompte peut être refait ; s'il y a eu des ventes depuis, la fenêtre le signale.
- tout part dans le fichier de ventes du jour (rubrique `caisse` : fond, mouvements, totalAjouts, totalRetraits, ventesCash, cashAttendu, decompte {montant, attendu, ecart}) avec l'envoi automatique.

## Offres (v20, créées dans l'Admin)

Publiées dans `catalogue.json › offres`. Chaque offre vise un **article** (`produitId`), une **catégorie** (`categorieId`), **plusieurs articles et/ou catégories** (`produitIds`, `categorieIds`, Admin v63) ou **tous les articles** (`tousArticles: true`, jamais l'article libre) ; les ids inconnus ou masqués sont ignorés, avec une remise en % (100 % = offert), en € ou un **prix fixe**, pour certains points de vente (aucun = tous), entre deux dates de journée et dans une plage horaire (qui peut passer minuit, ex. 22:00 → 03:00). Hors de ces conditions elle est ignorée ; une offre invalide aussi.
- Tuile : prix barré, nouveau prix et nom de l'offre ; le raccourci aussi. Si plusieurs offres s'appliquent, le prix le plus bas gagne. L'écran se met à jour seul au début et à la fin d'une offre (toutes les 30 s).
- Le prix est fixé quand l'article entre dans le panier.
- **Offres « X achetés, Y offerts »** (`remise.type: "lot"`, `achetes`, `offerts`, `memeArticle`) : recalculées en direct sur tout le panier. Pièces visées (au prix de leur ligne, autres offres comprises), `lots = floor(n / (achetés + offerts))`, on offre les pièces **les moins chères**. `memeArticle: true` (offre qui ne vise pas un seul article) : compté article par article ; sinon mélange permis. Plusieurs offres lot sur les mêmes pièces : celle qui donne la plus grande remise passe d'abord, ses pièces ne comptent plus pour les autres. Retirer un article qui casse le lot rend la pièce payante. Panier et Historique : « 1 × Jupiler — offert (3 + 1 bières) ». Fichier : pièces offertes sur une **ligne séparée** (`prixUnitaire: 0`, `total: 0`, `prixNormal`, `offre`, `remiseOffre`), pièces payées sans `offre`. Un type de remise inconnu est ignoré.
- Ventes : la ligne garde `prixUnitaire` (prix payé), `prixNormal`, `offre {id, libelle, remise}`, `remiseOffre` ; la vente a `remiseOffres`, le fichier `totalRemiseOffres`.

## Remises

Retirées en v20 (sur l'article et sur le ticket). Les fichiers de ventes gardent les champs `remise` et `remiseTicket` (toujours `null`) et `sousTotal` (= `total`), pour rester lisibles par l'Admin et le bilan ; les anciennes ventes avec remise s'affichent toujours avec leur remise dans l'Historique.

## Annuler une vente

Onglet **Historique** : choisir le jour (aujourd'hui ou l'un des 6 jours précédents), puis **Annuler** sur la vente concernée, avec un motif facultatif.
- La vente n'est pas effacée : elle reste affichée barrée avec l'heure et le motif de l'annulation, et figure dans l'export avec un champ `annulation`. Elle n'est plus comptée dans les totaux (`totalJournee`, `totalCash`, `totalBancontact`, `nombreVentes` ; `nombreAnnulations` en plus).
- Si le jour avait déjà été exporté, il faut le télécharger à nouveau (l'app le signale).
- Une annulation ne peut pas être défaite. Le remboursement éventuel (cash ou terminal Bancontact) se fait à part.

## Tablette ou smartphone

L'app choisit seule sa présentation au démarrage, selon la taille de l'écran :
- **Tablette** : panier sur le côté, affichage en paysage.
- **Smartphone** (plus petit côté de l'écran < 600 px) : affichage en portrait, produits sur deux colonnes, panier ouvert par la barre « Voir le panier » en bas.

Les ventes, l'export et le catalogue fonctionnent de la même façon sur les deux.

## Mettre à jour l'app

Remplacez les fichiers sur GitHub (**Add file → Upload files**, puis **Commit**).
Les tablettes prennent la nouvelle version la prochaine fois qu'elles ouvrent l'app avec du réseau.

## Mettre à jour les prix ou les produits

Dans l'**app Admin** (catalogue du bar), puis publier le catalogue : il remplace `catalogue.json` dans le dépôt `bar`. Ne jamais déposer de `catalogue.json` avec une mise à jour de l'app.
À la prochaine ouverture avec du réseau, chaque tablette propose « Nouveau catalogue disponible » ; **⋮ → Vérifier le catalogue** force la vérification.

## Bonnes pratiques

- Avec l'envoi automatique actif, vérifiez de temps en temps le bandeau ☁ (pas orange ni rouge). Sans envoi GitHub, exportez les ventes au moins **deux fois par jour** (midi et soir) : menu **⋮ → Ventes des jours précédents → Télécharger** (ligne du jour).
- Pour retélécharger le fichier d'un jour précédent : menu **⋮ → Ventes des jours précédents → Télécharger**.
- N'effacez jamais les données de Chrome sur les tablettes de caisse.
- **Mémoire de l'appareil** (environ 5 Mo, partagés avec les autres caisses du même compte GitHub) : la jauge est dans **⋮ → Ventes des jours précédents**. Au-delà de 80 %, un bandeau orange s'affiche : effacez alors les anciens jours. Un jour ne peut être effacé qu'après avoir été téléchargé ou envoyé, et jamais le jour en cours.
- Si l'enregistrement échoue (mémoire pleine), une alerte rouge s'affiche : **exportez immédiatement** les ventes du jour, sans fermer l'app.
- Une tablette = un point de vente.

## Important si la caisse sapins est sur le même compte GitHub

Les caisses du compte partagent l'adresse `scraper147.github.io` (caisse sapins dans `/sapin/`, Caisse Bar dans `/bar/`). Pour qu'elles cohabitent :
- clés de stockage propres : `bar-caisse`, `bar-caisse-catalogue` ;
- cache hors ligne propre, préfixé `caisse-bar-` (actuellement `caisse-bar-v20`) : une mise à jour de la Caisse Bar ne supprime que ses anciens caches, jamais ceux de la caisse sapins ;
- icône « Caisse Bar », `start_url` et `scope` limités à `./` (le dossier `/bar/`).

Pour une mise à jour, augmentez uniquement le numéro dans `sw.js` (`var CACHE = PREFIX + 'v20';`), sans changer le préfixe.
