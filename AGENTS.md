<!-- CRIEFY:CONTEXTO -->
# Instruções compartilhadas do projeto (CrieFy)

Antes de planejar ou alterar arquivos, leia `CLAUDE.md` integralmente. Ele contém as regras obrigatórias do produto, do template, da paleta e do fluxo de construção. O pedido textual do usuário define o produto; o template define somente o visual.

<!-- CRIEFY:MEMORIA:INICIO -->
# Memória do projeto (mantida pelo CrieFy)

Este arquivo é escrito automaticamente. Ele existe para que o trabalho
continue consistente quando o motor de IA opera (Claude Code ↔ GPT Codex ↔ Antigravity).
**Leia antes de agir e não recomece o que já está feito.**

## O que já foi feito (Histórico de Turnos)

- Turno: Usuário pediu "# CRIAR SAAS COMPLETO — FIT LUNA AI ## Plataforma inteligente para academias, personal trainers e estúdios fitness Desen" → Prompt is too long _(criefy)_ — 2026-12-08
- Turno: Usuário pediu "sim" → ### FIT LUNA AI — Plataforma Completa Entregue O SaaS de gestão fitness está pronto e funcionando na prévia, com todos os módulos operaciona _(criefy)_ — 2026-12-08
- Turno conversacional: "ok" _(criefy)_ — 2026-12-08
- Turno: Usuário pediu "sim claro ok" → ### FIT LUNA AI — Localização integrada e planos comerciais editáveis O sistema ganhou a seção de localização com mapa real e passou a permi _(criefy)_ — 2026-12-08

## Imagens e Identidade Visual (DIRETRIZ OFICIAL CRIEFY)

1. TODA FOTO DO SITE sai de `node .zheus/imagem.cjs "descrição" assets/nome.jpg 1600x900 --busca "assunto em inglês"`. A plataforma tenta o Gemini, depois um banco de fotos livre e, sem foto, desenha uma ilustração do assunto. Use no código o caminho devolvido em `usarNoCodigo`.
2. É TERMINANTEMENTE PROIBIDO usar links de imagens do Unsplash (images.unsplash.com), Pexels, Pixabay, Google ou de outros sites, e baixar imagens com curl ou wget: link externo quebra, repete foto e pode ter direito autoral. Os `src` das imagens devem apontar EXCLUSIVAMENTE para caminhos locais salvos em assets/ (ou o caminho devolvido em `usarNoCodigo`).
3. LINKS FORNECIDOS PELO CRIADOR: Sempre que o usuário fornecer URLs de imagens ou logos, incorpore-os com prioridade máxima.

## Aplicações e Sites com Geração de Imagem por IA:
Se o site/projeto que você está criando for um SaaS de Geração de Imagens ou tiver botão "Gerar Imagem":
- O JavaScript do index.html DEVE fazer requisição para o endpoint nativo do servidor CrieFy:
  `const res = await fetch("/api/ai/generate-image", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ prompt: textoDoPrompt, aspectRatio: "1:1" }) });`
  `const data = await res.json(); const urlRealDaImagem = data.imageUrl;`
- Não use serviços de imagem de terceiros nem imagens falsas: use sempre a API do CrieFy acima.

## Prévia sempre visível (OBRIGATÓRIO)

1. Depois de editar qualquer HTML ou JavaScript, rode `node .zheus/checar-previa.cjs` antes de encerrar. Se ele apontar erro, corrija exatamente o ponto indicado e rode de novo até ele responder "Prévia OK".
2. Ao acrescentar CSS dentro de um <style>, insira as regras ANTES do </style>; nunca apague o </style> nem o </script>. Em HTML, <script ... />, <iframe ... /> e <style /> não fecham a tag.
3. Se o usuário disser que a prévia sumiu, ficou preta, branca ou vazia, rode primeiro `node .zheus/checar-previa.cjs` e corrija o que ele apontar antes de qualquer outra mudança. Não reescreva o projeto inteiro para isso.
4. Em arquivos grandes, prefira edições pontuais (Edit) a reescrever o arquivo inteiro: arquivo cortado ao salvar deixa a página sem o final.

<!-- CRIEFY:MEMORIA:FIM -->
