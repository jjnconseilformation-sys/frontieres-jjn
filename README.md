# Frontières JJN — prototype de test

Déploiement Cloudflare Workers Static Assets : déposer le contenu de ce dossier à la racine d'un dépôt GitHub privé, puis Cloudflare > Workers & Pages > Create > Import a repository. Sélectionner le dépôt, commande de déploiement `npx wrangler deploy`, sans commande de build. Ouvrir l'adresse workers.dev affichée après déploiement.

Alternative : dans Cloudflare Pages, utiliser Direct Upload et téléverser le dossier public.

Cette version de test conserve les QCM importés dans le navigateur (localStorage). Ils ne sont pas partagés entre appareils. L'administration locale n'est pas une authentification sécurisée : ne pas utiliser pour des données confidentielles. Pour la production, prévoir Supabase Auth et une table de QCM avec politiques RLS. Le mot de passe de démonstration a été retiré du code public ; le bouton Administration ouvre un espace local de test sans authentification.
