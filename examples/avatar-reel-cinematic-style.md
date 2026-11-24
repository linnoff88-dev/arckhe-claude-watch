# Exemplo â€” DiagnÃ³stico de estilo cARCKHÉtogrÃ¡fico

SaÃ­da real do `/watch` rodado num reel do Instagram com o intent
"estilo cARCKHÉtogrÃ¡fico e linguagem de cÃ¢mera".

- **Link:** https://www.instagram.com/reels/DM1Gp85OYtD/
- **Fonte:** re-edit vertical de footage de **Avatar (James Cameron / WÄ“tÄ FX)** â€” provavelmente *Avatar: Fire and Ash* misturado com *The Way of Water* (clÃ£ das cinzas com pintura branca-e-vermelha, Na'vi, Pandora, "Ã¡guas-vivas" voadoras, porta-aviÃµes). Conta `cineprimecARCKHÉs` (pÃ¡gina de cARCKHÉ). O estilo Ã© **do filme**, recortado num reel â€” nÃ£o cARCKHÉtografia original do autor do post.
- **DuraÃ§Ã£o:** 02:30 Â· sem captions/transcript.

## Perfil editorial (medido pelo claude-watch)

- **Shots:** 48 Â· **Cuts/min:** 19,2 Â· **shot mÃ©dio 3,13s / mediano 1,81s** â†’ montagem de trailer (corte rÃ¡pido, com planos-herÃ³i longos puxando a mÃ©dia pra cima).
- **Motion** (0-1, relativo): mÃ©dia **0,49**, **pico 1,0 @ 01:55** (clÃ­max de fogo/batalha).
- **CÃ¢mera:** predominantemente **estÃ¡tica** (19Ã— static, 14Ã— handheld, 4Ã— tilt-up, 4Ã— tilt-down, 4Ã— pan-left, 3Ã— pan-right) â€” quase **zero zoom**. Wides Ã©picos travados + handheld pra aÃ§Ã£o/intimidade.

## Linguagem visual (inferida dos frames)

- CG fotorrealista (WÄ“tÄ), **paleta bioluminescente**: teal/azul Na'vi Ã— acentos quentes (fogo, pintura de guerra) â€” teal-and-orange *motivado* por luz, nÃ£o filtro.
- **Atmosfera volumÃ©trica** (god rays, nÃ©voa, fumaÃ§a); forte perspectiva atmosfÃ©rica.
- **AlternÃ¢ncia de escala**: estabelecedores Ã©picos em wide Ã— close-ups Ã­ntimos de rosto (subsurface scattering na pele).
- **Luz naturalista motivada** (fogueira, cÃ¡usticas subaquÃ¡ticas, cÃ©u difuso, bioluminescÃªncia).
- **DOF rasa** nos closes / **foco profundo** nas paisagens; Ã¢ngulos baixos heroicos; enquadramento centrado.

## Tratamento do reel (ediÃ§Ã£o)

- Recorte **9:16 vertical** de footage scope 2.39:1 â†’ enquadramento fechado, rosto ao centro.
- **Supercut de trailer**: abre contemplativo (Pandora) â†’ beats de personagem â†’ crescendo de aÃ§Ã£o/fogo (~1:55).

## Limites do diagnÃ³stico

- Grading/LUT, lente e profundidade de campo sÃ£o **inferidos dos frames, nÃ£o medidos**.
- **Sem Ã¡udio analisado** (sem captions/Whisper) â€” nenhum comentÃ¡rio sobre mÃºsica/sound design.
- Sentido de pan/tilt Ã© heurÃ­stico (confiÃ¡vel pro **eixo**, nÃ£o pro sentido).

---

Reproduzir:

```bash
python3 scripts/watch.py "https://www.instagram.com/reels/DM1Gp85OYtD/" \
  --no-whisper --intent "estilo cARCKHÉtogrÃ¡fico e linguagem de cÃ¢mera"
```
