# Plan d’implémentation — Application de chat intelligent avec historique

## 1. Stack technique

### Template choisi
- **Template : `express-fullstack-ai`**
- **Justification :**
  - L’application nécessite un **frontend interactif** (chat UI, liste de conversations, navigation entre conversations).
  - Elle nécessite un **backend** pour appeler un modèle IA de manière sécurisée.
  - Elle doit **persister l’historique** des conversations (au minimum côté serveur/base de données) pour retrouver les échanges après fermeture.
  - Le template fournit déjà l’intégration Azure OpenAI côté serveur (bonne base pour assistant intelligent), conforme au besoin “assistant intelligent”.

### Dépendances supplémentaires à prévoir
> Le scaffold crée les dépendances de base. Le Principal Agent installera ensuite celles-ci selon le plan :

#### Backend
- `@prisma/client` — client ORM runtime pour PostgreSQL
- `zod` — validation des payloads API
- `nanoid` (optionnel) — génération d’identifiants lisibles si besoin

#### Backend (dev)
- `prisma` — schéma/migrations PostgreSQL

#### Frontend
- `react-router-dom` — routing SPA (chat, conversation spécifique)
- `lucide-react` — icônes UI (nouvelle conversation, envoi, historique)
- `date-fns` — formatage des dates d’aperçu des conversations

---

## 2. Arborescence des fichiers

```text
/workspace/
├── prisma/
│   └── schema.prisma
├── server/
│   ├── db/
│   │   └── prisma.ts
│   ├── types/
│   │   └── chat.ts
│   ├── validators/
│   │   └── chatValidators.ts
│   ├── services/
│   │   ├── conversationService.ts
│   │   └── aiService.ts
│   ├── routes/
│   │   └── conversations.ts
│   └── index.ts (mis à jour pour brancher les routes)
├── client/
│   ├── src/
│   │   ├── types/
│   │   │   └── chat.ts
│   │   ├── api/
│   │   │   └── conversationsApi.ts
│   │   ├── hooks/
│   │   │   └── useChat.ts
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── AppShell.tsx
│   │   │   │   └── Sidebar.tsx
│   │   │   ├── chat/
│   │   │   │   ├── ChatHeader.tsx
│   │   │   │   ├── MessageList.tsx
│   │   │   │   ├── MessageBubble.tsx
│   │   │   │   └── MessageInput.tsx
│   │   │   └── common/
│   │   │       ├── EmptyState.tsx
│   │   │       └── LoadingState.tsx
│   │   ├── pages/
│   │   │   ├── ChatPage.tsx
│   │   │   └── NotFoundPage.tsx
│   │   ├── utils/
│   │   │   ├── formatters.ts
│   │   │   └── constants.ts
│   │   ├── App.tsx
│   │   └── main.tsx
└── README.md (mis à jour par le Principal Agent, optionnel)
```

### Description de chaque fichier
- `prisma/schema.prisma` : schéma DB (Conversation, Message), datasource PostgreSQL via `DATABASE_URL`.
- `server/db/prisma.ts` : singleton PrismaClient.
- `server/types/chat.ts` : types partagés backend (DTO/entités API).
- `server/validators/chatValidators.ts` : schémas Zod pour validation des requêtes.
- `server/services/conversationService.ts` : logique CRUD des conversations/messages.
- `server/services/aiService.ts` : encapsulation appel au client Azure OpenAI préconfiguré.
- `server/routes/conversations.ts` : endpoints REST conversations/messages.
- `server/index.ts` : enregistrement des routes `/api/conversations`.
- `client/src/types/chat.ts` : types frontend (ConversationSummary, Message, payloads).
- `client/src/api/conversationsApi.ts` : fonctions fetch vers API backend.
- `client/src/hooks/useChat.ts` : orchestration état chat + appels API.
- `client/src/components/layout/AppShell.tsx` : layout principal (sidebar + zone chat).
- `client/src/components/layout/Sidebar.tsx` : liste conversations + bouton “nouvelle conversation”.
- `client/src/components/chat/ChatHeader.tsx` : titre conversation active et méta-infos.
- `client/src/components/chat/MessageList.tsx` : rendu liste messages + auto-scroll.
- `client/src/components/chat/MessageBubble.tsx` : bulle utilisateur/assistant.
- `client/src/components/chat/MessageInput.tsx` : textarea + bouton envoi + état loading.
- `client/src/components/common/EmptyState.tsx` : écran vide quand aucune conversation.
- `client/src/components/common/LoadingState.tsx` : indicateur de chargement.
- `client/src/pages/ChatPage.tsx` : page principale et composition UI.
- `client/src/pages/NotFoundPage.tsx` : fallback route inconnue.
- `client/src/utils/formatters.ts` : helpers de date/texte.
- `client/src/utils/constants.ts` : constantes UI/API.
- `client/src/App.tsx` : définition des routes frontend.
- `client/src/main.tsx` : bootstrap React.

---

## 3. Modèles de données (TypeScript)

### Backend/Frontend DTOs
```ts
interface Conversation {
  id: string;
  title: string;
  createdAt: string;
  updatedAt: string;
}

interface Message {
  id: string;
  conversationId: string;
  role: 'user' | 'assistant';
  content: string;
  createdAt: string;
}

interface ConversationWithMessages {
  id: string;
  title: string;
  createdAt: string;
  updatedAt: string;
  messages: Message[];
}

interface CreateConversationRequest {
  firstUserMessage: string;
}

interface SendMessageRequest {
  content: string;
}

interface SendMessageResponse {
  userMessage: Message;
  assistantMessage: Message;
}
```

---

## 3b. Schéma de base de données (Prisma + PostgreSQL)

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Conversation {
  id        String    @id @default(cuid())
  title     String
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  messages  Message[]

  @@index([updatedAt])
}

model Message {
  id             String       @id @default(cuid())
  conversationId String
  role           MessageRole
  content        String
  createdAt      DateTime     @default(now())

  conversation Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([conversationId, createdAt])
}

enum MessageRole {
  user
  assistant
}
```

---

## 4. Architecture des composants

- `ChatPage` (container principal)
  - Charge la liste des conversations.
  - Gère la sélection d’une conversation (via route param).
  - Injecte données/actions à `AppShell`.
- `AppShell`
  - Parent de `Sidebar` et de la zone chat.
- `Sidebar`
  - Affiche `ConversationSummary[]`.
  - Actions : sélectionner conversation, créer nouvelle conversation.
- Zone chat
  - `ChatHeader` : titre + date dernier message.
  - `MessageList` : map sur messages.
    - `MessageBubble` : style selon `role`.
  - `MessageInput` : saisie et envoi.
- États transverses via hook `useChat` pour éviter la dispersion logique.

---

## 5. Gestion d’état

- **État local React (`useState`)**
  - message input courant
  - loading d’envoi
  - erreurs UI
- **Hook custom `useChat`**
  - conversations
  - conversation active
  - messages de la conversation active
  - méthodes : `loadConversations`, `selectConversation`, `createConversation`, `sendMessage`
- **Persistance durable**
  - Côté serveur via Prisma/PostgreSQL (source de vérité)
- **Pas de state manager global externe** (Redux/Zustand non nécessaire à ce stade)

---

## 6. Routing

### Frontend (react-router-dom)
- `/` → redirection vers `/chat`
- `/chat` → `ChatPage` (sans conversation sélectionnée ou dernière conversation)
- `/chat/:conversationId` → `ChatPage` (conversation précise)
- `*` → `NotFoundPage`

### Backend (Express)
- Préfixe : `/api/conversations`

---

## 7. API Design (backend)

### 1) Lister les conversations
- **GET** `/api/conversations`
- Response 200:
```json
{
  "conversations": [
    { "id": "...", "title": "...", "createdAt": "...", "updatedAt": "..." }
  ]
}
```

### 2) Créer une conversation + première réponse assistant
- **POST** `/api/conversations`
- Body:
```json
{ "firstUserMessage": "Comment fonctionne ... ?" }
```
- Response 201:
```json
{
  "conversation": { "id": "...", "title": "...", "createdAt": "...", "updatedAt": "..." },
  "messages": [
    { "id": "...", "role": "user", "content": "...", "createdAt": "..." },
    { "id": "...", "role": "assistant", "content": "...", "createdAt": "..." }
  ]
}
```

### 3) Récupérer une conversation avec ses messages
- **GET** `/api/conversations/:conversationId`
- Response 200:
```json
{
  "conversation": {
    "id": "...",
    "title": "...",
    "createdAt": "...",
    "updatedAt": "...",
    "messages": []
  }
}
```

### 4) Envoyer un message dans une conversation existante
- **POST** `/api/conversations/:conversationId/messages`
- Body:
```json
{ "content": "Peux-tu détailler ?" }
```
- Response 201:
```json
{
  "userMessage": { "id": "...", "role": "user", "content": "...", "createdAt": "..." },
  "assistantMessage": { "id": "...", "role": "assistant", "content": "...", "createdAt": "..." }
}
```

### 5) (Optionnel V2) Renommer conversation
- **PATCH** `/api/conversations/:conversationId`
- Body: `{ "title": "Nouveau titre" }`

---

## 8. Parties complexes et solutions

1. **Contexte conversationnel pour l’IA**
   - Solution : lors d’un envoi, récupérer les N derniers messages de la conversation (ex: 20) et les transmettre au modèle pour cohérence.

2. **Persistance cohérente user+assistant**
   - Solution : transaction Prisma pour enregistrer message utilisateur puis réponse assistant ; rollback en cas d’échec.

3. **Latence de réponse IA / UX**
   - Solution : état “assistant en train d’écrire”, désactivation temporaire du bouton d’envoi pendant requête active.

4. **Reprise de conversation après fermeture app**
   - Solution : tout repose sur PostgreSQL ; au chargement de l’app, requête `GET /api/conversations` puis ouverture de la plus récente (ou aucune selon UX définie).

5. **Sécurité secrets IA**
   - Solution : utiliser uniquement `process.env.AZURE_OPENAI_*`, jamais de hardcode. Le template gère déjà le client.

---

## 9. Dépendances à installer

```bash
# Backend runtime
npm install @prisma/client zod

# Backend dev
npm install -D prisma

# Frontend
npm install react-router-dom lucide-react date-fns
```

---

## 10. Ordre d’implémentation recommandé

1. `prisma/schema.prisma` (modèle de données)
2. `server/db/prisma.ts` (client DB)
3. `server/types/chat.ts` (types backend)
4. `server/validators/chatValidators.ts` (validation API)
5. `server/services/aiService.ts` (abstraction IA)
6. `server/services/conversationService.ts` (logique métier + persistance)
7. `server/routes/conversations.ts` (endpoints)
8. `server/index.ts` (brancher routes)
9. `client/src/types/chat.ts` (types frontend)
10. `client/src/api/conversationsApi.ts` (client HTTP)
11. `client/src/hooks/useChat.ts` (state orchestration)
12. `client/src/utils/constants.ts` et `client/src/utils/formatters.ts`
13. `client/src/components/common/LoadingState.tsx` et `EmptyState.tsx`
14. `client/src/components/chat/MessageBubble.tsx`
15. `client/src/components/chat/MessageList.tsx`
16. `client/src/components/chat/MessageInput.tsx`
17. `client/src/components/chat/ChatHeader.tsx`
18. `client/src/components/layout/Sidebar.tsx`
19. `client/src/components/layout/AppShell.tsx`
20. `client/src/pages/ChatPage.tsx`
21. `client/src/pages/NotFoundPage.tsx`
22. `client/src/App.tsx` (routing)
23. `client/src/main.tsx` (boot)
24. Tests manuels via scénarios fournis (envoi, persistance, reprise)

