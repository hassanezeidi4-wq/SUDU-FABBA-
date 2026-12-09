# SUDU Fabba — guide de mise en route

## Ce que contient cette version
- Site responsive pour téléphone Android et ordinateur (base PWA).
- Annuaire de services avec recherche et catégories.
- Création de compte et connexion par e-mail/mot de passe avec Supabase Auth.
- Choix du rôle client ou prestataire à l'inscription.
- Publication de services par les prestataires connectés.
- Formulaire de demande de réservation côté client.
- Schéma Supabase avec profils, services, réservations, messages et avis, protégé par RLS.
- Données de démonstration clairement fictives lorsque Supabase n'est pas configuré.

Les traductions haoussa et zarma, la messagerie en direct, le tableau d'administration complet, les notifications, la vérification des prestataires et les paiements intégrés restent des modules à terminer avant une exploitation commerciale. Le sélecteur de langue est actuellement une maquette, pas une traduction complète.

## Prérequis
- Node.js 20.9 ou plus récent dans un environnement cloud de développement.
- Un compte GitHub que vous contrôlez.
- Un projet Supabase que vous créez avec votre propre adresse e-mail.

## Installation
1. Décompressez `sudu-fabba-v1.zip`.
2. Importez le dossier `sudu-fabba` dans un dépôt GitHub qui vous appartient.
3. Dans l'environnement de développement, ouvrez un terminal et exécutez `npm install`.
4. Créez un projet Supabase.
5. Dans Supabase > SQL Editor, exécutez tout le contenu de `supabase/schema.sql`.
6. Dans les paramètres API du projet Supabase, récupérez l'URL du projet et la clé publique anon/publishable.
7. Copiez `.env.example` vers `.env.local` et renseignez les deux valeurs :

```env
NEXT_PUBLIC_SUPABASE_URL=https://VOTRE-PROJET.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=VOTRE_CLE_PUBLIQUE
```

8. Dans le terminal, exécutez `npm run dev` pour tester ou `npm run build` pour vérifier la compilation.
9. Déployez ensuite le dépôt depuis votre propre compte d'hébergement compatible Next.js.

## Paramètres d'authentification
Dans Supabase > Authentication > URL Configuration, ajoutez les URL locales et l'URL de production dans les URL autorisées. Configurez les e-mails de confirmation avant d'ouvrir les inscriptions au public.

## Domaine sudufabba.com
Le domaine sera relié après le déploiement : il faudra ajouter chez le registraire les enregistrements DNS exacts fournis par l'hébergeur. Ne communiquez jamais vos mots de passe, codes SMS, clés secrètes ou accès administrateur dans cette conversation.

## Propriété du code et sécurité
- Le dépôt GitHub, le projet Supabase, l'hébergement et le domaine doivent être créés avec des comptes dont vous êtes propriétaire.
- Ne publiez jamais la clé `service_role` dans le code navigateur ou dans un dépôt public.
- La clé `NEXT_PUBLIC_SUPABASE_ANON_KEY` est une clé publique conçue pour le navigateur ; la sécurité dépend des politiques RLS du schéma SQL.
- Les profils de démonstration ne sont pas de vrais prestataires. Ne collectez pas de paiements réels avant les tests de sécurité et l'intégration d'un prestataire de paiement agréé.

## État de livraison
Cette archive est une base de MVP exploitable après configuration des services externes. Elle n'est pas encore un service public déployé : la connexion Supabase, les DNS, l'hébergement, les tests de sécurité et les modules listés comme restant à terminer sont nécessaires.
