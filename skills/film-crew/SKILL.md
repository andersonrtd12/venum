# Time de filmagem em vídeo (film-crew)

## Quando usar

- Use SEMPRE que um vídeo em partes for produzido como um filme: mais de
  um clipe, diálogo entre personagens, personagens que andam num cenário
  e uma história que precisa parecer uma cena só.
- Use ANTES de gerar o primeiro clipe. O time é pré-produção: ele existe
  para o erro não acontecer, não para consertar depois. Quem gera primeiro
  e organiza depois gasta as gerações de reserva e entrega um remendo.
- Vale para Cyberfibra, Jota e qualquer série em partes (anúncio, filme,
  série, tutorial dramatizado).
- NÃO use para vídeo de um clipe só (não há set para montar) nem para
  montagem de clipes independentes (cada clipe tem o seu próprio lugar).

## Fonte / origem

- Skill própria da MuMu, criada em 2026-12-11 a pedido do Anderson:
  "vamos tratar como se fosse um filme mesmo... para evitar o máximo de
  erro nos vídeos... mais qualidade vai atrair mais clientes."
- Prova de campo: vídeo "Você parou a minha internet" (Cyberfibra),
  5 partes de 10 s, versões v1–v9 em
  `workspace/cyberfibra-telecom/identidade/` (relatórios em `.v2build/`…
  `.v9build/`; análises em `.v7build/`, `.v8build/`, `.v9build/`; a revisão
  da v8 em `.v8build/ANALISE-V8-REVISAO.md`; `LISTA-PREVENCAO.md`).
  **Cada papel abaixo existe porque um defeito real dessas versões não
  tinha dono — nada ali é teoria sem teste.**
- Trabalha EM CIMA das três skills da MuMu (leia-as quando precisar do
  detalhe de cada camada; esta skill não duplica o conteúdo delas — ver
  §5):
  - `cinematic-scenario` — o Cenógrafo: bíblia de cenário, bloqueio,
    gramática de câmera.
  - `long-form-video-continuity` — a Continuidade e o Montador: quadro
    canônico, blocos verbatim, encadeamento, montagem, formato.
  - `video-quality-analyzer` — o Analisador: taxonomia de defeitos
    (A1–A10, B1–B7, C1–C8, D1–D5, E1–E5), amostragem densa da boca,
    timbre F0+MFCC, lista de prevenção.

## Os três princípios

1. **Um defeito sem dono volta.** Em v1–v9, cada defeito que se repetiu
   era um defeito sem responsável: ninguém era dono da boca do ouvinte,
   ninguém era dono da caminhada, ninguém era dono da câmera no meio da
   fala. O time existe para que cada defeito tenha UM dono — e o dono é
   quem impede, não quem conserta.
2. **Nada avança com pendência.** Cada etapa entrega um arquivo e um
   checklist de aceite. Se o aceite falha, o trabalho volta para o papel
   dono — nunca pula para o próximo com o defeito dentro. Um roteiro com
   3 frases num clipe não vira prompt; um still torto não vira vídeo; um
   vídeo sem veredito não vai para o Anderson.
3. **O modelo é o ator, não o diretor.** O modelo de geração improvisa:
   desobedece texto de câmera, comprime caminhadas, inventa texto de
   fundo, anima a boca errada. O time não confia no texto do prompt — ele
   impõe ESTRUTURA (uma fala por parte, still fechado sem o ouvinte no
   quadro, câmera travada, bíblia travada) e VERIFICA o que saiu (frame,
   timbre, cânone). Texto é pedido; estrutura é imposição; verificação é
   prova.

## 1. Os papéis do set

Cada papel é um agente com responsabilidade própria. Um papel **não faz
o trabalho do outro** — e não aprova o próprio trabalho: quem gera não
verifica, quem escreve o roteiro não aprova o roteiro.

### 1.1 Diretor — a visão e a palavra final do set

- **Responsabilidade:** aprovar cada etapa antes da próxima começar;
  garantir que o vídeo seja UM filme, não cinco clipes; palavra final
  antes de qualquer coisa ir para o Anderson.
- **Recebe:** a entrega de cada etapa + o checklist de aceite dela.
- **Entrega:** o "ok" de cada portão (ou o "volta" com o motivo exato).
- **Checklist de aceite:** o roteiro é a história que o Anderson aprovou?
  A bíblia é o lugar dessa história? A shot list cabe em 10 s por parte?
  Os prompts carregam a bíblia, o bloqueio e a lista de prevenção?
- **Nunca:** gera vídeo, escreve fala, muda a bíblia nem aprova um
  vídeo sem o veredito da analisadora.

### 1.2 Produtor / Coordenador — quem roda o pipeline

- **Responsabilidade:** rodar o pipeline na ordem, controlar o orçamento
  de gerações, juntar os relatórios e falar com o Anderson.
- **Recebe:** o pedido do Anderson (roteiro, direção, prazo).
- **Entrega:** o plano da produção (quantas partes, quantas gerações,
  quem faz o quê, em que ordem) + o relatório final da versão
  (`.vNbuild/RELATORIO-VN.md`).
- **Controle de orçamento:** **no máximo 6 vídeos gerados por pedido**
  (5 partes + 1 de reserva). A reserva vai para a PIOR parte, não para a
  primeira que falhar. Se 2 partes falharem, regenere só a pior e
  **reporte a outra** — não gaste o que não existe. Se o mesmo defeito
  voltar depois de uma correção (v9 P3 take 2 repetiu o A1 visual e ainda
  mudou a voz), **pare e reporte** — não gaste a reserva repetindo a
  mesma tentativa.
- **Nunca:** promete prazo de geração, inventa divisão de trabalho nem
  entrega vídeo sem veredito.

### 1.3 Roteirista — a história e as falas

- **Responsabilidade:** o roteiro e as falas — o que acontece, quem fala
  o quê, em que ordem, em que parte.
- **Recebe:** a direção do Anderson (a ideia, a passagem, a cena).
- **Entrega:** o roteiro aprovado (`roteiro-vN.md`): partes de ~10 s,
  **uma ação principal por parte, no máximo 2 frases de diálogo por
  parte** (3 frases saem cortadas, aceleradas ou com pausas longas —
  v5 P2), cada linha marcada como `FALA` ou `AMBIENTE`, **zero
  `NARRAÇÃO`** (sem linha de narração no roteiro, não existe voz de
  narrador para vazar — v2).
- **Regras de escrita:** uma fala por plano, de preferência uma fala por
  parte (a lição da v9 P3: duas falas na mesma parte com plano/
  contraplano só funcionam se o corte cair ENTRE as falas — e o modelo
  corta no meio da linha); frases curtas, com o marcador de tempo cedo
  (1–2 s) para nada ser cortado no fim dos 10 s; a fala longa do técnico
  ("Não, senhor. Acabei de chegar. Não mexi em nada ainda.") é a linha
  que o modelo mais falha — ela ganha parte própria ou still fechado
  (ver Cenógrafo).
- **Nunca:** escreve narração, põe 3 frases num clipe nem deixa fala
  fora de quadro sem marcar que é off — e fala off é exceção, não regra.

### 1.4 Cenógrafo — o lugar (usa a skill `cinematic-scenario`)

- **Responsabilidade:** a bíblia de cenário — o lugar existe no papel
  antes de existir no vídeo.
- **Recebe:** o roteiro aprovado.
- **Entrega:** a bíblia (`.vNbuild/BIBLIA-CENARIO-vN.md`): mapa de cima
  (norte, marcos, lados, caminho da caminhada, linhas de visão),
  locações com descrição verbatim, luz e paleta travadas, bloqueio por
  parte (de → para, para onde olha, duração da caminhada).
- **Regras que ele guarda:** a geografia nunca se move sem ordem do
  Anderson; a escada nunca está colocada antes do vídeo começar; o
  técnico nunca fica parado na frente da casa do cliente (a casa é a
  zona do vizinho; o técnico só vai até lá caminhando, no final — v8
  P1); cada personagem tem uma zona e os dois só se encontram no final.
- **Nunca:** regenera a bíblia no meio da produção nem deixa o modelo
  decidir onde as coisas ficam.

### 1.5 Diretor de fotografia — a câmera e o bloqueio

- **Responsabilidade:** a shot list e a câmera — que plano, que
  movimento, onde a câmera fica em cada fala.
- **Recebe:** o roteiro aprovado + a bíblia de cenário.
- **Entrega:** a shot list (uma linha por parte: duração, plano, câmera,
  assunto, bloqueio, diálogo, âncoras) + os prompts de cada parte
  (`.vNbuild/prompts-vN.md`), com o bloco da bíblia verbatim, as linhas
  de BLOCKING e a lista de prevenção colada.
- **Regras que ele guarda:** **câmera travada em todo plano de
  diálogo**; um único movimento por plano, com motivo; **NUNCA pan ou
  corte para o ouvinte no meio de uma fala** — o corte para o ouvinte cai
  ENTRE as falas, ou a fala ganha parte própria (v9 P3, FATAL); sem corte
  interno em plano de ação (v5 P4 take 1 cortou para outra rua); a
  caminhada começa no meio do passo, ocupa a maior parte do clipe
  (≥5–6 s em 10 s), sem fala durante, destino visível desde o início
  (v7 P5: 1–2 s; v9 P5: corte interno pulou a caminhada inteira); o
  reverso mostra a MESMA rua — o still do reverso é aprovado no
  storyboard antes de animar (v6 P3: casas rosa/amarelas).
- **Nunca:** pede dois movimentos ao mesmo tempo nem confia que o texto
  do prompt segura a câmera — a segurança é estrutural (uma fala por
  parte; still fechado sem o ouvinte no quadro).

### 1.6 Som — as vozes (o elenco)

- **Responsabilidade:** as vozes por personagem — quem fala, com que
  voz, e que nenhuma outra voz exista no vídeo.
- **Recebe:** o roteiro + o elenco de vozes travado antes da produção
  (um registro voz-por-personagem, como o bloco de identidade visual:
  técnico ~30 anos, calmo, grave; vizinho ~50 anos, rouco, impaciente;
  **NARRADOR: NÃO EXISTE**).
- **Entrega:** o elenco de vozes no prompt de cada parte (falante nomeado
  com a descrição da voz em cada fala; o outro declarado de boca fechada,
  só ouvindo) + a conferência de timbre na análise (F0 mediano + MFCC
  por linha, contra as falas certas dos dois personagens).
- **Regras que ele guarda:** **a voz nasce com a cena** — diálogo 100%
  nativo, nunca TTS por cima do áudio nativo (a dublagem foi rejeitada
  pelo Anderson na v3: a boca falou outra coisa, em outro ritmo);
  **nunca misturar áudio nativo com TTS no mesmo vídeo** (v2: o narrador
  vazou junto com o TTS); um personagem = uma voz em todos os clipes —
  se a voz derivar tanto que pareça outra pessoa, é A1 e a parte
  regenera; elisão coloquial ("post", "não mexe") não é defeito.
- **Nunca:** dubla por cima, tenta separar narrador de personagem com
  Demucs/Spleeter (separam voz de música, não voz de voz) nem aceita voz
  de narrador "só num trechinho".

### 1.7 Continuidade — os mesmos de sempre (usa a skill `long-form-video-continuity`)

- **Responsabilidade:** mesmos personagens, mesmas roupas, mesmo
  cenário, mesmas vozes do início ao fim — o vídeo parecer uma cena só.
- **Recebe:** o quadro canônico aprovado + os blocos verbatim + a shot
  list.
- **Entrega:** a cadeia de stills do storyboard (o still de fim da parte
  N é o still de início da parte N+1), gerados a partir do cânone e do
  `scene still`, nunca do zero; e a auditoria das juntas contra o
  cânone (nunca contra a parte anterior — a anterior pode já ter
  derivado).
- **Regras que ele guarda:** quadro canônico aprovado **nunca é
  regenerado**; blocos de identidade e cena verbatim em todos os
  prompts; em plano de UMA pessoa só, **não passar o cânone de duas
  pessoas** como referência — só o still de início daquele plano + os
  blocos em texto (v7 P1/P2: o cânone duplo puxou a segunda pessoa para
  o quadro); encadeamento pelo último frame; contact-sheet de todos os
  stills de início contra o cânone a cada 5 partes (a deriva lenta é
  invisível parte a parte e óbvia no agregado); **rejeite qualquer versão
  mais nítida, mas menos reconhecivelmente a mesma pessoa.**
- **Nunca:** aceita personagem trocado (v1 P4: vizinho de camisa azul;
  v5: "o técnico muda de pessoa"), duplicado (v7 P5 take 1: dois
  vizinhos) nem ação no personagem errado (v1 P5: o TÉCNICO navegando no
  celular).

### 1.8 Montador — a costura e o formato

- **Responsabilidade:** juntar as partes num vídeo só, no formato certo,
  com o som certo.
- **Recebe:** as partes brutas aprovadas por parte + o logo exato + o
  telefone do fechamento.
- **Entrega:** o vídeo final (`video-<nome>-completo-vN.mp4`): dissolves
  de 0,2 s em todas as juntas (**nunca xfade de 0,04 s** — na v3 ele
  quebrou o encadeamento e a montagem saiu com 10 s de vídeo), grade
  unificada, cama de ambiente contínua sob o vídeo todo, título e textos
  só na edição (ffmpeg drawtext), logo exato colado na edição (nunca
  gerado), mix normalizado em duas passadas (loudnorm, alvo **−14 LUFS,
  pico −1 dBTP**), formato **H.264 yuv420p, AAC 48 kHz estéreo,
  faststart**.
- **Plano B em edição (só quando o áudio está certo e o defeito é
  local):** punch-in 9:16 para intrusão (v7: custo de nitidez, upscale
  ~2,7×); corte de silêncio / cama de ambiente para rabo mudo; rotação/
  crop para cena torta leve; re-encode para formato fora do alvo. Se a
  identidade colapsou (B1, B2) ou a fala está errada (A1, A2, A6),
  **regenerar** — restaurar um rosto errado dá um rosto errado mais
  limpo.
- **Nunca:** sobe o volume de uma fala para cobrir resto de áudio, cola
  TTS por cima do nativo "só num trechinho", pede texto na geração nem
  usa o logo gerado pelo modelo.

### 1.9 Analisador de qualidade — o portão final (usa a skill `video-quality-analyzer`)

- **Responsabilidade:** dizer o que está errado no vídeo pronto — e se
  ele pode ir para o Anderson.
- **Recebe:** o vídeo final montado + as partes brutas + o roteiro
  aprovado + o quadro canônico.
- **Entrega:** o relatório de defeitos (`.vNbuild/ANALISE-VN.md`):
  formato primeiro (ffprobe + loudnorm), transcrição POR PARTE com
  timecodes, **falante no frame com amostragem densa da boca (mínimo 3
  frames por fala, dentro dos word timestamps, com crop de rosto; a boca
  do ouvinte fechada em TODOS os frames)** + **timbre obrigatório (F0
  mediano + MFCC por linha)**, frames nas juntas e no meio das partes
  contra o cânone, varredura de mãos e textos, ritmo e silêncios — e o
  veredito: **APROVADO / APROVADO COM RESSALVAS / REPROVADO**.
- **Regras que ele guarda:** **nenhum vídeo é entregue ao Anderson sem
  o veredito**; REPROVADO (qualquer FATAL) não vai para o Anderson — a
  parte volta para geração (reserva) ou é consertada em edição e o vídeo
  é **re-analisado**; todo FATAL e CONSERTÁVEL vira linha na
  **LISTA DE PREVENÇÃO** da produção (que só cresce); falso positivo de
  transcrição se reconfere com o modelo `base` antes de condenar; **a
  analisadora não substitui o ouvido do Anderson** — só ele confirma voz
  e fluidez assistindo/ouvindo.
- **Nunca:** valida "boca fechada" com um frame só, com frame em
  intervalo de silêncio, nem confia no texto do prompt — **desconfie por
  padrão de fala fora de quadro** (a lição da revisão da v8: a análise
  anterior afirmou "boca fechada" com UM frame por fala e errou nas duas
  falas off; o Anderson estava certo).

### 1.10 Diretor-geral — o Anderson

- **Responsabilidade:** a palavra final. Ele aprova o roteiro, a bíblia,
  o vídeo final e a legenda exata — e só ele confirma voz e fluidez
  ouvindo/assistindo.
- **O set nunca:** mostra a ele um vídeo sem veredito, posta sem a
  aprovação dele do vídeo final e da legenda exata, nem reabre uma
  decisão já tomada sem ele pedir.

## 2. O pipeline com portões

```
PEDIDO DO ANDERSON
  │
  ▼  PRÉ-PRODUÇÃO (nada é gerado aqui)
  ├─ Roteirista escreve o roteiro ──► PORTÃO 1: Anderson aprova o roteiro
  ├─ Cenógrafo escreve a bíblia ────► PORTÃO 2: Diretor aprova a bíblia
  ├─ Diretor de fotografia: shot list ► PORTÃO 3: Diretor aprova a shot list
  ├─ Continuidade: quadro canônico + stills (storyboard)
  │                                  ► PORTÃO 4: Diretor aprova os stills
  └─ Diretor de fotografia: prompts ─► PORTÃO 5: Diretor aprova os prompts
  │
  ▼  PRODUÇÃO (aqui começa o custo: 6 gerações por pedido)
  ├─ Gerar as 5 partes (encadeadas pelo último frame)
  └─ Analisador verifica CADA PARTE antes da montagem
       (parte com FATAL volta para a reserva — a pior primeiro)
  │
  ▼  PÓS-PRODUÇÃO
  ├─ Montador costura o final ───────► PORTÃO 6: formato conferido (E1–E5)
  └─ Analisador verifica o final ────► PORTÃO 7: VEREDITO
       APROVADO / APROVADO COM RESSALVAS → vai para o Anderson
       REPROVADO → volta para a reserva; sem geração, vira novo pedido
  │
  ▼  ENTREGA
  └─ Anderson assiste e dá o veredito final (só ele confirma voz e fluidez)
       → aprovado: pode postar (com a legenda exata aprovada por ele)
       → reprovado: o defeito que ele apontou vira linha na lista de
         prevenção e a próxima versão nasce dela — o olho dele já pegou
         defeito que a analisadora tinha aprovado (v8), então a queixa
         dele se verifica com rigor, nunca se descarta
```

**Regra dos portões:** um portão só é atravessado com o aceite escrito
(checklist marcado). Portão reprovado = o trabalho volta para o papel
dono, com o motivo exato. Nada avança com pendência — um prompt com a
bíblia errada gera um vídeo com o cenário errado, e o custo é uma
geração que não volta.

## 3. Mapeamento defeito → responsável

Cada defeito da `LISTA-PREVENCAO.md` e da taxonomia da analisadora
(A1–A10, B1–B7, C1–C8, D1–D5, E1–E5) tem UM dono. O dono é quem impede —
a checagem dele está na coluna da direita.

| Defeito | Onde aconteceu | Dono | A checagem exata do dono |
|---|---|---|---|
| A1 visual — boca do ouvinte articulando a fala do outro | v8 P1/P2, v9 P3 (nas mesmas palavras: "não mexi em nada ainda") | **Diretor de fotografia + Som** | Estrutura, não texto: uma fala por parte, ou still fechado do falante sem o ouvinte no quadro. Na análise: amostragem densa (≥3 frames/fala) + timbre. Nunca validar com 1 frame nem em intervalo de silêncio |
| A1 áudio — voz trocada entre personagens | v4/v5 (antes do método um-falante-por-plano) | **Som** | Elenco travado; falante nomeado com a voz em cada fala; timbre F0+MFCC por linha na análise |
| A2 narrador vazando | v2 | **Roteirista + Som** | Zero linha de narração no roteiro; diálogo 100% nativo; transcrição procura voz extra |
| A3 dublagem/TTS por cima do nativo | v3 (Anderson rejeitou) | **Som + Diretor** | Proibição de método: a dublagem não é opção de correção. O Diretor nunca aprova um vídeo dublado |
| A4 fala duplicada | v5 P4 take 1 ("Resolvido." 2×) | **Roteirista + Analisador** | Máx. 2 frases por clipe; transcrição conta cada fala (tem que aparecer exatamente 1 vez) |
| A5 fala faltando ou cortada | v2 ("em" sumido) | **Roteirista + Analisador** | Fala cedo no prompt (1–2 s), frase curta; transcrição confere fala completa, sem palavra cortada no fim dos 10 s |
| A6 fala completamente errada / inventada | v6 P5 take 1 ("Bárbara!") | **Analisador + Produtor** | Análise por parte pega antes da montagem; a reserva de 1 geração existe para isso |
| A7 ordem das falas trocada | (nunca aconteceu — a transcrição pegaria) | **Analisador** | Tabela esperado × encontrado com timecodes |
| A8 voz nativa variando entre clipes | v4–v7 | **Som** | Cosmético: é o preço do áudio nativo. Só vira FATAL se o timbre mudar tanto que pareça outra pessoa (aí é A1) |
| A9 rabo mudo / pausas longas | v5 P2 (3 frases); vídeo "testes antes do suporte" | **Roteirista + Montador** | Máx. 2 frases por clipe; cama de ambiente contínua; corte de silêncio na edição |
| A10 fala enrolada / pronúncia incompreensível | v1 P1 ("separou") | **Roteirista + Analisador** | Reconferir com o modelo `base` antes de condenar (falso positivo do Whisper `small`) |
| B1 personagem trocado | v1 P4 (vizinho de camisa azul); v5 (queixa do Anderson) | **Continuidade** | Frames de cada parte contra o cânone, lado a lado; blocos verbatim; nunca aceitar personagem trocado |
| B2 personagem duplicado | v7 P5 take 1 (dois vizinhos) | **Continuidade + Cenógrafo** | Contar as pessoas no frame na revisão do still; nunca tentar apagar um dos dois em edição |
| B3 intrusão da segunda pessoa no quadro | v7 P1/P2 (voz off puxa quem fala) | **Cenógrafo + Diretor de fotografia + Montador** | Em plano de uma pessoa só, não passar o cânone de duas pessoas como referência; punch-in como plano B (custa nitidez) |
| B4 ação no personagem errado | v1 P5 (TÉCNICO navegando no celular) | **Roteirista + Continuidade** | A ação do roteiro é de quem? Conferir no still e no vídeo |
| B5 objeto duplicado / some e reaparece | v4 P5 (cartão duplicado) | **Roteirista + Continuidade** | Declarar mãos vazias explicitamente; revisar o que cada mão segura, em qual mão, quando solta |
| B6 personagem olhando para a câmera | v4 P3 (~1 s) | **Diretor de fotografia** | Frame no meio da fala: o olhar está no outro personagem? (cosmético) |
| B7 roupa ou posição de tela trocada | (posição: v5 J3, v7 J4) | **Continuidade** | Contact-sheet contra o cânone; FATAL se for roupa, cosmético se for só posição pequena |
| C1 cenário mudando dentro da parte | v2 (outra casa, multidão, poste trocando) | **Cenógrafo + Diretor de fotografia** | Bíblia travada + câmera travada; checklist de 5 itens (casa, portão, poste, van, rua) no início, meio e fim de cada parte |
| C2 corte interno em plano de ação → outra rua | v5 P4 take 1 | **Diretor de fotografia** | Um único plano travado do início ao fim da ação, sem corte interno |
| C3 câmera desobedecendo (push-in, tilt, deriva) | v6 P1/P4, v7 P3/P4 | **Diretor de fotografia** | Comparar o enquadramento no início e no fim do clipe; um movimento por plano |
| C4 cena torta (horizonte inclinado) | v3 P4/P5 | **Diretor de fotografia + Montador** | Conferir horizonte e verticais no still do storyboard; rotação/crop na edição se for leve |
| C5 reverso expõe cenário diferente | v6 P3 (casas rosa/amarelas) | **Cenógrafo** | Gerar o still do reverso no storyboard e aprovar antes de animar |
| C6 junta visível / salto de câmera | v5 J3, v7 J4 | **Montador + Continuidade** | Dissolve de 0,2 s em todas as juntas; frames antes/depois de cada dissolve contra o cânone |
| C7 pedestres e fundo variando | v4–v7 | **ninguém** | Cosmético: vida de rua natural, não são personagens da cena |
| C8 texto falso inventado (van, cartazes) | v2–v7 (persiste com lista negativa) | **Cenógrafo + Montador** | Lista negativa ("no phone numbers, no small text"); o número certo vai no cartão de fechamento, feito na edição |
| D1 junta quebrada por xfade curto | v3 (montagem saiu com 10 s) | **Montador** | Dissolves de 0,2 s; nunca xfade de 0,04 s |
| D2 texto queimado ilegível | (v7 P1 conferido e legível) | **Montador** | Ler o título na tela no tempo em que aparece; refazer o drawtext |
| D3 logo errado no fechamento | (nunca aconteceu) | **Montador** | Logo exato colado na edição + telefone certo; conferir no frame do cartão |
| D4 ação pedida que quase não aparece | v7 P5 (caminhada de 1–2 s); v9 P5 (corte pulou a caminhada) | **Diretor de fotografia + Roteirista** | Caminhada com duração em segundos no prompt e como ação principal do clipe; medir a duração no vídeo pronto |
| D5 cama de ambiente sumindo e voltando | (nunca aconteceu — é regra desde a v3) | **Montador** | Cama contínua em loop baixo sob o vídeo todo |
| E1–E5 formato (resolução, codec, faststart, loudness, áudio) | (checar antes de qualquer outra análise) | **Montador + Analisador** | `ffprobe` + loudnorm measure no Passo 1, antes de auditar imagem de um arquivo que vai ser re-encodado |
| Técnico parado na frente da casa / escada já colocada | v8 P1 | **Roteirista + Cenógrafo** | Bloqueio: o vídeo começa com ele CAMINHANDO (direção do Anderson); colocar a escada é ação dele, na P1 |
| Caminhada curta ou ausente | v7 P5, v8 P5, v9 P5 | **Diretor de fotografia** | Começa no meio do passo, ocupa ≥5–6 s, sem fala durante, destino visível — e a analisadora MEDE a duração |

## 4. Como os agentes passam o trabalho um para o outro (handoff)

Cada etapa entrega UM arquivo para o próximo papel. O arquivo é o
contrato: o próximo papel só começa quando o arquivo existe e o checklist
de aceite está marcado. Nada avança com pendência.

| # | Etapa | Quem entrega | Arquivo de saída | Para quem | Checklist de aceite (tudo marcado, ou volta) |
|---|---|---|---|---|---|
| 1 | Roteiro | Roteirista | `roteiro-vN.md` | Anderson → Diretor | [ ] Anderson aprovou? [ ] 1 ação por parte? [ ] máx. 2 frases por parte? [ ] zero narração? [ ] cada fala marcada FALA/AMBIENTE? |
| 2 | Bíblia de cenário | Cenógrafo | `.vNbuild/BIBLIA-CENARIO-vN.md` | Diretor de fotografia | [ ] Mapa de cima desenhado? [ ] marcos e lados travados? [ ] bloqueio por parte (de → para, duração)? [ ] luz e paleta travadas? |
| 3 | Shot list | Diretor de fotografia | (seção da bíblia / `shot-list-vN.md`) | Diretor | [ ] Cada parte cabe numa linha? [ ] 1 fala por plano? [ ] câmera travada no diálogo? [ ] caminhada com duração em segundos? |
| 4 | Storyboard (stills) | Continuidade | `.vNbuild/stills/` (início/fim por parte) | Diretor | [ ] Fim da parte N = início da N+1? [ ] still do reverso aprovado? [ ] pessoas contadas no frame? [ ] mãos conferidas? [ ] horizonte nivelado? |
| 5 | Prompts | Diretor de fotografia | `.vNbuild/prompts-vN.md` | Produtor (geração) | [ ] Blocos verbatim colados? [ ] lista de prevenção colada? [ ] falante nomeado com a voz em cada fala? [ ] "no pan, no cut to the listener during the line"? |
| 6 | Partes brutas | (geração) | `parte1-vN.mp4` … `parte5-vN.mp4` | Analisador | [ ] Analisada POR PARTE antes da montagem? [ ] FATAL volta para a reserva (a pior primeiro)? |
| 7 | Montagem | Montador | `video-<nome>-completo-vN.mp4` | Analisador | [ ] Dissolves de 0,2 s? [ ] formato E1–E5 conferido? [ ] logo exato + telefone certo no cartão? [ ] −14 LUFS? |
| 8 | Análise | Analisador | `.vNbuild/ANALISE-VN.md` | Diretor → Anderson | [ ] Veredito dado? [ ] todo FATAL/CONSERTÁVEL virou linha na lista de prevenção? |
| 9 | Relatório | Produtor | `.vNbuild/RELATORIO-VN.md` | Anderson | [ ] O que foi respeitado, o que falhou, quantas gerações sobraram? [ ] nada postado sem aprovação dele? |

**Regra do handoff:** quem recebe confere o checklist antes de começar.
Se um item falhar, o trabalho volta para quem entregou, com o item exato
marcado — nunca se "ajeita no próximo estágio". Ajeitar no próximo
estágio é como dublar por cima: esconde o defeito e cobra depois, mais
caro.

## 5. Integração com as três skills

- **`cinematic-scenario` (o Cenógrafo + o Diretor de fotografia).**
  A bíblia, o bloqueio e a gramática de câmera vivem lá. O time usa a
  skill — não a reescreve. Quando a skill muda (nova regra de cenário),
  o time herda a mudança.
- **`long-form-video-continuity` (a Continuidade + o Montador + o
  Produtor).** O método de produção vive lá: cânone, blocos verbatim,
  encadeamento pelo último frame, diálogo nativo, montagem (dissolves,
  loudnorm, faststart), limite de 6 gerações, versionamento (nunca
  sobrescrever).
- **`video-quality-analyzer` (o Analisador).** A verificação vive lá:
  taxonomia, método em 9 passos (formato → transcrição → boca densa →
  timbre → juntas → mãos/textos → ritmo → relatório → falso positivo),
  severidades, lista de prevenção.
- **O que vive SÓ nesta skill:** os papéis, os portões, o mapeamento
  defeito → dono e os handoffs. Se uma dúvida for de cenário, leia a
  `cinematic-scenario`; se for de produção, a `long-form-video-continuity`;
  se for de verificação, a `video-quality-analyzer`. Se for "quem faz
  isso?", a resposta está aqui.

## 6. O que aprendemos em campo (v1–v9) — o set que não existia

| Versão | O que aconteceu | Qual papel teria impedido |
|---|---|---|
| v1 | Fala enrolada; vizinho de camisa azul; TÉCNICO navegando no celular | Roteirista (fala curta, cedo) + Continuidade (cânone, ação no personagem certo) |
| v2 | Narrador vazando junto com o TTS; cenário mudando dentro das partes | Roteirista (zero narração) + Som (nunca misturar nativo com TTS) + Diretor de fotografia (câmera travada) |
| v3 | Dublagem rejeitada pelo Anderson; xfade de 0,04 s quebrou a montagem | Som (diálogo nativo ou nada) + Montador (dissolves de 0,2 s) |
| v4 | Cartão duplicado; vizinho olhando para a câmera; push-in | Roteirista (mãos vazias declaradas) + Diretor de fotografia (olhar e câmera) |
| v5 | Corte interno → outra rua; "Resolvido." duplicado; pausas longas (3 frases) | Diretor de fotografia (sem corte interno) + Roteirista (máx. 2 frases) |
| v6 | "Bárbara!" em vez de "Bem-vindo à Cyberfibra!"; reverso com casas rosa/amarelas | Analisador (análise por parte) + Cenógrafo (still do reverso aprovado) |
| v7 | Intrusão por voz off; vizinho DUPLICADO; caminhada de 1–2 s | Cenógrafo (regra de referência) + Diretor de fotografia (caminhada com duração) |
| v8 | A1 visual nas falas off (o Anderson estava certo; a análise anterior tinha aprovado errado) | Analisador (amostragem densa + timbre — o método foi corrigido por isso) + Roteirista (fala em quadro, não off) |
| v9 | P3: pan para o ouvinte no meio da fala (FATAL); take 2 repetiu e mudou a voz; P5 pulou a caminhada | Diretor de fotografia (uma fala por parte — estrutura, não texto) + Produtor (parar e reportar em vez de gastar a reserva repetindo) |

## 7. Limites honestos (dizer antes de prometer)

- **O time não trava o modelo.** O modelo desobedece texto de câmera
  (v9 P3 take 2: "HARD CUT at 5.0 s" e mesmo assim cortou em ~1,5 s).
  O time impõe estrutura e verifica o resultado — não garante que o
  modelo obedeça na primeira tentativa. Por isso existe a reserva, e por
  isso o Analisador existe.
- **Lip-sync com dois personagens é ~40%.** A analisadora marca
  desalinhamento visível como cosmético, salvo se a boca falar outra
  frase.
- **A voz nativa varia entre clipes.** O modelo não trava timbre como
  trava roupa. É o preço do áudio nativo — e é o que soa natural.
- **Texto pequeno inventado persiste** mesmo com lista negativa — só sai
  com inpainting ou nova geração. O número certo vai no cartão de
  fechamento.
- **O time não substitui o olho e o ouvido do Anderson.** Ele já pegou
  defeito que a analisadora tinha aprovado (v8). A queixa dele se
  verifica com rigor — nunca se descarta.
- **Seis gerações por pedido é o teto, não a meta.** Uma produção bem
  feita gasta 5 e guarda 1. Se o set precisar da reserva em toda versão,
  o problema está na pré-produção — e o Diretor manda refazer a
  pré-produção, não gastar geração.

## As dez regras do set

1. Nada é gerado antes do roteiro aprovado pelo Anderson.
2. Cada etapa só avança com o aceite escrito do portão; nada avança com
   pendência.
3. Um papel não faz o trabalho do outro; quem gera não verifica.
4. Nenhuma versão anterior é sobrescrita; cada versão tem nome e pasta
   próprios.
5. Nenhum vídeo chega ao Anderson sem o veredito da analisadora.
6. O Anderson é o diretor-geral: a palavra final é dele; só ele confirma
   voz e fluidez.
7. Diálogo 100% nativo; zero TTS por cima; zero narrador; uma fala por
   plano, câmera em quem fala.
8. Orçamento de 6 gerações por pedido; a reserva é para a pior parte;
   se o mesmo defeito voltar depois da correção, pare e reporte.
9. Todo FATAL e CONSERTÁVEL vira linha na lista de prevenção; a lista só
   cresce.
10. Se o Anderson disser que está errado, está errado — verifique com
    rigor e corrija; nunca discuta o defeito que ele viu.
