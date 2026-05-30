# Mural da Turma — HTML + Tailwind CSS 🎨

Timeline estilo rede social feita com **HTML puro e Tailwind CSS via CDN**.
Zero instalação, zero terminal, zero JavaScript. Abre direto no browser.

## Como rodar

```bash
# Opção 1 — VS Code (recomendado)
# Instale a extensão "Live Server" e clique em "Go Live" na barra inferior

# Opção 2 — Abrir direto
# Dê dois cliques no arquivo index.html
```

## Estrutura

```
mural-turma-html-tailwind/
├── index.html          → página principal (posts fixos, formulário visual)
├── extra/
│   └── index.html      → versão com dark mode + posts funcionais (JS vanilla)
├── imagens/
│   ├── notebook-codigo.jpg
│   └── trabalho-equipe.jpg
└── IMAGENS.md          → lista de URLs de imagens para usar nos posts
```

---

## ✨ Prompt para recriar este projeto com IA

> Cole este prompt no ChatGPT, Claude ou qualquer IA e receba o projeto completo.

```
Crie um arquivo index.html completo para um projeto chamado "Mural da Turma".
É uma timeline estilo rede social feita APENAS com HTML5 e Tailwind CSS via CDN.
Sem JavaScript funcional, sem frameworks, sem instalação necessária.

─── CONFIGURAÇÃO DO TAILWIND ───────────────────────────────────────────────
Carregue via CDN: <script src="https://cdn.tailwindcss.com"></script>
Configure o tema inline no script:
  tailwind.config = {
    darkMode: 'class',
    theme: { extend: { colors: { primaria: '#6366f1', secundaria: '#e0e7ff' } } }
  }

─── ESTRUTURA DA PÁGINA ────────────────────────────────────────────────────
<header> sticky, sombra suave (shadow-md), fundo branco:
  - Título "📋 Mural da Turma" em indigo-600 e bold
  - Subtítulo "Compartilhe algo com a galera" em gray-500
  - Badge "3 posts" em indigo-100/text-indigo-700 com borda arredondada

<main> centralizado max-w-2xl com padding:
  - Seção de formulário
  - Lista de posts

<footer> centralizado: "Feito com 💜 no curso Do Zero ao Deploy · Aula 01"

─── FORMULÁRIO ─────────────────────────────────────────────────────────────
Card branco rounded-2xl shadow com:
  - Título "Novo post"
  - Campo "Seu nome": input text, maxlength=50, placeholder "Ex: Ana Silva", required
  - Campo "O que você quer compartilhar?": textarea rows=3, maxlength=280,
    placeholder "Escreva aqui... (máx. 280 caracteres)", resize-none
  - Contador estático "0 / 280" alinhado à direita abaixo do textarea
  - Campo "URL de imagem": input url, opcional (escreva "(opcional)" no label)
  - Botão "Publicar": fundo indigo-600, hover indigo-700, texto branco, rounded-lg

─── POSTS HARDCODED (3 posts) ──────────────────────────────────────────────
Cada post é um <article> com card branco rounded-2xl shadow.
Posts COM imagem têm overflow-hidden para respeitar o border-radius.

Estrutura de cada card:
  [imagem opcional — w-full h-48 object-cover]
  <div class="p-5">
    [avatar circular com inicial do nome + nome do autor + data]
    [conteúdo do post]
    [rodapé: botão curtir | espaço flex | botão deletar]
  </div>

Avatar: div 36x36px rounded-full, inicial do nome em bold,
cor de fundo diferente por letra (use indigo para C, emerald para A, amber para R).

Botão curtir: ícone de coração SVG (stroke, não filled) + texto "X curtidas",
hover muda para indigo-600.

Botão deletar: ícone de lixeira SVG + texto "Deletar",
hover muda para red-500, alinhado à direita.

─── OS 3 POSTS ─────────────────────────────────────────────────────────────
POST 1:
  autor: Carlos Mendes | inicial: C | cor avatar: indigo
  imagem: https://picsum.photos/seed/coding/600/400
  conteúdo: "Terminei meu primeiro projeto fullstack! Foram 4 aulas mas valeu
  cada minuto. Agora tá no ar de verdade — minha família conseguiu acessar
  pelo celular 🎉"
  data: "16 mai. às 08:42" | curtidas: 12

POST 2:
  autor: Ana Beatriz | inicial: A | cor avatar: emerald
  sem imagem
  conteúdo: "Gente, Tailwind CSS é incrível! Nunca pensei que ia conseguir
  deixar uma página tão bonita sem escrever CSS do zero. Recomendo muito
  pra quem tá começando."
  data: "16 mai. às 09:15" | curtidas: 7

POST 3:
  autor: Rafael Torres | inicial: R | cor avatar: amber
  imagem: https://picsum.photos/seed/team/600/400
  conteúdo: "Olha o que aprendi hoje: a diferença entre front-end e back-end.
  Front é o que o usuário vê, back é o que acontece nos bastidores. Nosso
  mural vai ter os dois rodando juntos até o final do curso!"
  data: "16 mai. às 10:03" | curtidas: 3

─── REQUISITOS GERAIS ──────────────────────────────────────────────────────
- Idioma: português brasileiro em tudo (texto, comentários, labels)
- Semântica: usar header, main, article, section, footer corretamente
- Responsivo: layout funciona em mobile e desktop
- Comentários no HTML explicando cada seção (didático para alunos)
- Os botões curtir e deletar são VISUAIS apenas (sem JavaScript funcional)
- Transições suaves nos hovers: transition-colors duration-150
- Arquivo único: tudo em um só index.html
```

---

## ✨ Prompt para a versão EXTRA (dark mode + posts funcionais)

> Para gerar o `extra/index.html` — o desafio avançado da aula:

```
Crie um arquivo index.html para "Mural da Turma — Extra".
Usa HTML5, Tailwind CSS via CDN e JavaScript vanilla.
É a versão avançada do projeto básico, com 3 funcionalidades novas.

─── BASE ────────────────────────────────────────────────────────────────────
Mesma estrutura visual do projeto básico (cabeçalho, formulário, 3 posts, rodapé).
Mesma configuração do Tailwind com darkMode: 'class'.
Imagens: caminhos relativos ../imagens/notebook-codigo.jpg e ../imagens/trabalho-equipe.jpg

─── FUNCIONALIDADE 1: DARK MODE ─────────────────────────────────────────────
Botão no cabeçalho com id="btn-tema" e id="icone-tema" (começa com 🌙):
  - onclick chama alternarTema()
  - toggle da classe 'dark' no document.documentElement
  - Salva no localStorage: localStorage.setItem('tema', 'escuro'/'claro')
  - Ao carregar: lê localStorage e aplica o tema salvo

Todas as seções precisam de pares de classes dark::
  bg-white → dark:bg-gray-900
  text-gray-800 → dark:text-gray-100
  text-gray-500 → dark:text-gray-400
  border-gray-100 → dark:border-gray-700
  bg-gray-100 (body) → dark:bg-gray-950
  inputs: dark:bg-gray-800 dark:border-gray-600 dark:text-gray-100
  Adicione transition-colors duration-300 em todos os elementos

─── FUNCIONALIDADE 2: CONTADOR DE CURTIDAS COM COR ──────────────────────────
Cada span do contador tem: class="contador-curtidas" data-curtidas="12"
Posts com > 10 curtidas já começam com: text-indigo-600 font-bold (dark:text-indigo-400)
Posts com ≤ 10 curtidas começam com: text-gray-500 (dark:text-gray-400)

Função curtirPost(botao):
  - Lê parseInt(contador.dataset.curtidas) e incrementa
  - Atualiza o texto: "X curtida" ou "X curtidas"
  - Se curtidas > 10: remove text-gray-500, adiciona text-indigo-600 font-bold
  - Se ≤ 10: remove text-indigo-600 font-bold, adiciona text-gray-500

─── FUNCIONALIDADE 3: ADICIONAR POSTS VIA JS ────────────────────────────────
Formulário com id="formulario-post" e onsubmit="adicionarPost(event)"
Textarea com oninput="atualizarContador(this)"

Campo de imagem via UPLOAD (não URL):
  <input type="file" id="input-imagem" accept="image/*" onchange="selecionarImagem(event)" class="hidden">
  <label for="input-imagem"> estilizado com border-dashed como botão de upload
  Prévia: <img id="previa-imagem" class="hidden w-full h-40 object-cover rounded-lg mt-2">
  Botão remover: aparece junto com a prévia, onclick="removerImagem()"

Função selecionarImagem(evento):
  - arquivo = evento.target.files[0]; if (!arquivo) return
  - if (window._urlAtual) URL.revokeObjectURL(window._urlAtual)
  - window._urlAtual = URL.createObjectURL(arquivo)
  - document.getElementById('previa-imagem').src = window._urlAtual
  - document.getElementById('previa-imagem').classList.remove('hidden')
  - mostra botão de remover

Função removerImagem():
  - URL.revokeObjectURL(window._urlAtual); window._urlAtual = null
  - limpa o input e esconde a prévia

Função atualizarContador(textarea):
  - Atualiza texto "X / 280" em tempo real
  - Muda cor: ≤ 20 restantes → text-red-500 font-semibold
              ≤ 60 restantes → text-amber-500
              resto          → text-gray-400

Função gerarCorAvatar(nomeAutor):
  - Array de 6 classes (indigo, emerald, amber, rose, sky, purple)
  - Retorna cores[nomeAutor.charCodeAt(0) % 6]
  - Inclui variantes dark: para cada cor

Função adicionarPost(evento):
  - evento.preventDefault()
  - Lê autor, conteudo, imagemUrl dos inputs
  - Monta o HTML do card como template string (mesmo visual dos cards fixos)
  - imagemUrl: inclui <img onerror="this.remove()"> se preenchido
  - insertAdjacentHTML('afterbegin', ...) no elemento id="lista-posts"
  - Chama atualizarContadorPosts()
  - Reseta o formulário: document.getElementById('formulario-post').reset()

Função deletarPost(botao):
  - botao.closest('article').remove()
  - Chama atualizarContadorPosts()

Função atualizarContadorPosts():
  - Conta os <article> em #lista-posts
  - Atualiza o badge id="contador-posts" no cabeçalho

─── REQUISITOS ──────────────────────────────────────────────────────────────
- Todo JavaScript em um bloco <script> antes de </body>, bem comentado
- Português brasileiro em tudo
- Comentários explicando cada função (é material didático)
- Arquivo vai ficar em extra/index.html (as imagens estão em ../imagens/)
```
