# Catálogo de Medicamentos (PWA)

## Rodar local
1. Instale Node.js LTS
2. Na raiz do projeto:
   - `npm install`
   - crie `.env.local` com `OPENAI_API_KEY=...`
   - `npm run dev`
3. Abra `http://localhost:3000`

## Deploy fácil (sem programar muito)
- Vercel: importe o projeto e adicione a variável `OPENAI_API_KEY` nas env vars.

## Ícones PWA
Coloque:
- `public/icons/icon-192.png`
- `public/icons/icon-512.png`

## Recursos
- Busca na IA por nome
- Catálogo offline (IndexedDB)
- Pesquisa no catálogo por "contém"
- Foto real da caixa
- Campo e busca por EAN
- Botão "Copiar modo balcão"
