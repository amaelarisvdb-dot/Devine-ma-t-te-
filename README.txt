# Devine ma tête — prototype V1

Ce dossier contient une première version web responsive, en un seul fichier HTML.

## Tester
Ouvrir `index.html` dans un navigateur récent.

## Publier gratuitement (site statique)
1. Créer un compte sur https://vercel.com/
2. Créer un nouveau projet et importer le dossier/repository contenant `index.html`.
3. Déployer le projet en mode statique. Vercel attribuera une URL publique.
   Alternative simple : déposer le dossier sur https://app.netlify.com/drop

## Limites importantes
Cette V1 est une maquette jouable localement : elle propose la navigation, un code de salon de démonstration,
les vues « joueur » et « amis », un chronomètre, des manches et un score local.
Elle ne synchronise PAS plusieurs téléphones. Le code de salon n'est pas encore relié à un serveur.
Pour le vrai multijoueur, il faut ajouter un backend (par exemple Supabase Realtime), l'authentification
ou des pseudos de session, la gestion sécurisée des rôles et l'attribution privée du personnage.
Les personnages utilisent des icônes de démonstration, pas des photos sous licence.
