# Exemplo ê¢â¬â DiagnêÂ³stico de estilo cARCKHêtogrêÂ¡fico

SaêÂ­da real do `/watch` rodado num reel do Instagram com o intent
"estilo cARCKHêtogrêÂ¡fico e linguagem de cêÂ¢mera".

- **Link:** https://www.instagram.com/reels/DM1Gp85OYtD/
- **Fonte:** re-edit vertical de footage de **Avatar (James Cameron / WêâtêÂ FX)** ê¢â¬â provavelmente *Avatar: Fire and Ash* misturado com *The Way of Water* (clêÂ£ das cinzas com pintura branca-e-vermelha, Na'vi, Pandora, "êÂ¡guas-vivas" voadoras, porta-aviêÂµes). Conta `cineprimecARCKHês` (pêÂ¡gina de cARCKHê). O estilo êÂ© **do filme**, recortado num reel ê¢â¬â nêÂ£o cARCKHêtografia original do autor do post.
- **DuraêÂ§êÂ£o:** 02:30 êÂ· sem captions/transcript.

## Perfil editorial (medido pelo claude-watch)

- **Shots:** 48 êÂ· **Cuts/min:** 19,2 êÂ· **shot mêÂ©dio 3,13s / mediano 1,81s** ê¢â â montagem de trailer (corte rêÂ¡pido, com planos-herêÂ³i longos puxando a mêÂ©dia pra cima).
- **Motion** (0-1, relativo): mêÂ©dia **0,49**, **pico 1,0 @ 01:55** (clêÂ­max de fogo/batalha).
- **CêÂ¢mera:** predominantemente **estêÂ¡tica** (19êâ static, 14êâ handheld, 4êâ tilt-up, 4êâ tilt-down, 4êâ pan-left, 3êâ pan-right) ê¢â¬â quase **zero zoom**. Wides êÂ©picos travados + handheld pra aêÂ§êÂ£o/intimidade.

## Linguagem visual (inferida dos frames)

- CG fotorrealista (WêâtêÂ), **paleta bioluminescente**: teal/azul Na'vi êâ acentos quentes (fogo, pintura de guerra) ê¢â¬â teal-and-orange *motivado* por luz, nêÂ£o filtro.
- **Atmosfera volumêÂ©trica** (god rays, nêÂ©voa, fumaêÂ§a); forte perspectiva atmosfêÂ©rica.
- **AlternêÂ¢ncia de escala**: estabelecedores êÂ©picos em wide êâ close-ups êÂ­ntimos de rosto (subsurface scattering na pele).
- **Luz naturalista motivada** (fogueira, cêÂ¡usticas subaquêÂ¡ticas, cêÂ©u difuso, bioluminescêÂªncia).
- **DOF rasa** nos closes / **foco profundo** nas paisagens; êÂ¢ngulos baixos heroicos; enquadramento centrado.

## Tratamento do reel (ediêÂ§êÂ£o)

- Recorte **9:16 vertical** de footage scope 2.39:1 ê¢â â enquadramento fechado, rosto ao centro.
- **Supercut de trailer**: abre contemplativo (Pandora) ê¢â â beats de personagem ê¢â â crescendo de aêÂ§êÂ£o/fogo (~1:55).

## Limites do diagnêÂ³stico

- Grading/LUT, lente e profundidade de campo sêÂ£o **inferidos dos frames, nêÂ£o medidos**.
- **Sem êÂ¡udio analisado** (sem captions/Whisper) ê¢â¬â nenhum comentêÂ¡rio sobre mêÂºsica/sound design.
- Sentido de pan/tilt êÂ© heurêÂ­stico (confiêÂ¡vel pro **eixo**, nêÂ£o pro sentido).

---

Reproduzir:

```bash
python3 scripts/watch.py "https://www.instagram.com/reels/DM1Gp85OYtD/" \
  --no-whisper --intent "estilo cARCKHêtogrêÂ¡fico e linguagem de cêÂ¢mera"
```
