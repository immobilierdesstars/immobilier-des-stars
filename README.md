# L'Immobilier des Stars — plateforme immobilière

Starter de production en Next.js + TypeScript + Supabase.

## Inclus dans cette première livraison
- Site public responsive (mobile, tablette, ordinateur).
- Identité visuelle premium noir/vert profond, ivoire et or.
- Catalogue avec recherche texte, filtre par type et quartier.
- Fiches de biens, caractéristiques et contact WhatsApp par annonce.
- Sections agence, services et formulaire de prise de contact via WhatsApp.
- Modèle de données Supabase : biens, photos, prospects, propriétaires, clients, visites et commissions.
- Script SQL initial avec politiques RLS publiques limitées.

## Lancer en local
1. Installer Node.js 20 ou plus récent.
2. Dans ce dossier : `npm install`
3. Copier `.env.example` vers `.env.local` et renseigner les clés Supabase.
4. `npm run dev`, puis ouvrir http://localhost:3000.

Le site affiche des annonces de démonstration tant que le backend n'est pas connecté. Ces exemples doivent être vérifiés avant publication.

## Activer le backend
1. Créer un projet Supabase.
2. Exécuter `supabase/schema.sql` dans SQL Editor.
3. Créer un bucket Storage privé/public selon la politique photo retenue.
4. Renseigner `NEXT_PUBLIC_SUPABASE_URL` et `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
5. Configurer Supabase Auth, créer le compte administrateur, puis ajouter des politiques RLS de gestion réservées aux utilisateurs administrateurs.
6. Connecter les écrans CRUD d'administration aux tables Supabase.

## Déploiement Vercel
Importer ce dépôt dans Vercel, ajouter les variables d'environnement, puis déployer. Ajouter un domaine personnalisé dans les réglages du projet si souhaité.

## Important — état actuel
Ceci est la première base applicative : le catalogue et les filtres fonctionnent côté navigateur, et les liens WhatsApp sont actifs. L'authentification, les écritures Supabase, l'administration CRUD, les formulaires persistés, la gestion des rôles et les notifications ne sont pas encore activés. Ne pas utiliser l'accès administration comme un système sécurisé à ce stade.
