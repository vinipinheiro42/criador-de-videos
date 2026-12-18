# Ferramentas externas avaliadas — post do @QQTeng, repo a repo

Fonte: post de Joker (@QQTeng) no X, 17/12/2026, indicando 11 repositórios
+ 1 etapa de workflow (QA por extração de quadros + publicação, sem repo)
para montar um "estúdio de vídeo com IA" no Muse. Análise feita em
18/12/2026, só leitura (README, licença, estrutura, commits, metadados no
GitHub); nada foi baixado, instalado ou executado. Vereditos pensados para a
Fábrica de Vídeos do Luiz: plugin do curso no Claude Code, render local,
vídeos para qualquer processo seletivo, qualquer setor/função, sem área
específica; nada publicar sem aprovação dele ao texto exato; sem nomes de
empregador/cliente em conteúdo público; sem métricas inventadas; só dados
públicos e éticos, LGPD.

## Tabela de vereditos

| Repo | Veredito | Etapa do fluxo |
|---|---|---|
| LottieFiles/motion-design-skill | ADOTAR (referência) | Produção/edição + QA |
| remotion-dev/remotion | ADOTAR (já é engine do curso) | Produção, legendas, QA, variações |
| remotion-dev/skills | ADOTAR | Boas práticas do agente no Remotion |
| librosa/librosa | ADOTAR (dependência opcional) | Som/trilha + QA de áudio |
| WordPress/openverse | ADOTAR hospedado/API; DESCARTAR auto-hospedar | Assets imagem/áudio + créditos |
| tianlaiyinge/cinematic-video-master | ADAPTAR A IDEIA | Direção, storyboard, QA |
| ScrapeCreators/social-media-research-skills | ADAPTAR A IDEIA | Pesquisa antes do roteiro |
| mvanhorn/last30days-skill | ADAPTAR COM CERCAS | Pesquisa de pauta por setor |
| alchaincyf/nuwa-skill (post citou /nuwa = 404) | ADAPTAR COM CERCAS; descartar uso direto | Arquétipos fictícios de avaliador |
| jub0t/Concat | MONITORAR | Finalização/legendas (piloto futuro) |
| D4Vinci/Scrapling | DESCARTAR como componente | — (coleta stealth não entra) |

## Pipeline enriquecido (síntese)

Pesquisa de pauta por setor (método last30days/social-media-research, só
fontes públicas, com fonte citada) → arquétipo fictício de avaliador + voz
do candidato (estrutura Nuwa, sem pessoa real) → direção e storyboard
(repertório cinematic: ficha de plano, Continuity Bible) → produção nos
estilos do curso sobre Remotion, com timing/easing do motion-design-skill e
templates parametrizáveis por setor/cargo → assets abertos via Openverse com
registro de créditos → som medido com librosa (batida para corte,
espectrograma para QA) → QA por quadros amostrados + checklist de motion →
distribuição Post Op somente com aprovação prévia. Nenhuma peça nova publica
nada sozinha; o gargalo continua sendo o plugin v0.3.8 no ambiente.

## Repo a repo

### LottieFiles/motion-design-skill — ADOTAR (referência)
Skill oficial de princípios de motion design para agentes, agnóstica de
implementação: checklist de 8 passos, arquétipos de personalidade de
movimento, tabelas de duração/easing, 12 princípios Disney adaptados para
UI, mapa emoção→movimento, coreografia/stagger, entrada/saída, feedback,
movimento ambiente, checklist de qualidade. Não renderiza sozinha. MIT,
~4,7 mil stars, mantida pela LottieFiles. O curso ensina "câmera sempre em
movimento"; isto quantifica: quanto tempo, qual easing, em que ordem os
elementos entram — essencial para texto/HUD/infográfico legível sem som nos
estilos explicativos. Extrair: tabelas timing/easing e stagger para animação
de texto; mapa emoção→movimento para tom por setor/público; checklist
"animation smells" no QA. Cuidado: o README empurra o Creator MCP externo
(preço/termos não verificados) — opcional, avaliar à parte; preferir clonar
e revisar o texto a instalar via npx sem revisão.

### remotion-dev/remotion — ADOTAR
Framework de vídeo programático em React; já é a engine de parte dos estilos
do curso. Licença própria: grátis inclusive comercial para indivíduo, ONG
ou empresa até 3 funcionários; acima, licença paga; proibido
revender/relicenciar derivado do Remotion; licença deve mudar levemente na
5.0 (monitorar). ~80 mil stars, atividade diária, desde 2020. Ganho central
para o posicionamento genérico: template parametrizável por setor, cargo e
empresa (textos/cores/exemplos por dados) renderizado em variações, em vez
de vídeo artesanal por nicho; legendas como código; stills/trechos para QA.
Registrar a regra de licença e reavaliar se a operação passar de 3 pessoas.

### remotion-dev/skills — ADOTAR
Skills oficiais do Remotion para agentes (13: best-practices, create,
markup, studio, render, maps, elements, captions, saas, interactivity,
docs, license, upgrade, multimedia). Repo jovem (jan/2026, ~9,7 mil stars),
mantido pela equipe oficial; sem arquivo de licença visível na raiz — uso
interno ok, não republicar como material próprio sem confirmar termos.
Precedência explícita: receita do estilo do curso manda no "o quê", skill
oficial manda no "como" técnico. Destaques: captions (legenda legível sem
som), maps (estilos de mapa/globo), render/studio (preview e QA), docs
(menos alucinação de API), license e upgrade.

### librosa/librosa — ADOTAR (dependência opcional de som/QA)
Biblioteca Python de análise de áudio/música (ISC, desde 2012, ~10 mil
stars, ativa). Não é editor nem MCP: scripts do Claude a chamam localmente,
sem custo/chave/GPU. Extrair: beat_track/onset para sincronizar cortes,
viradas e textos com a batida; espectrograma/mel para QA e para o método de
referência do Replicar; HPSS para medir evento e limpar beat tracking —
limite: HPSS não separa voz de música. Estimativas conferem-se ouvindo.
Instalar em ambiente isolado, só quando um estilo pedir, com ok do Luiz
(dependências científicas pesadas).

### WordPress/openverse — ADOTAR hospedado; DESCARTAR auto-hospedar
Busca de mídia com licença aberta em openverse.org + API pública; o repo é
monorepo de infraestrutura (Airflow/Django/Vue), não ferramenta de PC —
auto-hospedar é desproporcional. Código MIT; mídia tem licença por item
(CC0, BY, BY-SA, BY-NC, BY-ND...), com atribuição pronta na API, mas o
Openverse não verifica se a licença declarada está correta. Uso: imagens e
áudios (não há vídeo no catálogo) filtrando licenças que permitem uso
comercial e modificação, evitando NC e ND; registro de créditos por vídeo
(item, criador, licença, URL, onde entrou) alimentando a legenda e o pacote
de aprovação; conferir item a item na fonte; cuidado com pessoa
identificável, marca e obra recente. API grátis, sem chave para uso leve
(limites oficiais não verificados — usar com parcimônia e cache).

### tianlaiyinge/cinematic-video-master — ADAPTAR A IDEIA
Skill só de texto para geração de vídeo embutida no Muse (clipes ~10s),
não para o render local do curso. MIT, criado em 03/12/2026, 81 stars;
autor declara módulos não validados (câmera/storyboard nunca testado,
paisagem reprovou em controle preciso). Valor é repertório de direção:
template de prompt em 6 partes, ficha de plano com 15 campos, Continuity
Bible (personagem/figurino/cenário/luz entre planos), amostragem de quadros
em 0/20/40/60/80/95% para QA, direção de emoção por motivação, e governança
(confirmar antes de gerar, nunca regenerar sozinho, nunca sobrescrever
original, declarar o não verificado). Não instalar como está; retrato
fotorrealista de pessoa real só com consentimento e sem simular fala.

### ScrapeCreators/social-media-research-skills — ADAPTAR A IDEIA
13 Agent Skills de pesquisa social sobre a API paga da ScrapeCreators
(skills MIT; dados vêm do fornecedor, com créditos pré-pagos — valores de
terceiros de dez/2026, reconfirmar antes de qualquer compra; há créditos
grátis de teste). Repo jovem (jun/2026, 9 commits, ~9,7 mil stars). O curso
é raso em pesquisa de referências (Replicar parte de vídeo já achado); aqui
o método aproveitável, sem custo: outliers medidos contra a linha de base
do criador, transcrições virando hooks/átomos de conteúdo, comentários
virando perguntas e linguagem real do público, saídas sempre com URL.
Descartar influencer-prospecting e prospecção de pessoas (LGPD/regra do
Luiz); comentários públicos ainda são dados pessoais; ToS das plataformas é
risco do usuário. API só após teste grátis e aprovação; pacote pago só após
um ciclo provar valor.

### mvanhorn/last30days-skill — ADAPTAR COM CERCAS
Motor de pesquisa dos últimos 30 dias em 15+ fontes (Reddit, X, YouTube com
transcrições, TikTok, Instagram, HN, GitHub, arXiv, LinkedIn, careers,
patentes...), brief citado pontuado por engajamento. MIT, ~85 mil stars,
muito ativo; também o maior pacote (engine, MCP, hooks, CLIs
auto-instaladas). Núcleo grátis sem chave; resto exige chaves/cookies/APIs
pagas. Riscos sérios: scraping/sessão logada (ToS, conta), modo "pessoa"
lendo LinkedIn e enviando dados a provedor, chaves em .env, hooks,
publicação opcional. Uso legítimo aqui: pauta por setor — o que
profissionais/candidatos de cada área discutem — e formatos/ganchos como
referência de ofício. Cercas obrigatórias: só fontes públicas sem
login/cookie; excluir pesquisa de pessoas; auditar antes de instalar, nunca
setup "zero config" sem ler; chaves em cofre; teto de custo; verificar
afirmações antes do roteiro (engajamento mede atenção, não verdade).

### alchaincyf/nuwa-skill — ADAPTAR COM CERCAS (link do post = 404)
O post citou github.com/alchaincyf/nuwa, que retorna 404; o repo real é
nuwa-skill (MIT, ~40 mil stars). Não é ferramenta de vídeo: destila pessoa
pública (modelos mentais, heurísticas, expressão) em skill de perspectiva.
Descartar uso direto: falar "como" celebridade/executivo ou destilar
recrutador/entrevistador real é impersonação/privacidade — linha vermelha
em processo seletivo; notas de fidelidade são auto-reportadas. Aproveitar
só a estrutura: arquétipos fictícios de avaliador por setor (RH, gestor
técnico, cliente interno) com modelos mentais, heurísticas, anti-padrões e
fronteiras; voz do próprio candidato a partir de material dele, com
consentimento; scorecard como QA de roteiro separando fato de inferência.
Alimenta o futuro espaço unificado entrevista + vídeos.

### jub0t/Concat — MONITORAR
Editor desktop/mobile open-source (Rust+FFmpeg), alternativa ao CapCut, com
MCP embutido para o agente editar e ver quadros renderizados; legendas
locais, isolamento de voz, TTS e clonagem de voz, sem marca d'água/conta.
Repo de ago/2026 (<4 meses), ~28 mil stars virais, versão 0.2.x beta
declarado, builds Windows não assinados, licenciamento ainda se movendo.
Código AGPL-3.0; usar o app e vender os vídeos é permitido (vídeos são do
usuário); AGPL morde ao distribuir/modificar o editor ou oferecê-lo como
serviço. Patentes de codec e licenças de modelos/componentes têm regras
próprias. Ganho potencial: timeline MCP auditável e QA por quadro na
finalização. Não adotar agora: piloto futuro isolado, build oficial com
checksum, projeto descartável, sem clonagem de voz, sem substituir o render
do plugin; reavaliar fora de beta e com builds assinados.

### D4Vinci/Scrapling — DESCARTAR como componente
Framework Python maduro de scraping (BSD-3, ~110 mil stars, desde 2024) cujo
diferencial é contornar proteções: stealth, fingerprint spoofing, bypass de
Cloudflare/CAPTCHA, proxies, sessões logadas. Colide com as regras do Luiz
(só dados públicos e éticos, LGPD, respeitar ToS/robots.txt) e adiciona
superfície de ataque (navegador stealth com sessões no agente) e peso de
complexidade sem ganho para vídeos de processo seletivo. Aproveitar só o
princípio: coleta pontual de página pública (ex.: descrição pública de
vaga/página de carreiras) respeitando robots.txt e ToS, sem stealth, sem
CAPTCHA, sem login, sem dados de pessoas físicas. Registrar como "não usar"
evita a ideia voltar pelo post viral.

## Regras que atravessam tudo
- Nada publicar/agendar/enviar sem aprovação do Luiz ao texto exato; pacote
  de aprovação inclui créditos/licenças dos assets.
- Sem nomes de empregador/cliente em conteúdo público; sem métricas
  inventadas (outlier contra linha de base, com link da fonte).
- Pesquisa é de temas/setores, nunca de pessoas; sem cookie/sessão logada,
  sem scraping stealth, sem clonagem de voz de terceiros.
- Segredos de API em cofre, fora de chat e repo; custo pago só com teto e
  aprovação prévia, depois de teste gratuito provar valor.
- Licença do Remotion reavaliada se a operação passar de 3 pessoas;
  acompanhar a mudança anunciada para a 5.0.
- Skill/receita do curso manda no estilo; ferramentas externas entram como
  camada de método, sem substituir o fluxo demo → roteiro → folha de
  quadros → render → checagem.

## Não verificado
Preços atuais da API ScrapeCreators no fornecedor; preço/termos do Creator
MCP da LottieFiles; licença formal do remotion-dev/skills; limites oficiais
da API do Openverse; qualidade prática/estabilidade do Concat e fidelidade
das personas Nuwa; conformidade de cada fonte do last30days com os ToS
atuais; texto da futura licença do Remotion 5.0; respostas do autor do post
além das 3 visíveis sem login.
