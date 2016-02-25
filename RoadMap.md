V 0.1 Android
- regarder pour finish l'activity splashscreen au premier lancement
- faire ecran de profil creer nouveau model user (améliorer celui de l'acceuil pour permettre modification plus tard a l'aide du menu paramètre avec vérif utilisateurs déjà existant en base)

- bug : dans la liste des spots affichage a droite pour la distance déconne sur sony

V 0.2 Android
- reindentation avant 1er commit

V ... Android
- faire apparaitre le nombre de vote sur l'écran spot
- help overlay (popup demande si voir tuto)
- revoir l'action bar pour avoir les boutons de menu (streetview et navigation)
- Sécurisation user pref
- service pour appel au webservice
- récupérer code d'érreur serveur (ex : 204 pour removeComment = Ok)
- contentS providerS
- oauth 2.0 pour Map?
- swipe remove comment

V 0.1 Serveur
- conception architecture backoffice
- spot remove est ce que ça enlève les commentaire associé (regarder si ya pas d'autre truc du genre)
- javadoc serveur
- contrat de service (yaml?)

V 0.2 Serveur
- supprimer lib endpoint du repo git et remettre le .project
- Photo?
- oauth 2.0 pour API
- page accueil API http://ridemyspotapi.appspot.com/
- mettre le dudu's tricks côté serveur pour plus que chaque client soit obligé de le calculer

V... Ergonomie
- Questionnaire utilisateurs (Personas)

V 0.2 Site
- marker & infobulle à changer
- bouton contact
- text trop long dans la popup spot

Backlog
- spinner chargement detail spot
- ajouter a l'ecran de spot l'option recevoir notification quand nouveau commentaire
- afficher nombre de commentaire/vote
- compte twitter
- google +
- partage sur les réseaux sociaux
- Spot verified (code couleur)
- Écran spécifique Skatepark (Ajout horaire, prix d'entrée)
- Vidéo
- Rdv / événement ponctuel (FISE, NL Contest)
- Notification événement région
- Ajouter Magasin de roller
- Test Unitaire
- couleur
- pub video
- pouvoir créer ces propres filtres (exemple : ESIA)
- notification commentaires sur spot créé
- navigation drawer (Profil, paramètres, info légales, infos appli,aide/tuto)
- Ecran paramètres :
    - notification commentaires sur spot créé activer/désactiver 
    - notification événement région activer/désactiver 
    - pub video activer/désactiver (Alertdialog pour dire pourquoi)
    - 
- Ecran Profil : Changer info -> nom, type, photo?
- Suggestion de modification de description (menu option -> reprend le text dans un edit text et envoi pour approbation)
- Niveau de confiance sur le profil (vérifié ou pas, ou comme les forum avec plusieurs niveaux)
- skin selon typre Roller Skate ou BMX
- Télécharger un bout de map pour le GPS hors ligne
- version bouchon avec map téléchargé?...
- faire les liens vers les appli mobile http://support.aarcade.net/how-do-i-update-or-change-the-google-search-results-for-my-site/
- Géoloc pas obligatoire garder permission denied dans le profil ppour réactivation si envie, en attendant bloquer l'appui au bouton de géoloc