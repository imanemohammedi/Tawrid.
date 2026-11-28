# TAWRID — Frontend

Interface React 19 et Vite de la plateforme B2B agroalimentaire TAWRID.

## Déploiement sur Vercel

Le dépôt Git contient le frontend dans le sous-dossier `tawrid/`. Lors de la
création du projet Vercel depuis `imanemohammedi/tawrid`, configurez :

| Paramètre | Valeur |
| --- | --- |
| Root Directory | `tawrid` |
| Framework Preset | Vite |
| Install Command | `npm install` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Node.js Version | `22.x` |

Ne définissez pas `VITE_API_BASE_URL` tant que le backend n'est pas déployé.
Le site frontend peut être publié seul; les formulaires et le catalogue
afficheront alors clairement que l'API n'est pas configurée, sans présenter
de données ou de succès fictifs.

Quand l'API HTTPS sera disponible :

1. Ajoutez `VITE_API_BASE_URL` dans les paramètres Vercel
   (**Settings → Environment Variables**), avec l'URL de base versionnée,
   par exemple `https://api.votre-domaine.dz/api/v1`.
2. Autorisez le domaine de production TAWRID dans `CORS_ORIGINS` du backend.
3. Redéployez le frontend pour intégrer la variable `VITE_*` au build.

Les variables `VITE_*` sont intégrées au JavaScript public : n'y placez jamais
de mot de passe, jeton ou autre secret.

## Développement local

```bash
npm install
npm run dev
```

Le serveur Vite utilise un proxy de développement vers `http://127.0.0.1:4000`.
Pour utiliser une API différente, définissez `VITE_API_BASE_URL` dans un
fichier `.env.local` (non versionné).

## Vérifications

```bash
npm run lint
npm run build
```

## État de l'intégration backend

Le client API centralisé est dans `src/services/api.js`. Les interfaces de
connexion, inscription, profil professionnel, offres, catalogue et demandes
sont prêtes à utiliser l'API. Les endpoints métier correspondants ne sont
pas encore implémentés dans le backend; ces parcours ne sont donc pas
opérationnels en production tant que l'API n'est pas développée et déployée.
