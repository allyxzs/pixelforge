# 🎨 PixelForge

<p align="center">
  <img src="https://img.shields.io/badge/PixelForge-1.0.0-ff5c8a?style=for-the-badge" alt="PixelForge 1.0.0">
  <img src="https://img.shields.io/badge/HTML_CSS_JS-ff5c8a?style=for-the-badge" alt="HTML CSS JS">
  <img src="https://img.shields.io/badge/Zero_dependencias-brightgreen?style=for-the-badge" alt="Zero dependencias">
  <img src="https://img.shields.io/badge/pt--BR-blue?style=for-the-badge" alt="pt-BR">
</p>

**Estúdio de pixel art direto no navegador** — desenhe, anime por frames e
exporte sua sprite sheet em PNG + JSON, sem instalar nada. Feito para quem faz
sprites de jogos (como a Lia, do *Lia Adventure*) e quer desenhar no formato
certo, na hora, até no celular.

<p align="center">
  <img src="assets/demo.gif" alt="Lia piscando — animação feita no PixelForge" width="320">
</p>

<p align="center">
  <img src="assets/demo-geral.gif" alt="PixelForge: editor e sprite sheet exportada" width="860">
</p>

---

## ✨ O que dá pra fazer

- **Desenhar** em grades **16×16, 32×32 e 64×64**, com zoom e grade de referência
- **Ferramentas**: lápis, borracha, balde de tinta, linha, conta-gotas e **espelho** horizontal
- **Paleta** com 24 cores — incluindo as cores da Lia — + cor personalizada e cores recentes
- **Animação por frames**: adicionar, duplicar e apagar frames, **onion skin** (vê o frame anterior fantasma), prévia animada com velocidade de **1 a 24 FPS**
- **Exportar sprite sheet em PNG** (frames lado a lado) **+ JSON** com as posições de cada frame — pronto pra usar no jogo
- **Importar** qualquer imagem para editar por cima
- **Desfazer / refazer** (Ctrl+Z / Ctrl+Y) e **salvamento automático** no navegador
- **Atalhos de teclado**: `B` lápis · `E` borracha · `G` balde · `L` linha · `I` conta-gotas · `Espaço` animar
- **Exemplo da Lia**: abre com uma Lia 16×16 pronta — edite ela ou apague e comece do zero
- Funciona com **mouse e toque** (celular e tablet)

## 🖥️ O editor

![Editor do PixelForge com a Lia de exemplo](assets/print-editor.png)

## 📦 A sprite sheet exportada

![Sprite sheet exportada: Lia piscando, 2 frames](assets/print-export.png)

A exportação gera dois arquivos:

- `pixelforge-spritesheet.png` — os frames lado a lado, na ordem da lista
- `pixelforge-spritesheet.json` — tamanho do frame, FPS e a posição `(x, y, w, h)` de cada frame

```json
{
  "frameWidth": 16,
  "frameHeight": 16,
  "fps": 8,
  "frames": 2,
  "layout": "horizontal",
  "framesMeta": [
    { "index": 0, "x": 0, "y": 0, "w": 16, "h": 16 },
    { "index": 1, "x": 16, "y": 0, "w": 16, "h": 16 }
  ]
}
```

---

## 🚀 Como usar

Abra o `index.html` no navegador — ou use a versão publicada no GitHub Pages:

👉 **https://allyxzs.github.io/pixelforge/**

Não precisa instalar nada, não precisa de conta, não precisa de internet depois
de carregado. Suas artes ficam salvas automaticamente neste navegador
(`localStorage`).

---

## ✅ Verificado

Testado de ponta a ponta num navegador headless, sem erros de JavaScript:

- Lia de exemplo carregada (olho azul conferido pixel a pixel)
- Lápis, balde, linha e conta-gotas desenhando e pegando a cor certa
- Desfazer restaura o pixel original; refazer traz o traço de volta
- Frames: duplicar e adicionar somam 3 frames; animação troca de frame
- Exportação PNG: sprite sheet 48×16 (3 frames de 16×16) válida
- Exportação JSON: metadados com as posições dos 3 frames
- Salvamento automático: recarregou a página e o desenho estava lá

## ⚠️ Limites honestos

- **Um projeto por navegador**: o salvamento automático guarda só o desenho
  atual — exporte o PNG/JSON para não perder nada ao trocar de aparelho.
- **Trocar a grade apaga o desenho**: mudar de 16×16 para 32×32 começa um
  canvas novo (o app avisa antes).
- **Sem camadas**: cada frame é uma camada só — para composições complexas,
  exporte e combine num editor de imagens.
- **Importação achata a imagem**: a imagem importada é reduzida para o tamanho
  da grade, sem suavização (para manter o visual pixelado).

---

## 📁 Estrutura

```text
pixelforge/
├── index.html   # app completo: HTML + CSS + JS, zero dependências
└── assets/
    ├── demo.gif          # Lia piscando
    ├── demo-geral.gif    # editor + sprite sheet
    ├── print-editor.png  # o editor com a Lia
    └── print-export.png  # a sprite sheet exportada
```

Licença MIT.
