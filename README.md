# AUTO EXPERT SERVICES — version Mainnet

Plateforme de services automobiles (programmation de clés, serrurerie, diagnostic électronique, assistance) pour le Pi Browser.
Le client demande un devis, paie les frais de devis en Pi, le prestataire envoie le devis, le client le paie (acompte ou totalité) puis reçoit la facture PDF.

**Règle absolue : tout est exclusivement en Pi (π).** Les paiements sont réels et vérifiés côté serveur. Aucune mention de « test » dans cette version.

## Séparation avec la version d'essai
Application totalement distincte : dépôt GitHub, projet Supabase, service Render, application Pi (clé API, vérification de domaine) et adresse propres.
Cette version ne contient aucun code d'essai (pas de versement d'essai, pas de seed de portefeuille d'application).

## Pile technique
React 18 + Vite + TypeScript + Tailwind (`web/`), Express 4 + zod + pdfkit (`server/`), Supabase PostgreSQL, Render (Node 22), Pi SDK 2.0.

## Prérequis côté Pi Network
1. Compte propriétaire avec KYC validé et portefeuille Mainnet.
2. Nouvelle application **Mainnet** dans le Developer Portal, avec son adresse propre.
3. Fichier `web/public/validation-key.txt` : doit contenir exactement la clé affichée par Pi pour cette application. Après tout changement : déployer, puis « Verify Domain ».
4. Clé API de cette application dans `PI_API_KEY` (Render).
5. Le Pi SDK n'existe que dans le Pi Browser : tester uniquement là.
6. Pages légales publiques : `/mentions-legales`, `/confidentialite`, `/conditions`.

## Variables d'environnement (Render)
Voir `.env.example` : `PI_NETWORK=mainnet`, `PI_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `JWT_SECRET` (≥ 32 caractères, propre au Mainnet), `QUOTE_FEE_PI` (0,5 par défaut ; 0 = sans frais), `DEPOSIT_PERCENT`, `ADMIN_PI_USERNAMES`, `APP_ORIGIN`, `NODE_VERSION=22`, `NPM_CONFIG_INCLUDE=dev`. `STRICT_HEADERS=1` active helmet (désactivé par défaut).

## Base de données
Appliquer dans l'ordre `supabase/migrations/001` à `004` sur le projet Supabase Mainnet (RLS activée sans politique : accès par le serveur uniquement).

## Paiements
Flux U2A : prepare → approve → complete. Montants décidés et vérifiés par le serveur, en entiers (1 π = 10 000 000 unités), confirmation idempotente, paiements incomplets repris à la connexion. Scope `username` à la connexion, `payments` juste avant de payer.

## Administration
Pas de compte séparé : le prestataire se connecte avec Pi ; son rôle est lu en base à chaque requête. Variable `ADMIN_PI_USERNAMES` pour le premier administrateur.

## Maintenance
- Après chaque push, lancer un déploiement manuel si Render ne se déclenche pas.
- Ne jamais confirmer un « Rollback » Render (il rétablit d'anciennes variables).
- Offre gratuite : le service s'endort ; en production, offre payante. Surveillance : workflow `keepalive.yml` (variable de dépôt `APP_URL`).
- Tout secret partagé par erreur doit être renouvelé.

## Commandes
`cd server && npm test` · `npm run build` (serveur) · `cd web && npm run build`
