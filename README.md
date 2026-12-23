# Desmontador Mugen

Exporta os sprites de um personagem de M.U.G.E.N (SFF v1 e v2) direto no navegador, sem enviar nada a servidor.

- Um PNG por frame: `0001_idle_F1.png`
- Pastas `character/` e `FX/` (separação automática, pode errar em alguns personagens)
- Escolha de paleta (.act ou interna) e `indice.csv` com eixos e ticks
- Exportação em paralelo e opção Turbo (compressão rápida: indicada para sprites grandes, zip maior)

## Modo cenário

- `cenario/`: estágio remontado em PNG, frame a frame
- `camadas/`: cada camada separada
- `frames.csv`: duração de cada frame em ticks (60 = 1 s)
- Limites: `[BGCtrl]` é ignorado; câmera parada no centro (sem deslocamento ou distorção de parallax)

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
