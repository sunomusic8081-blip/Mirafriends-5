# Deploy do MiraFriends SITE no Render

1. Envie o conteúdo deste ZIP para um repositório GitHub.
2. No Render, crie **New → Static Site** e conecte o repositório.
3. Configure Build Command `npm install && npm run build`.
4. Configure Publish Directory `dist`.
5. Adicione `VITE_API_URL` apontando para o backend publicado.
6. Em Redirects/Rewrites, adicione `/*` → `/index.html` com ação `Rewrite`.
7. Copie a URL final do site e inclua sua origem em `CORS_ORIGINS` no serviço do servidor.

O frontend não usa `npm start`: é um site estático. O backend é outro serviço.
