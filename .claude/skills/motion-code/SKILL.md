# Motion Code — vídeo de referência vira animação em código

Técnica para gerar vídeos promocionais em motion graphics a partir de um vídeo de referência do Pinterest ou de qualquer fonte visual.

## Fluxo

1. Escolha um vídeo de referência (Pinterest "motion graphic", Dribbble, etc.)
2. No claude.ai, envie o MP4 de referência + logo em SVG ou PNG
3. Cole o prompt abaixo com suas cenas e tempos
4. O Claude devolve análise + código HTML/Canvas/SVG de animação JavaScript
5. Baixe o arquivo, abra no navegador e export com o HyperFrames ou Lemo Opuscar

## Prompt base

```
Analise este vídeo de referência (composição, estilo, estrutura, ritmo, cores, tipografia) e recrie uma animação JavaScript vertical 9:16 de 20 segundos para [sua marca/produto], usando meu logo em anexo, com as seguintes cenas e tempos:

Cena 1 (0–5s): [o que aparece]
Cena 2 (5–10s): [o que aparece]
Cena 3 (10–15s): [o que aparece]
Cena 4 (15–20s): [o que aparece]

Mantenha o estilo do vídeo de referência (cores, tipografia, ritmo), mas com o meu conteúdo. Entregue como um único arquivo HTML auto-executável, vertical 9:16 (1080×1920 px), animação em loop ou uma passagem só (diga qual).
```

## Para série de reels

Para produção em série, prefira o HyperFrames (captura quadro a quadro com revisão) ou o Lemo Opuscar (60+ estilos de animação pré-testados) em vez de repetir este prompt no chat toda vez.

## Avisos

- Estilo pode, cópia não: use o vídeo de referência como direção, não como molde — troque logo, cores e texto pelos seus
- Resultado varia com a iteração — peça ajustes até ficar bom
- Esta técnica usa o claude.ai com upload de arquivo; funciona melhor com Opus 5.5 ou Sonnet mais recente

## Fonte

Baseado no reel do Rafael Franco (@rafaelfranco.ia, 10/10/2026). Técnica de prompt pública.
