# CLAUDE.md — Aula 01: Fundamentos + Front Estático

## 1. Objetivo da Aula

Construir a interface visual do Mural da Turma usando apenas HTML e Tailwind CSS, com posts fixos no próprio HTML. Nenhum JavaScript ainda.

## 2. Estado Inicial Esperado

O aluno chega com:
- Node.js instalado (para o Tailwind CLI, caso usado)
- VS Code com extensão Tailwind CSS IntelliSense
- Nenhum arquivo de projeto — começa do zero nesta aula

## 3. Estado Final Esperado

Ao final da aula, o aluno tem:
- Um `index.html` funcional, abrindo direto no navegador (sem servidor)
- Tailwind carregado via CDN (`<script src="https://cdn.tailwindcss.com">`)
- Layout responsivo: cabeçalho fixo, área de formulário, lista de posts
- 2–3 posts hardcoded no HTML com nome do autor, conteúdo e botão de curtir (sem funcionalidade ainda)
- Visual coerente com o projeto final (cores, tipografia, espaçamento)

## 4. Conceitos Novos Introduzidos

- Estrutura semântica HTML5 (`header`, `main`, `article`, `section`, `form`)
- Classes utilitárias do Tailwind (flex, grid, padding, margin, cores, tipografia)
- Responsividade com breakpoints (`sm:`, `md:`, `lg:`)
- Formulário HTML (`input`, `textarea`, `button`, `label`)
- Atributo `required` e validação nativa do browser

## 5. Comandos Principais

```bash
# Nesta aula NÃO há comandos npm. Apenas abrir o arquivo no navegador.
# Alternativa recomendada: extensão Live Server no VS Code
# Clique com botão direito no index.html → "Open with Live Server"
```

## 6. Cuidados Pedagógicos

- **Tailwind via CDN primeiro:** evita toda a dor de configuração de build nesta aula. O aluno vê resultado imediato.
- **Não gere o HTML de uma vez:** construa seção por seção com os alunos, explicando cada tag semântica antes de escrever.
- **Evite classes demais de uma vez:** introduza grupos de classes (layout → espaçamento → cores → responsividade) progressivamente.
- **O formulário não precisa funcionar ainda:** deixe claro que os botões e inputs são apenas visuais agora — a lógica vem na aula 02.
- **Posts hardcoded são temporários:** explique que eles existem para visualizar o layout, não como solução final.
- **Armadilha comum:** alunos tentam estilizar "igual ao Instagram" e perdem 40min em detalhes visuais. Foque em estrutura primeiro, polimento depois.

## 7. Checkpoints da Aula

| Tempo | Checkpoint |
|---|---|
| 8h30 (30min) | `index.html` criado, Tailwind CDN carregado, título aparece no browser |
| 9h15 (45min) | Cabeçalho e área de formulário estilizados, responsivos |
| 10h00 (45min) | **Intervalo** — pelo menos o cabeçalho deve estar pronto |
| 10h45 (45min) | Primeiro post hardcoded aparece com card estilizado |
| 11h30 (45min) | 2–3 posts no HTML, botões de curtir e deletar visíveis (sem função) |
| 12h00 (30min) | Revisão, tirar dúvidas, alunos fazem pequenos ajustes visuais |
