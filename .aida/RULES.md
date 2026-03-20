# Conventions de code — Projet `express-fullstack-ai`

## 1) Principes généraux
- TypeScript strict partout (frontend + backend).
- Code lisible, modulaire, orienté petites fonctions.
- Une responsabilité par fichier.
- Pas de duplication de logique métier entre route et service.

## 2) Nommage
- **Composants React** : `PascalCase` (ex: `MessageList.tsx`).
- **Fonctions/variables** : `camelCase`.
- **Constantes globales** : `UPPER_SNAKE_CASE`.
- **Types/interfaces/enums** : `PascalCase`.
- **Fichiers de hooks** : préfixe `use` (ex: `useChat.ts`).

## 3) Exports
- Composants React : `export default`.
- Utils, services, types : exports nommés.
- Éviter les exports “barrel” massifs au début pour garder des imports explicites.

## 4) Imports (ordre obligatoire)
1. `react` / APIs React
2. Librairies tierces
3. Imports applicatifs absolus/relatifs (components, hooks, api)
4. Types
5. Styles éventuels

Séparer chaque groupe par une ligne vide.

## 5) Règles React
- Composants en arrow functions.
- Props typées explicitement.
- Pas de logique API directement dans les composants de présentation.
- Utiliser `useMemo`/`useCallback` seulement en cas de besoin réel.

## 6) Gestion d’état
- Local state via `useState`.
- Logique métier de chat centralisée dans `useChat`.
- Aucune mutation directe des objets/arrays d’état.

## 7) API et backend
- Routes Express fines : validation + délégation aux services.
- Services : logique métier, accès DB, appels IA.
- Validation des body/params avec `zod` avant traitement.
- Toujours typer `Request`/`Response` quand pertinent.

## 8) Accès base de données
- Prisma comme unique couche d’accès PostgreSQL.
- Toutes les opérations multi-écritures critiques dans des transactions.
- Ne jamais hardcoder `DATABASE_URL`.

## 9) IA et sécurité (critique)
- Ne jamais hardcoder clés API, endpoint, deployment.
- Utiliser uniquement `process.env.AZURE_OPENAI_*` via le client fourni par le template.
- Gérer systématiquement : erreurs réseau, timeout, réponse vide.
- Retourner des messages d’erreur neutres côté client (pas de fuite d’info sensible).

## 10) Gestion d’erreurs
- `try/catch` obligatoire autour des appels async backend (DB/IA).
- Réponses HTTP cohérentes :
  - `400` validation
  - `404` ressource absente
  - `500` erreur interne
- Frontend : afficher un feedback utilisateur clair (état erreur local).

## 11) Style UI
- Tailwind utility-first dans JSX.
- Pas de CSS custom tant que non nécessaire.
- Conserver une hiérarchie visuelle simple et accessible.

## 12) Qualité TypeScript
- `any` interdit.
- Préférer unions littérales (`'user' | 'assistant'`) et interfaces dédiées.
- Centraliser les types partagés dans `types/chat.ts` (front et back chacun).

## 13) Logs
- Backend : logs courts, contextualisés (`conversationId`, action).
- Ne jamais logger les secrets ni les payloads sensibles complets.

## 14) Tests manuels minimaux à valider
- Création conversation + première réponse assistant.
- Reprise d’une conversation existante.
- Persistance après redémarrage de l’application.
- Gestion erreur IA (message d’erreur utilisateur, pas de crash UI).

