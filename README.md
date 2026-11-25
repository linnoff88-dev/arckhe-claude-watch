# /watch

**DêÂª ao Claude a capacidade de assistir qualquer vêÂ­deo.**

> Cole uma URL ou um arquivo local e o Claude *assiste* ê¢â¬â **extraêÂ§êÂ£o de frames por corte de cena** (um frame por corte, nêÂ£o a cada N segundos), um **microscêÂ³pio do hook 0-10s** (frames densos + Whisper word-level na abertura, onde todo vêÂ­deo ganha ou perde sua atenêÂ§êÂ£o), **mêÂ©tricas editoriais de pacing com motion por shot** e **auto-save opcional no Obsidian**, pra um vêÂ­deo assistido virar uma entrada conectada no wiki sem copia-e-cola.

Claude Code:
```
/plugin marketplace add linnoff88-dev/claude-watch
/plugin install watch@claude-watch
```

claude.ai (web): [baixe o `watch.skill`](https://github.com/linnoff88-dev/claude-watch/releases/latest) e solte em Settings ê¢â â Capabilities ê¢â â Skills.

Codex / skills genêÂ©ricas:
```bash
git clone https://github.com/linnoff88-dev/claude-watch.git ~/.codex/skills/watch
```

Zero config pra comeêÂ§ar ê¢â¬â `yt-dlp` e `ffmpeg` se instalam no primeiro run via `brew` no macOS (Linux/Windows imprimem os comandos exatos). Captions cobrem a maioria dos vêÂ­deos pêÂºblicos de graêÂ§a. Chave da API Whisper sêÂ³ êÂ© necessêÂ¡ria quando o vêÂ­deo nêÂ£o tem legenda. Aponte `$WATCH_VAULT_DIR` pro seu vault Obsidian pra ligar o auto-save, ou deixe sem setar que a skill pula a etapa de ingest em silêÂªncio.

## O que tem dentro

- **ExtraêÂ§êÂ£o de frames por corte de cena** ê¢â¬â `scripts/frames.py` pega um frame por shot detectado via `select=gt(scene,...)` do ffmpeg, nêÂ£o um tick uniforme a cada N segundos. O custo de token fica plano em vêÂ­deo longo porque o nêÂºmero de frames êÂ© limitado pela quantidade de cortes, nêÂ£o pela duraêÂ§êÂ£o.
- **MicroscêÂ³pio do hook 0-10s** ê¢â¬â `scripts/hook.py` roda uma passada mais densa a 2 fps nos primeiros 10 segundos + um transcript Whisper word-level, pro relatêÂ³rio dizer o que estava na tela *conforme cada palavra caêÂ­a*. Os 10 primeiros segundos sêÂ£o onde todo vêÂ­deo ganha ou perde sua atenêÂ§êÂ£o.
- **MêÂ©tricas editoriais de pacing, motion e cêÂ¢mera** ê¢â¬â `scripts/pacing.py` calcula cortes/min, duraêÂ§êÂ£o mêÂ©dia/mediana de shot, **motion por shot via ffmpeg `signalstats`** (delta de luma YDIF) e **movimento de cêÂ¢mera por shot** (pan / tilt / zoom / estêÂ¡tico / handheld via ffmpeg `vidstabdetect`) ê¢â¬â tudo sem opencv. O shot mais agitado tambêÂ©m guia a escolha das hero frames. DêÂ¡ pra raciocinar sobre ritmo como um editor faz.
- **`report.md` estruturado com marcadores de preenchimento** ê¢â¬â `scripts/report.py` emite um relatêÂ³rio de esquema fixo (TL;DR, momentos-chave, breakdown do hook, perfil editorial, citaêÂ§êÂµes, entidades, conceitos, transcript) onde as seêÂ§êÂµes narrativas sêÂ£o marcadores explêÂ­citos `<!-- pending Claude fill: ... -->`. O Claude tem uma lista de tarefas pra percorrer antes do ingest, nêÂ£o um doc em branco.
- **Auto-save opcional no Obsidian** ê¢â¬â o Step 4.4 monta o relatêÂ³rio em `$VAULT_DIR/raw/watched/<slug>/` e abre via URL scheme `obsidian://`. O Step 4.5 oferece o ingest no wiki do vault. Os dois passos pulam limpo quando nenhum vault êÂ© detectado. O caminho do vault vem de `$WATCH_VAULT_DIR` ou êÂ© auto-detectado em `~/Second brain/`, `~/Documents/Obsidian/`, `~/Obsidian/`.

O pipeline-base ê¢â¬â download yt-dlp, frames ffmpeg, backends Groq/OpenAI Whisper, o modo focado `--start`/`--end`, o hook de SessionStart e a instalaêÂ§êÂ£o multi-superfêÂ­cie ê¢â¬â vem do projeto original `claude-video` e funciona sem mudanêÂ§a (ver [CrêÂ©ditos](#crêÂ©ditos)).

---

O Claude lêÂª uma pêÂ¡gina, roda um script, navega um repo. O que ele nêÂ£o faz, de fêÂ¡brica, êÂ© *assistir um vêÂ­deo*. VocêÂª cola um link do YouTube e ele tem que adivinhar pelo têÂ­tulo ou puxar um transcript que perde 90% do que estêÂ¡ na tela.

Com o `/watch` vocêÂª cola uma URL ou um caminho local, faz uma pergunta, e o Claude baixa o vêÂ­deo, extrai frames numa taxa auto-escalada, puxa um transcript com timestamp (captions grêÂ¡tis quando hêÂ¡, Whisper como fallback) e `Read` cada frame como imagem. Na hora de responder, ele *viu* o vêÂ­deo e *ouviu* o êÂ¡udio.

```
/watch https://youtu.be/dQw4w9WgXcQ o que acontece aos 30 segundos?
```

## Por que isso existe

ConstruêÂ­ isso porque vivo usando vêÂ­deo pra acompanhar conteêÂºdo. Se vejo um vêÂ­deo do YouTube bombando, quero saber como o criador estruturou o gancho ê¢â¬â o que estêÂ¡ na tela nos 3 primeiros segundos, o que ele falou, por que funcionou. Isso significava assistir na mêÂ£o com um bloco de notas. Agora eu sêÂ³ colo a URL e pergunto.

A outra metade êÂ© resumo. A maioria dos vêÂ­deos nêÂ£o merece 20 minutos da minha atenêÂ§êÂ£o. Eu passo a URL pro Claude, ele puxa o transcript e me diz o que de fato aconteceu. Se o visual importa, os frames vêÂªm junto. Se êÂ© um podcast ou talking head, o transcript basta.

O Claude êÂ© êÂ³timo em ler e sintetizar ê¢â¬â mas atêÂ© agora vêÂ­deo era o êÂºnico input que eu nêÂ£o conseguia passar pra ele. Colar um link do YouTube nêÂ£o dava nada êÂºtil. O `/watch` fecha essa lacuna.

## Pra que as pessoas usam

**Analisar conteêÂºdo de outra pessoa.** `/watch https://youtu.be/<video-viral> que gancho eles abriram?` O Claude olha os primeiros frames, lêÂª o transcript de abertura, quebra a estrutura. O mesmo pra ad creative, lanêÂ§amento de concorrente, intro de podcast ê¢â¬â qualquer coisa onde o *como* importa tanto quanto o *quêÂª*.

**Diagnosticar um bug por vêÂ­deo.** Te mandam um screen recording de algo quebrado. `/watch bug-repro.mov o que estêÂ¡ dando errado?` O Claude assiste a gravaêÂ§êÂ£o, acha o frame onde o problema aparece, descreve o que estêÂ¡ na tela e muitas vezes pega a causa sem vocêÂª nunca abrir o arquivo.

**Resumir um vêÂ­deo.** `/watch https://youtu.be/<coisa-longa> resume isso` faz o êÂ³bvio ê¢â¬â puxa a estrutura, os momentos-chave, o que foi realmente dito e mostrado. Mais rêÂ¡pido que assistir em 2x.

## Como funciona

1. **VocêÂª cola um vêÂ­deo e uma pergunta.** URL (tudo que o yt-dlp suporta ê¢â¬â YouTube, Loom, TikTok, X, Instagram, e mais umas centenas) ou um caminho local (`.mp4`, `.mov`, `.mkv`, `.webm`).
2. **O `yt-dlp` baixa.** Pra URLs, num diretêÂ³rio de trabalho temporêÂ¡rio. Pra arquivos locais, sem download ê¢â¬â sêÂ³ êÂ© sondado no lugar.
3. **O `ffmpeg` extrai frames numa taxa auto-escalada.** O orêÂ§amento de frames êÂ© consciente da duraêÂ§êÂ£o: ê¢â°Â¤30s pega ~30 frames, 30-60s pega ~40, 1-3min pega ~60, 3-10min pega ~80, mais longo pega 100 esparso. Tetos rêÂ­gidos: 2 fps, 100 frames. JPEGs a 512px de largura por padrêÂ£o ê¢â¬â sobe com `--resolution 1024` se o Claude precisar ler texto na tela.
4. **O transcript vem de um de dois lugares.** Primeira tentativa: `yt-dlp` puxa captions nativos (manual ou auto-gerados) da fonte. GrêÂ¡tis, instantêÂ¢neo, razoavelmente preciso. Fallback: extrai um clipe de êÂ¡udio mono 16 kHz e manda pro Whisper ê¢â¬â `whisper-large-v3` da Groq (preferido ê¢â¬â mais barato e rêÂ¡pido) ou `whisper-1` da OpenAI.
5. **Frames + transcript sêÂ£o entregues ao Claude.** O script imprime os caminhos dos frames com marcadores `t=MM:SS` e o transcript com timestamps. O Claude `Read` cada frame em paralelo ê¢â¬â JPEGs renderizam direto como imagem no contexto dele.
6. **O Claude responde fundamentado no que estêÂ¡ de fato na tela e no êÂ¡udio.** NêÂ£o "com base na descriêÂ§êÂ£o" ou "segundo o têÂ­tulo". Ele viu os frames. Ouviu o transcript. Responde como quem assistiu o vêÂ­deo.
7. **Limpeza.** O script imprime um diretêÂ³rio de trabalho no fim. Se vocêÂª nêÂ£o vai fazer follow-up, o Claude remove.

## O objetivo final: o vêÂ­deo vira uma nota conectada

O `/watch` nêÂ£o para na resposta. O objetivo de verdade êÂ© transformar o vêÂ­deo numa **nota estruturada e conectada no seu "Second Brain" do Obsidian** ê¢â¬â enquadrada pelo *porquêÂª* vocêÂª assistiu (o `--intent`). Ele grava em duas camadas:

**1. O artefato bruto ê¢â¬â `report.md`** (Step 4.4), montado em `raw/watched/<slug>/` junto com as **hero frames** escolhidas. Esquema fixo: frontmatter (source, title, duration, watched_at, intent, hero_frames, transcript_source), **TL;DR** pela lente do seu intent, **momentos-chave**, o **microscêÂ³pio do hook 0-10s** (frame-a-frame + transcript word-level + o padrêÂ£o de gancho), **perfil editorial** (cortes/min, duraêÂ§êÂ£o de shot, motion por shot, movimento de cêÂ¢mera, fingerprint de estilo), **citaêÂ§êÂµes**, **entidades** (pessoas / empresas / ferramentas como `[[wikilinks]]`), **conceitos** e o **transcript** completo.

**2. IngestêÂ£o no wiki** (Step 4.5, sêÂ³ com o seu consentimento). Se o vault tem um `CLAUDE.md` com uma Ingest op, ela roda contra o relatêÂ³rio e grava/atualiza:
- `wiki/entities/` ê¢â¬â pêÂ¡ginas das pessoas, empresas e ferramentas mencionadas
- `wiki/concepts/` ê¢â¬â os frameworks e modelos mentais que apareceram
- `wiki/sources/` ê¢â¬â a pêÂ¡gina do prêÂ³prio vêÂ­deo com TL;DR + citaêÂ§êÂµes
- uma linha no `log.md`

Sem um `CLAUDE.md` no vault, ele cai num ingest genêÂ©rico: a linha no `log.md` mais o relatêÂ³rio montado.

**O objetivo unificador:** o vêÂ­deo vira um nêÂ³ de primeira classe no seu grafo de conhecimento ê¢â¬â as pessoas, ferramentas e conceitos dele ligados via `[[wikilink]]` êÂ s notas que vocêÂª jêÂ¡ tem, enquadrados pelo seu motivo de assistir. Detalhe: o script *gera* o `report.md` sozinho, mas o wiki sêÂ³ êÂ© populado se o seu vault definir a Ingest op ê¢â¬â a skill delega esse passo ao contrato do seu Second Brain, em vez de trazer um pronto.

## Ler o estilo cARCKHêtogrêÂ¡fico (perfil editorial)

Um vêÂ­deo curto ê¢â¬â de atêÂ© ~2-3 minutos ê¢â¬â êÂ© o ponto ideal pra "ler o estilo": o orêÂ§amento dêÂ¡ ~60-80 frames (um por corte), o transcript inteiro e o perfil editorial completo. O que sai êÂ© um **brief de estilo**, parte **medido**, parte **inferido**:

**Medido (nêÂºmeros reais, sem opencv):**
- **Ritmo** ê¢â¬â cortes/min + duraêÂ§êÂ£o mêÂ©dia/mediana de shot. êâ° o fingerprint de pacing: "cortes secos, shot mêÂ©dio 1,8s" (estilo MTV/Fireship) vs "shots de 8s" (contemplativo).
- **Motion** ê¢â¬â `signalstats` por shot: quais planos sêÂ£o agitados vs parados.
- **CêÂ¢mera** ê¢â¬â rêÂ³tulo por shot (pan / tilt / zoom / estêÂ¡tico / handheld) + o movimento dominante, via `vidstabdetect`.

**Inferido pelo Claude (lendo os frames):**
- Paleta / look de cor, enquadramento e composiêÂ§êÂ£o (close vs wide, simetria), iluminaêÂ§êÂ£o (high/low-key), uso de texto na tela, transiêÂ§êÂµes e lente aparente (grande-angular vs tele).
- Um **fingerprint de estilo de uma linha** (jêÂ¡ êÂ© uma seêÂ§êÂ£o do `report.md`).

> **Densidade:** o motion e o classificador de cêÂ¢mera amostram o vêÂ­deo **inteiro** (4-8 fps), nêÂ£o sêÂ³ os frames que o Claude vêÂª. Movimento *dentro* de um shot êÂ© capturado mesmo o Claude vendo um frame por plano.

**Limites honestos:**
- Grading/LUT, lente, profundidade de campo e temperatura de cor sêÂ£o **inferidos dos frames, nêÂ£o medidos**.
- O *sentido* do movimento (esquerda/direita) êÂ© heurêÂ­stico ê¢â¬â confiêÂ¡vel sêÂ³ pro **eixo** (pan vs tilt vs zoom vs handheld vs estêÂ¡tico).
- êÂudio: sêÂ³ a fala (transcript). NêÂ£o analisa trilha/mêÂºsica/mixagem.

Como rodar ê¢â¬â o `--intent` molda o report pra esse eixo:
```
/watch seu-video.mp4 estilo cARCKHêtogrêÂ¡fico e linguagem de cêÂ¢mera
```

O brief resultante (pacing + cêÂ¢mera + look + fingerprint) serve de direêÂ§êÂ£o pronta pra ferramentas de geraêÂ§êÂ£o/motion de vêÂ­deo.

**Exemplo real:** [`examples/avatar-reel-cARCKHêtic-style.md`](examples/avatar-reel-cARCKHêtic-style.md) ê¢â¬â diagnêÂ³stico de estilo de um reel do Avatar, saêÂ­da de uma execuêÂ§êÂ£o real do `/watch`.

## OrêÂ§amento de frames ê¢â¬â por que importa

O custo de token êÂ© dominado pelos frames. Cada frame êÂ© uma imagem; tokens de imagem somam rêÂ¡pido. A lêÂ³gica de auto-fps existe pra vocêÂª nêÂ£o estourar o orêÂ§amento de contexto num scan esparso de um vêÂ­deo de 30 minutos que teria sido melhor respondido por uma janela focada de 30 segundos.

| DuraêÂ§êÂ£o | OrêÂ§amento de frames padrêÂ£o | O que vocêÂª ganha |
|---------|----------------------------|------------------|
| ê¢â°Â¤30 s | ~30 frames | Denso ê¢â¬â basicamente todo momento-chave |
| 30 s - 1 min | ~40 frames | Ainda denso |
| 1 - 3 min | ~60 frames | ConfortêÂ¡vel |
| 3 - 10 min | ~80 frames | Esparso mas utilizêÂ¡vel |
| > 10 min | 100 frames | Aviso de "scan esparso" ê¢â¬â re-rode focado |

Quando o usuêÂ¡rio nomeia um momento ("por volta de 2:30", "os êÂºltimos 30 segundos", "de 0:45 a 1:00"), passe `--start` / `--end`. O modo focado usa orêÂ§amentos por segundo mais densos, limitados a 2 fps. Bem mais êÂºtil que uma passada esparsa pelo vêÂ­deo inteiro.

## Instalar

| SuperfêÂ­cie | InstalaêÂ§êÂ£o |
|------------|------------|
| **Claude Code** | `/plugin marketplace add linnoff88-dev/claude-watch` e depois `/plugin install watch@claude-watch` |
| **claude.ai** (web) | [Baixe o `watch.skill`](https://github.com/linnoff88-dev/claude-watch/releases/latest) ê¢â â Settings ê¢â â Capabilities ê¢â â Skills ê¢â â `+` |
| **Codex** | `git clone https://github.com/linnoff88-dev/claude-watch.git ~/.codex/skills/watch` |
| **Manual / dev** | `git clone https://github.com/linnoff88-dev/claude-watch.git ~/.claude/skills/watch` |
| **ConfiguraêÂ§êÂ£o** | Opcional: `export WATCH_VAULT_DIR=/caminho/do/seu/vault/obsidian` pra ligar o auto-save. Auto-detecta `~/Second brain/`, `~/Documents/Obsidian/`, `~/Obsidian/`. |

### Claude Code

```
/plugin marketplace add linnoff88-dev/claude-watch
/plugin install watch@claude-watch
```

Atualize depois com `/plugin update watch@claude-watch`.

### claude.ai (web)

1. [Baixe o `watch.skill`](https://github.com/linnoff88-dev/claude-watch/releases/latest) do êÂºltimo release.
2. VêÂ¡ em Settings ê¢â â Capabilities ê¢â â Skills.
3. Clique `+` e solte o arquivo.

Ative "Code execution and file creation" em Capabilities antes ê¢â¬â a skill chama `ffmpeg` e `yt-dlp`, entêÂ£o nêÂ£o roda sem isso.

### Codex

```bash
git clone https://github.com/linnoff88-dev/claude-watch.git ~/.codex/skills/watch
```

### Manual (desenvolvedor)

```bash
git clone https://github.com/linnoff88-dev/claude-watch.git ~/.claude/skills/watch
```

## Primeiro run

Na primeira chamada `/watch`, a skill roda `scripts/setup.py --check`. Se `ffmpeg` / `yt-dlp` nêÂ£o estiverem no PATH, ou nenhuma chave Whisper estiver setada, ela te guia pra resolver:

- **macOS** ê¢â¬â auto-roda `brew install ffmpeg yt-dlp`.
- **Linux** ê¢â¬â imprime os comandos exatos `apt` / `dnf` / `pipx`.
- **Windows** ê¢â¬â imprime os comandos `winget` / `pip`.
- **Chave de API** ê¢â¬â cria `~/.config/watch/.env` (modo `0600`) com placeholders comentados pra `GROQ_API_KEY` (preferido) e `OPENAI_API_KEY`.

Depois do setup, o preflight êÂ© silencioso e o `/watch` simplesmente funciona. O check êÂ© um lookup de sub-100ms, entêÂ£o nêÂ£o te atrasa nos runs seguintes.

## Use suas prêÂ³prias chaves

Captions cobrem a maioria dos vêÂ­deos pêÂºblicos de graêÂ§a. O fallback Whisper sêÂ³ entra quando o vêÂ­deo genuinamente nêÂ£o tem trilha de legenda ê¢â¬â tipicamente arquivos locais, TikToks, alguns Vimeos e o eventual upload de YouTube sem legenda.

| Capacidade | O que vocêÂª precisa | Custo |
|------------|--------------------|-------|
| Download + captions nativos | `yt-dlp` + `ffmpeg` | GrêÂ¡tis |
| Fallback Whisper (preferido) | [Chave Groq](https://console.groq.com/keys) ê¢â¬â `whisper-large-v3` | Barato, rêÂ¡pido |
| Fallback Whisper (alt) | [Chave OpenAI](https://platform.openai.com/api-keys) ê¢â¬â `whisper-1` | PreêÂ§o padrêÂ£o |
| Desligar o Whisper de vez | `--no-whisper` | GrêÂ¡tis, sêÂ³ frames quando nêÂ£o hêÂ¡ captions |

## Uso

```
/watch https://youtu.be/dQw4w9WgXcQ o que acontece aos 30 segundos?
/watch https://www.tiktok.com/@user/video/123 resume isso
/watch ~/Movies/screen-recording.mp4 quando a UI quebra?
/watch https://vimeo.com/123 que ferramentas ela menciona?
```

Focado numa seêÂ§êÂ£o especêÂ­fica ê¢â¬â orêÂ§amento de frames mais denso, menos token:
```
/watch https://youtu.be/abc --start 2:15 --end 2:45
/watch video.mp4 --start 50 --end 60
/watch "$URL" --start 1:12:00            # de 1h12m atêÂ© o fim
```

Outros botêÂµes (passados pro `scripts/watch.py`):

- `--max-frames N` ê¢â¬â baixa o teto de frames pra um orêÂ§amento de token mais apertado.
- `--resolution W` ê¢â¬â sobe a largura do frame pra 1024 px quando o Claude precisa ler texto na tela (slides, terminais, cêÂ³digo).
- `--fps F` ê¢â¬â sobrescreve o cêÂ¡lculo de auto-fps (ainda limitado a 2 fps).
- `--whisper groq|openai` ê¢â¬â forêÂ§a um backend Whisper especêÂ­fico.
- `--no-whisper` ê¢â¬â desliga a transcriêÂ§êÂ£o de vez; sêÂ³ frames.
- `--out-dir DIR` ê¢â¬â guarda os arquivos de trabalho num lugar especêÂ­fico (padrêÂ£o: tmp auto-gerado).

## Limites

- **Melhor acurêÂ¡cia: abaixo de 10 minutos.** Acima disso o script imprime um aviso de "scan esparso" ê¢â¬â re-rode focado na parte que importa com `--start`/`--end`.
- **Tetos rêÂ­gidos: 2 fps, 100 frames.** A contagem de frames dirige o custo de token; o script forêÂ§a isso mesmo quando a conta de auto-fps implicaria mais.
- **Limite de upload do Whisper: 25 MB.** A mono 16 kHz isso dêÂ¡ uns 50 minutos de êÂ¡udio. VêÂ­deos maiores precisam de captions ou de `--start`/`--end` pra uma janela menor.
- **Sem plataformas privadas.** A skill nêÂ£o loga em nada. SêÂ³ URLs pêÂºblicas e arquivos locais. Se o yt-dlp nêÂ£o alcanêÂ§a sem auth, o `/watch` tambêÂ©m nêÂ£o.

## Estrutura

```
.
ê¢âÅê¢ââ¬ê¢ââ¬ SKILL.md                 # contrato da skill ê¢â¬â carregado pelas trêÂªs superfêÂ­cies
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ watch.py             # entry point ê¢â¬â orquestra download ê¢â â frames ê¢â â transcript
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ download.py          # wrapper do yt-dlp
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ frames.py            # frames ffmpeg + auto-fps + motion (signalstats) + cêÂ¢mera (vidstabdetect)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ pacing.py            # mêÂ©tricas editoriais (cortes/min, shot length, motion, movimento de cêÂ¢mera)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ hook.py              # microscêÂ³pio do hook 0-10s
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ report.py            # emissor do report.md estruturado
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ transcribe.py        # parse de VTT + dedupe + orquestraêÂ§êÂ£o Whisper
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ whisper.py           # clients Groq / OpenAI (pure stdlib)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ setup.py             # preflight + instalador
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ build-skill.sh       # monta dist/watch.skill pro upload no claude.ai
ê¢âÅê¢ââ¬ê¢ââ¬ hooks/                   # hook de status no SessionStart (sêÂ³ Claude Code)
ê¢âÅê¢ââ¬ê¢ââ¬ .claude-plugin/          # plugin.json + marketplace.json (Claude Code)
ê¢âÅê¢ââ¬ê¢ââ¬ .codex-plugin/           # empacotamento codex
ê¢ââê¢ââ¬ê¢ââ¬ .github/workflows/       # release.yml ê¢â¬â auto-monta watch.skill no push de tag
```

## Desenvolver

```bash
# Monta o bundle de upload do claude.ai:
bash scripts/build-skill.sh      # ê¢â â dist/watch.skill

# Roda os testes (stdlib unittest, sem dependêÂªncia de pytest):
python3 -m pytest scripts/tests/ -q   # ou: python3 -m unittest discover scripts/tests
```

Releasing: tag `vX.Y.Z`, push da tag. O workflow monta `dist/watch.skill` e anexa ao release do GitHub.

Veja o [CHANGELOG.md](CHANGELOG.md) pro histêÂ³rico de versêÂµes.

## CrêÂ©ditos

O `/watch` êÂ© construêÂ­do sobre o **[claude-video](https://github.com/bradautomates/claude-video)** do **[Bradley Bonanno](https://github.com/bradautomates)**. A skill `/watch` original ê¢â¬â o download yt-dlp, o pipeline ffmpeg, os backends Groq/OpenAI Whisper, o fluxo de instalaêÂ§êÂ£o e o hook de SessionStart ê¢â¬â êÂ© trabalho dele, lanêÂ§ado sob a licenêÂ§a MIT. Este repo estende com extraêÂ§êÂ£o de frames por corte de cena, o microscêÂ³pio do hook 0-10s, o motion por shot via signalstats, o `report.md` estruturado e o auto-save no Obsidian.

Autor original e detentor do copyright: **Bradley Bonanno** (ver [LICENSE](LICENSE)). Contribuidores estêÂ£o listados em [AUTHORS.md](AUTHORS.md).

## Open source

LicenêÂ§a MIT.

ConstruêÂ­do sobre `yt-dlp`, `ffmpeg` e a `Read` multimodal do Claude. TranscriêÂ§êÂ£o Whisper via [Groq](https://groq.com) ou [OpenAI](https://openai.com).

---

[github.com/linnoff88-dev/claude-watch](https://github.com/linnoff88-dev/claude-watch) êÂ· [CrêÂ©ditos](#crêÂ©ditos) êÂ· [LICENSE](LICENSE)

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe