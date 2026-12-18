# Repositório criador-de-videos — síntese para unificar com o espaço Fábrica de Vídeos

Fonte: repo privado `vinipinheiro42/criador-de-videos` (branch main, commit inicial 18/12/2026), explorado só leitura em 18/12/2026. Síntese própria; receitas/SKILL.md/prévias do curso não são reproduzidas aqui nem devem ir para o espaço — só referência por caminho.

## O que o repo é

É o ZIP do curso já extraído + e-book. Raiz: `.gitignore`, `ebook de estilos.pdf` (~19 MB) e duas pastas `curso-estilos_v0.3.8 (0 a 100)/` e `curso-estilos_v0.3.8 (101 a 199)/` que são **cópias idênticas byte a byte** (mesmo tree SHA): cada uma já contém o pacote completo v0.3.8. Recomendação: manter uma só pasta (renomear sem faixa) e apagar a duplicata — decisão do Luiz, nada foi alterado. Repo deve continuar privado (material de curso comprado, sem licença de redistribuição).

Estrutura do pacote:
- `LEIA-ME.md` (instalação p/ aluno), `CLAUDE.md` (instruções p/ o Claude instalar)
- `.claude-plugin/marketplace.json` — catálogo `doti-cursos`, 2 plugins v0.3.8
- `curso-estilos/` — plugin principal, 33 skills
- `serie-lumen/` — plugin opcional, 9 skills; estilo 06 (massinha) mora aqui

## Instalação auditável (o que o repo acrescenta ao espaço)

Aluno: pasta fixa que não será movida/apagada → Claude aba Code nessa pasta → "instala o curso" → aprovar passos → conversa nova → "quais estilos tem?". Atualização: extrair ZIP novo por cima → "atualiza o plugin do curso" → conversa nova.
Comandos reais por trás: localizar executável do Claude Code; `plugin marketplace add` (caminho absoluto); instalar `curso-estilos@doti-cursos` e, só se quiser, `serie-lumen@doti-cursos`; update com `plugin marketplace update doti-cursos` + `plugin update`.
LUMEN: instalação separada/opcional ("instala também o módulo da série", depois "confere meu PC para a série"); depende do plugin principal (checagem final `checar-video` vem dele).
Dados do aluno fora do plugin: `~/.curso-estilos` (estilos aprendidos no Replicar + checagem do PC), sobrevivem à atualização; redirecionável com `CURSO_ESTILOS_DADOS`. Documentar o mecanismo, nunca valores/caminhos da máquina.
Escolha de estilo: pelo código, por `/código` (ex. `/25`) ou pelo nome; extras: "faz o estilo 196 sobre…".
Primeiro uso: checagem do PC sem instalar → catálogo com prévia de 15 s por estilo e situação (roda / precisa instalar / placa forte) → ok antes de instalar o que faltar. Marcas: v1 (completo, sem placa forte), beta (trecho manual/abaixo da referência), avançado (GPU ≥12 GB + ComfyUI).

## Plugin principal — 33 skills

Mestre/utilitárias (7): `curso-estilos` (confere PC + catálogo; traz OFICIO.md, catalogo/, estilos/, motores/, scripts/), `99-estilos`, `replicar`, `checar-video` (QA final, "#29"), `geo-tales` (motor do #11), `luta-2d`, `impact-frame`.
Uma por estilo original (26): 01-toon-pov, 02-sobrevivencia-dia1, 03-boneco-vetor, 04-serie-voxel, 07-explicativo-ilustrado, 08-microdoc-personagem, 11-mapa-satelite, 13-cidade-roblox, 14-camera-continua, 25-mapa-manga, 27-efeito-golpe, 28-ciclo-conferencia, 34-floresta-lowpoly, 35-heroi-pbr, 36-anime-svg, 37-anime-vrm, 60-pixel-indie, 61-masmorra-3d, 62-poderes-game-feel, 66-ilustracao-hud-rpg, 71-boneco-blockbench, 72-corte-3d, 73-globo-explicativo, 74-whatif-cartoon, 75-cartoon-mundo-3d, 100-serie-voto. Com luta-2d + impact-frame fecham 28. Não existe skill 06 aqui (está no LUMEN).

## Catálogo 0–100 (29 entradas — corrige o espaço)

Índice em `curso-estilos/skills/curso-estilos/catalogo/estilos.json` (id, nome, família, custo, precisa[], vram_gb, status) + `skills.json` + prévias + 29 receitas + 27 pastas de motor (25 numeradas + luta + impact). Famílias do catálogo: 0 Histórias 100% em código; 1 IA p/ imagem/movimento + código; 2 Motion e edição; 3 Ferramentas.
Confirma o e-book: beta = 02, 13, 35, 36, 71, 75; avançado/VRAM 12 GB + ComfyUI = só 08 e 66 (demais vram 0).
Correções: (1) existe #29 Checagem objetiva do vídeo (ferramenta QA, skill checar-video) — catálogo tem 29, não 28; (2) #11 e #29 não têm pasta em motores/ (11 mora em skills/geo-tales/motor/); (3) nomes precisos: 04 "com escolha nos comentários", 34 "chapado em floresta low-poly", 35 "PBR a partir de arte de conceito", 37 "com boneco VRM", 61 KayKit CC0, 62 "Biblioteca de poderes e game feel", 66 "Ilustração adulta com HUD de RPG", 71 "no Blockbench", 27 "Efeito de golpe"; (4) série com voto são três coisas: #100 diária com voto (destaque, HyperFrames baixa na 1ª vez), #04 voxel com escolha, capítulo genérico do e-book; (5) LUMEN = estilo #06, plugin separado; (6) tecnologia real é código web (three.js/canvas/SVG + Node + Chrome + FFmpeg); Remotion só em 74, 75 e montagem do 08; Blender só 72; Roblox só 13; Blockbench só 71; (7) voz ElevenLabs ~520–1.350 caracteres/tomada conforme estilo; 07/66 dependem de gerador de imagem externo p/ arte; (8) limites honestos: 35 texturas fracas/modelagem manual, 36 traço abaixo da referência, 60 sprites fora do pacote, 75 a 60–65% da referência, 13 captura só Windows, 27 só 5 efeitos inclusos.
Tempos de instalação estimados no catálogo: Node/Python/Chrome 3 min, FFmpeg 2, Blender 5, Blockbench 3, Roblox 10, ComfyUI 60.
Estrutura típica de motor: DEMO.md + DEMO_RESULTADO.json, FONTES.md (origem/licença), package.json ou requirements.txt, código da cena, render.mjs/demo, vendor/, assets/exemplo. Camadas de leitura do Claude: SKILL.md principal → estilos.json → receita → skill do estilo → motor (adapta, não reescreve do zero), OFICIO.md transversal.

Tabela 0–100 (código · nome · tecnologia · requisitos/marca):
100 Série diária com voto · HyperFrames+GSAP · Node+Python+FFmpeg, destaque, voz ~1.170 car.
01 Toon 3D primeira pessoa · three.js · Node+Chrome+FFmpeg, v1
02 Sobrevivência "DIA 1" · three.js+gerador imagem · beta, voz ~1.100
03 Boneco 2D vetor articulado · Canvas 2D · v1
luta Luta 2D em código · Canvas 2D (motor do 03) · v1
04 Série voxel com escolha · three.js · v1, voz
34 Boneco 3D chapado floresta low-poly · three.js · v1, mudo
35 Herói 3D PBR de arte de conceito · gerador imagem+three.js · beta
36 Anime em SVG "em dois" · SVG+GSAP · beta
37 Anime 3D boneco VRM · three.js/VRM CC0 · v1
60 Pixel de jogo indie · Node pixels CPU · v1, sprites fora do pacote
61 Masmorra 3D personagens prontos · KayKit CC0+three.js · v1
74 What-if desenho 2D · Remotion · v1*
75 Cartoon 2D em mundo 3D · Remotion+three.js · beta*
07 Explicativo ilustrado · ilustração gerada+canvas · v1, voz
08 Micro-doc personagem fixo · ComfyUI local+Remotion · avançado 12 GB*
11 Mapa de satélite contado · geo-tales, NASA/IBGE · v1, voz
13 "Nessa cidade…" Roblox · Roblox Studio+MCP · beta, captura Windows
66 Ilustração adulta HUD RPG · gerador+ComfyUI+RIFE · avançado 12 GB
14 Câmera contínua num mundo só · HTML+GSAP+SVG · v1
25 Mapa que vira mangá · OSM+three.js · v1, crédito OSM obrigatório
72 Corte 3D "what if" · Blender Cycles CPU · v1
73 Globo explicativo em código · WebGL · v1
27 Efeito de golpe · Effekseer CC0+OpenCV · v1, 5 efeitos
28 Ciclo de conferência · Python+revisores+checar-video · v1
29 Checagem objetiva do vídeo · Python+OpenCV+OCR+whisper (~460 MB 1ª vez) · ferramenta QA
62 Biblioteca de poderes e game feel · three.js+canvas · v1
impact Impact frame de anime · canvas 2D · v1
71 Boneco de blocos Blockbench · Blockbench+three.js · beta
(* Remotion grátis até empresa de 3 pessoas.)

## Bônus 101–199 (99/99 nomes confirmados)

Vivem numa skill só: `curso-estilos/skills/99-estilos/` (CATALOGO.md, estilos99.json, SKILL.md, previas/ 6 s mudas, kit/ com empurrao_camera.py). São da biblioteca externa gratuita Lemo-Opuscar (github.com/lemomo-ai/lemo-opuscar), que NÃO vem no pacote: baixa do oficial e instala como plugin. Código MIT, filmes do usuário; textos de estilo CC BY-NC 4.0 — não copiar/redistribuir. Código do curso = 100 + posição; no pedido vai o NOME (ex. watercolor), nunca o código. Nota 0–10 é do filme de teste deles (vertical, PT, voz grátis, roteiro/prazo curtos) — mede o teste, não o limite.
Requisitos: Node 20+, FFmpeg 7+, Python 3.11+; filme 100% em código, 30–60 min de trabalho do Claude; pedir vertical 1080×1920 desde o início (padrão da biblioteca é 16:9), folha de quadros antes do render, empurrão de câmera (defeito nº 1: tela parada), checagem final; máx. 2 renders simultâneos. Voz local grátis PT (pm_alex/pf_dora, pacote ~350 MB com ok); paga opcional com custo antes. GPU: só #148 map-explainer e #192 ukiyoe marcados pede_placa; regra: 2D sem placa, 3D/terreno lento sem placa. Sem Blender/ComfyUI nos 99. Gerador de imagem necessário em #147 manga-panels, #188 text-flash-cuts, #116 comic-history. Sem marcas beta/avançado: sinais são nota, fraco, pede_placa.
Melhores do teste (★): #196 watercolor (8), #102 art-deco, #103 ascii-crt, #105 backrooms, #146 lowpoly-island, #172 satellite-briefing, #183 stained-glass, #185 swiss-motion (7,5), #145 living-screencast, #159 oscilloscope-math (7). Fracos ≤5,5 (⚠): #147, #158 one-line, #161 paper-popup, #162 papercut-red, #189 thermal-camera, #190 tilt-shift (4,5), #191 transit-map, #194 vintage-collage.

Lista completa código/nome/nota:
101 archive-lighttable 7 · 102 art-deco 7,5★ · 103 ascii-crt 7,5★ · 104 assembly-line-diagram 7 · 105 backrooms 7,5★ · 106 bauhaus-shapes 7 · 107 blueprint 7 · 108 brick-toy 7 · 109 briefing-board 7 · 110 caption-news 7 · 111 cel-anime-80s 6,5 · 112 chalkboard 7 · 113 circuit-board 7 · 114 city-symphony 6,5 · 115 colored-pencil 6,5 · 116 comic-history 6 · 117 countdown 6 · 118 crayon-book 7 · 119 crayon-world 7,5 · 120 dark-documentary 6,5 · 121 dark-keynote 6,5 · 122 data-physical 6 · 123 dataviz 7 · 124 desktop-flythrough 6 · 125 double-exposure 6 · 126 engraving 7 · 127 firefly-pointillism 7 · 128 flat-space-explainer 6,5 · 129 flow-field 7 · 130 game-show 6,5 · 131 gilded-illumination 6 · 132 glass-product 6 · 133 halftone-dossier 6,5 · 134 hardcore-info 6,5 · 135 hd-2d 7 · 136 hologram-hud 7,5 · 137 impasto 7 · 138 ink-wash 7 · 139 instruction-manual 6,5 · 140 ipad-sketch 6,5 · 141 iso-infographic 6,5 · 142 isometric-picture-book 6,5 · 143 kino-montage 7 · 144 lidar-survey 6,5 · 145 living-screencast 7★ · 146 lowpoly-island 7,5★ · 147 manga-panels 5,5⚠ · 148 map-explainer 7,5🖥 · 149 marker-paper 6 · 150 memphis-diorama 6,5 · 151 microgame 7 · 152 microscope 7 · 153 midcentury-toon 6,5 · 154 neon-tubes 6,5 · 155 news-package 6,5 · 156 newsreel 7 · 157 one-bit-dither 6,5 · 158 one-line 5,5⚠ · 159 oscilloscope-math 7★ · 160 paper-lantern 6,5 · 161 paper-popup 5⚠ · 162 papercut-red 5,5⚠ · 163 pen-plotter 6,5 · 164 pictogram-motion 6,5 · 165 pip-simulation 6 · 166 pixel-rpg 6,5 · 167 pop-art 7,5 · 168 precise-mechanism 6,5 · 169 printed-long-take 6 · 170 risograph 7 · 171 rubber-hose 7,5 · 172 satellite-briefing 7,5★ · 173 scifi-toon 7 · 174 scratch-film 7 · 175 security-xray 6,5 · 176 shadow-puppet 6,5 · 177 silent-film 6 · 178 silhouette-rhythm 7 · 179 silkscreen-poster 7 · 180 sketchnote 6 · 181 spreadsheet 6,5 · 182 spy-titles 6,5 · 183 stained-glass 7,5★ · 184 stick-explainer 7 · 185 swiss-motion 7,5★ · 186 teardown 6,5 · 187 telestrator 6 · 188 text-flash-cuts 7 · 189 thermal-camera 5,5⚠ · 190 tilt-shift 4,5⚠ · 191 transit-map 5⚠ · 192 ukiyoe 7🖥 · 193 urban-sketch 6,5 · 194 vintage-collage 5,5⚠ · 195 visual-investigation 6 · 196 watercolor 8★ · 197 white-model 6 · 198 whiteboard 7 · 199 woodcut 6

Famílias: Explicar/dados/infográfico (104,107,109,112,113,122,123,128,134,139,141,148,149,159,164,165,168,180,181,184,185,186,187,191,198); Notícias/apresentação (110,121,136,155,156,172,182,188); História/caso/documentário (101,116,120,126,133,143,169,174,177,195); Mapas/cidade (114,144,146,148,172,190,191,193); Terror/tensão (105,120,127,129,175,189); Personagem/quadrinhos (108,111,115,118,119,135,140,142,147,153,158,161,162,163,171,173,176,184); Jogos/pixel (103,130,151,157,166); Arte/textura/pôster (102,106,125,131,132,137,138,150,154,160,167,170,178,179,183,192,194,196,197,199); Tela/simulação/ciência (124,129,144,145,152,159,165,175). Sem categoria própria de "personagem que fala", ranking (montar sobre 123/134/164/181/185 ou 130) ou motivacional (sai de 101/110/188/196).

Úteis p/ processo seletivo qualquer setor — explicar/demonstrar: 145★, 184, 198, 112, 180, 139, 186, 187, 107, 104, 168, 141, 164, 185★, 123, 181, 134, 159★, 128, 109. Apresentação do caso: 110, 155, 156, 188 (gerador imagem), 121, 136. História/trajetória: 101, 116 (gerador), 120, 133, 195, 172★, 148 (placa), 196★, 183★. Entrada recomendada: ★ explicativos sem placa 185, 145, 159, 172 (+196 p/ história); evitar de saída ⚠ e 🖥 sem confirmar placa. Entretenimento/série: 105, 111, 130, 147, 151, 166, 171, 173, 177, 108, 118/119, 142 e o LUMEN inteiro.

## Serie-lumen (#06)

Plugin separado/opcional: série vertical ~2 min com escolha "1 ou 2" nos comentários. 9 skills em pipeline: checar-pc, serie-nova (pasta + trava de gasto), sala-roteiro, estilo-06 (massinha, demo CPU ~1 min), revisor-quadros, animar-local (quadro a quadro, 60 fps), voz-serie, ciclo-serie, fx-golpe; checagem final via checar-video do outro plugin. Fichas Nico/Iara/General são só exemplo (proibido usar personagens); pacote completo de efeitos ~1,4 GB à parte.
Requisitos: Windows, Python 3.10+, FFmpeg, Node, Git; Claude Code + ChatGPT Plus + ElevenLabs (Starter já permite comercial; grátis não); animar grátis local pede NVIDIA 12 GB + 64 GB RAM + ComfyUI + MiniMax H3 + RIFE (baixados à parte); sem placa, nuvem paga (trava de gasto só protege com Claude aberto dentro da pasta da série).
ALERTA LICENÇA: pesos abertos do MiniMax H3 excluem EUA/UE/Reino Unido/Coreia do Sul inclusive p/ exibir resultado — Reel público é visto no mundo todo; caminho sem dúvida = API oficial paga; comercial até US$ 20 mi/ano; marcar conteúdo como IA. ComfyUI GPL-3.0, RIFE MIT, efeitos CC0/MIT, sons sem redistribuição.

## Licenças e cuidados gerais

Sem LICENSE na raiz/plugins: uso do curso comprado, sem redistribuição. Remotion (74/75/08) grátis até 3 pessoas. Sprites #60: licença proíbe redistribuir. OSM #25: crédito obrigatório. Personagens LUMEN só exemplo. Textos de estilo dos 99: CC BY-NC (não copiar). Não vem no pacote: Node/FFmpeg/Python/Blender/ComfyUI/modelos/Roblox/Blockbench e arte de terceiros (origem/licença na receita). Pago só narração ElevenLabs opcional com aviso; todo estilo fecha mudo sem gastar. Segredos: .gitignore cobre .env; buscas por .env/.pem/.key retornaram 0 (busca incompleta, não é prova definitiva); nada de chave nos arquivos lidos. Instalação executa comandos aprovados passo a passo — ler cada permissão.

## Lacunas que fecham e que restam

Fecham: plugin v0.3.8 agora acessível (repo privado); nomes dos 99 confirmados; receitas/requisitos/custos por estilo documentados; instalação auditável.
Restam: instalar/testar no PC do Luiz (qual estilo "roda no seu PC" só a checagem dele confirma); baixar biblioteca Lemo-Opuscar p/ usar os 99; decidir apagar pasta duplicada; confirmar placa de vídeo dele p/ 08/66/148/192/LUMEN; Post Op preços reconfirmar; nada publicado/enviado sem aprovação.
