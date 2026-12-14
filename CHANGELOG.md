# Changelog — PixelForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico. Sem datas inventadas: o README não registra a
data de lançamento da versão atual.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible` em botões, links e campos), para deixar claro
  qual controle está focado.

## [1.0.0]

Versão atual publicada (número no selo do `README.md`). Recursos conforme
descrito no `README.md`:

- Estúdio de pixel art no navegador em arquivo único (`index.html`),
  HTML + CSS + JS puro, zero dependências e pt-BR, funcionando com mouse e
  toque.
- Desenho em grades 16×16, 32×32 e 64×64, com zoom e grade de referência.
- Ferramentas de lápis, borracha, balde de tinta, linha, conta-gotas e
  espelho horizontal, com atalhos de teclado.
- Paleta com 24 cores (incluindo as cores da Lia), cor personalizada e cores
  recentes.
- Animação por frames: adicionar, duplicar e apagar frames, onion skin e
  prévia animada de 1 a 24 FPS.
- Exportar sprite sheet em PNG (frames lado a lado) e JSON com as posições
  de cada frame; importar imagem para editar por cima.
- Desfazer/refazer (`Ctrl+Z` / `Ctrl+Y`) e salvamento automático no
  navegador (`localStorage`).
- Exemplo da Lia 16×16 pronto ao abrir.
