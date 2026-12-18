# Fábrica de Vídeos — base genérica para o espaço unificado entrevista + vídeos

Preparado em 18/12/2026, depois da correção de posicionamento e do
enriquecimento repo a repo. Isto **não** é o espaço unificado (você disse que
ele vem depois) — é a base pronta para ele nascer sem retrabalho.

Posicionamento que manda em tudo aqui: **o vídeo não tem área específica**.
É para qualquer processo seletivo, qualquer setor, atuação e função —
Dados, TI, Medicina, Marketing, Design, Engenharia etc. Os 3 briefs de Reels
FDE/B2B entregues antes continuam válidos como rascunhos de marca pessoal,
mas **não** são o ponto de partida deste projeto.

## A ideia central: um template, muitos setores

Em vez de um vídeo artesanal por nicho, um template parametrizável
(Remotion, já adotado como engine) trocando por dados:

| Parâmetro | Exemplo de troca |
|---|---|
| `[SETOR]` | saúde, varejo, indústria, financeiro, educação |
| `[CARGO/FUNÇÃO]` | analista, enfermeiro, designer, engenheiro, vendedor |
| `[CENÁRIO]` | hospital, obra, escritório, laboratório, loja |
| `[PROBLEMA]` | a dor típica que o candidato resolve naquele contexto |
| `[PROVA]` | um caso concreto do candidato, sem nome de empregador/cliente |
| `[ARQUÉTIPO]` | avaliador fictício: RH, gestor da área, cliente interno |
| `[TOM DE MOVIMENTO]` | calmo/confiante, ágil, preciso — via motion-design-skill |

Trocar setor = trocar parâmetros e assets, não refazer o vídeo.

## Pipeline em 8 passos (já enriquecido)

1. **Pauta por setor** — método adaptado de last30days/social-media-research:
   o que candidatos e profissionais daquele setor estão perguntando nos
   últimos 30 dias; outliers contra a linha de base do criador, transcrições
   virando hooks, comentários virando pauta. Só fontes públicas, sem
   login/cookie, nunca pesquisar pessoas, toda afirmação com URL da fonte.
2. **Arquétipo de avaliador** — estrutura adaptada do nuwa-skill, só com
   arquétipos **fictícios** (RH, gestor técnico, cliente interno por setor):
   o que ele procura, heurísticas, anti-padrões. Nunca destilar nem imitar
   pessoa real, recrutador ou entrevistador.
3. **Direção e storyboard** — repertório do cinematic-video-master: ficha de
   plano, Continuity Bible (personagem, figurino, cenário, luz entre
   planos), emoção por motivação, não por comando de expressão.
4. **Produção nos estilos do curso** — estilo pelo código, demo de 3s,
   roteiro em texto aprovado, folha de quadros numerada; timing/easing/
   stagger do motion-design-skill para texto legível sem som.
5. **Assets abertos com lastro** — Openverse hospedado/API, filtro de licença
   comercial + modificação (evitar NC e ND), conferência item a item na
   fonte e registro de créditos por vídeo (item, criador, licença, URL,
   onde entrou). Sem vídeo no catálogo: só imagem e áudio.
6. **Som medido** — librosa local: batida/onsets para sincronizar corte e
   texto, espectrograma para QA. HPSS não é separação de voz. Voz paga só
   no fim, com orçamento aprovado antes.
7. **QA por quadros** — amostragem em 0/20/40/60/80/95% da duração +
   checklist de motion: consistência de personagem, textos legíveis no
   celular sem som, proporção, cortes e travamentos. Não passou, refaz —
   nunca regenerar automaticamente sem o seu ok, nunca sobrescrever o
   original.
8. **Entrega e distribuição** — arquivo em alta + versão leve; Post Op ou
   qualquer publicação só com o seu ok no texto exato, com créditos e
   licenças visíveis no pacote de aprovação.

Fora do pipeline, com motivo registrado: Scrapling (stealth/CAPTCHA/sessão
logada), prospecção de pessoas, clonagem de voz, auto-hospedar o Openverse.
Concat fica em monitoramento: piloto isolado só depois do primeiro vídeo
pelo fluxo do curso.

## Brief-modelo genérico (colar e preencher)

> Quero um vídeo no estilo [CÓDIGO] para processo seletivo de
> [CARGO/FUNÇÃO] no setor de [SETOR]. Cenário: [CENÁRIO]. O vídeo mostra
> [PROBLEMA típico do contexto] e como o candidato atua nele, com a prova
> [PROVA, sem citar empresas nem clientes]. Quem assiste é um avaliador do
> tipo [ARQUÉTIPO fictício], então o vídeo responde ao que ele procura:
> [2–3 critérios]. Tom de movimento: [calmo/confiante/ágil/preciso].
> 25 segundos, vertical 1080×1920, texto na tela legível sem som.
> Primeiro roda o demo de 3 segundos. Depois me mostra o roteiro em texto
> para eu aprovar e a folha de quadros numerada; só renderiza depois do
> meu ok. Assets só com licença comercial confirmada e créditos registrados.
> Sem narração paga por enquanto; se precisar instalar algo ou gastar
> qualquer valor, me mostra o que é e espera meu ok. Não invente métricas,
> não cite empresas, clientes nem valores, e não prometa resultado em
> seleção. Entrega o arquivo em alta e a versão leve.

## Três preenchimentos de exemplo (mesmo template)

1. **Saúde** — cargo: enfermeiro(a); cenário: ala hospitalar; problema:
   passagem de plantão sem perder informação; arquétipo: coordenação de
   enfermagem; tom: calmo e preciso.
2. **Engenharia** — cargo: engenheiro de obras; cenário: canteiro; problema:
   cronograma que escorrega sem ninguém ver onde; arquétipo: gestor de
   contratos; tom: firme e direto.
3. **Marketing** — cargo: analista de marketing; cenário: mesa com
   campanhas abertas; problema: muito dado, nenhuma decisão; arquétipo:
   head de marketing; tom: ágil.

Estes exemplos são ilustrações do template, não setores escolhidos — a
escolha de por onde começar é sua, quando o espaço unificado nascer.

## O que continua faltando para executar

- Plugin v0.3.8 no ambiente de execução (repositório privado com o conteúdo
  extraído, pelo kit já entregue) — sem ele, sem catálogo, sem tabela
  nominal dos 99 estilos do bônus e sem confirmar o que roda no seu PC.
- Sua decisão de setor/cargo do primeiro vídeo-teste do template.
- Decisão sobre voz de IA e orçamento, se houver narração.
