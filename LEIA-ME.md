# Site link (link da bio) da Quality Pré-Moldados

Página estática, sem build. Baseada na prévia aprovada na conversa
"Criar site link Quality" (ChatGPT, projeto Algusto), 28/11/2026.

- `index.html`: página única (fundo grafite, logo centralizada, 3 botões).
- `logo-quality.webp` / `logo-quality.png`: logo recortada da prévia gerada
  pelo ChatGPT (não é vetor; trocar quando houver o arquivo oficial).
- `og-quality.jpg`: imagem de compartilhamento.
- `referencias/`: imagens de origem (não precisam ir para o ar).

Botões:
1. Pedir orçamento no WhatsApp: wa.me/556493376137 com mensagem pronta
   (número registrado no WhatsApp sem o nono dígito).
2. Ver modelos de churrasqueiras: mesmo WhatsApp, pedindo fotos.
3. Instagram: instagram.com/quality_premoldados.

Conferir localmente: `node scripts/servir-site.js sites/quality-linkbio 4310`
e abrir http://localhost:4310.

Publicação (pendente): repositório no GitHub + projeto na Vercel apontando
para esta pasta (Framework: Other, sem comando de build, saída = raiz).
