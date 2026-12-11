# Cenários cinematográficos em vídeo (cinematic-scenario)

## Quando usar

- Use SEMPRE que um vídeo em partes precisar de um lugar que seja um
  lugar de verdade — com geografia fixa, personagens que andam nele e
  câmera que conta a história. O cenário é a base sobre a qual o vídeo
  é gerado, não um detalhe do prompt.
- Use ANTES de gerar o primeiro clipe, junto com o roteiro aprovado:
  cenário é pré-produção, não conserto. Quem tenta consertar cenário
  depois do vídeo pronto gasta as gerações de reserva e entrega um
  remendo — ou um remendo que não segura (v9 P3).
- Vale para Cyberfibra, Jota e qualquer série em partes (anúncio, filme,
  série, tutorial dramatizado).
- NÃO use para vídeo de um clipe só sem deslocamento de personagem, nem
  para montagem de clipes independentes (cada clipe pode ter sua própria
  cena).

## Fonte / origem

- Skill própria da MuMu, criada em 2026-12-11 a pedido do Anderson,
  porque o vídeo "estava no caminho, mas ainda não tá bom" — e o que
  faltava era o cenário: o técnico começava parado na frente da casa do
  cliente, a rua mudava entre as partes, a câmera ia para o ouvinte no
  meio da fala.
- Prova de campo: vídeo "Você parou a minha internet" (Cyberfibra),
  5 partes de 10 s, versões v1–v9 em
  `workspace/cyberfibra-telecom/identidade/` (relatórios em `.v7build/`,
  `.v8build/`, `.v9build/`; análises em `.v7build/`, `.v8build/`,
  `.v9build/`; `LISTA-PREVENCAO.md`). **Cada regra abaixo nasceu de um
  defeito real dessas versões — nada ali é teoria sem teste.**
- Trabalha JUNTO com as outras duas skills da MuMu (leia-as quando
  precisar do detalhe de cada camada; esta skill não duplica o conteúdo
  delas — ver §6):
  - `long-form-video-continuity` — o método de produção: quadro
    canônico, blocos verbatim, encadeamento pelo último frame, diálogo
    nativo, montagem.
  - `video-quality-analyzer` — a verificação: taxonomia de defeitos
    (C1–C8 para cenário e câmera), amostragem densa da boca, timbre
    F0+MFCC, lista de prevenção.

## Os três princípios

1. **O vídeo é gerado EM CIMA do cenário, nunca o contrário.**
   Primeiro o lugar existe — no papel, com mapa, posições e luz. Depois
   a câmera entra nele. Sem bíblia de cenário, cada clipe inventa o seu
   próprio lugar, e o vídeo vira cinco lugares diferentes com os mesmos
   personagens (v2).
2. **Geografia é invariância.** O poste está sempre no mesmo lugar em
   relação ao portão; a van nunca muda de lado; a casa nunca troca de
   cor. Se a geografia muda, a história muda de lugar — e o espectador
   percebe a troca de lugar antes de qualquer defeito de rosto.
3. **A câmera conta a história, não decora.** Cada movimento de câmera
   tem um motivo: seguir a caminhada, cortar para quem fala. Câmera que
   passeia redesenha o cenário a cada quadro — e o cenário redesenhado
   é outro lugar (v2, v6).

## 1. A bíblia de cenário (scenario bible)

A bíblia é o documento fixo do cenário. É criada **UMA VEZ**, antes de
gerar qualquer parte, aprovada pelo Anderson, e **nunca é regenerada**
— como o quadro canônico. Se a geografia precisar mudar, muda-se a
bíblia com a aprovação dele, e todas as partes seguintes usam a bíblia
nova. A bíblia pode CRESCER (novas regras de prevenção entram nela),
mas a sua geografia não se move sem ordem dele.

### 1.1 O mapa de cima (top-down)

Desenhe o cenário visto de cima, com norte, antes de escrever qualquer
prompt. O mapa trava: onde fica cada coisa, de que lado da rua, e por
onde cada personagem anda. Sem o mapa, "perto do poste" e "na frente da
casa" são palavras vazias — e o modelo coloca o técnico parado na
frente da casa (v8 P1).

O mapa tem: norte e sul (para onde a rua corre); cada locação com nome;
a posição da câmera em cada plano; o caminho da caminhada (setas); as
linhas de visão (quem vê quem, de onde); e o que fica FORA do quadro em
cada plano.

```
VISTA DE CIMA — rua residencial (a rua corre norte–sul; norte para cima)

        NORTE (fundo da rua)
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │  CASA AZUL         RUA (estreita, asfalto)       │
  │  ┌──────────┐      ↑ o técnico caminha          │
  │  │ portão   │      │ do sul para o norte         │
  │  │ verde    │      │                             │
  │  │ pilar de │      │   POSTE de madeira ─┐       │
  │  │ tijolo   │      │   escada vermelha   │       │
  │  │ (cartaz) │      │                     │       │
  │  └──────────┘      │   VAN AZUL          │ casas │
  │  ZONA DO VIZINHO   │   (estacionada      │ do    │
  │  (só ele, até P5)  │    atrás do poste)  │ outro │
  │                    │                     │ lado  │
  │  ← linha de visão →│←─ rua ─────────────→│       │
  │  portão ↔ poste    │                     │       │
  └──────────────────────────────────────────────────┘
        SUL (câmera / entrada da rua)
```

Regras do mapa (valem para todas as partes):
- **Esquerda e direita nunca trocam.** O portão fica sempre à esquerda
  do poste quando a câmera olha para o norte, e vice-versa. Se um
  ângulo inverter os lados, o lugar virou outro lugar (v9 P5: corte
  interno com ângulo invertido, poste → portão).
- **O poste, a van, o portão e o pilar nunca se movem.** São os quatro
  marcos do cenário. Se um deles sumir ou mudar de lugar entre partes,
  o cenário derivou.
- **A câmera tem um lado.** Em plano aberto, a câmera fica no sul
  olhando para o norte (vê portão à esquerda, poste à direita). No
  reverso, a câmera fica no norte olhando para o sul — e o reverso
  mostra a MESMA rua do outro lado, nunca outra rua (v6 P3).

### 1.2 As locações (descrição verbatim)

Cada locação tem UMA descrição, escrita uma vez, colada **verbatim, sem
mudar uma palavra**, em todos os prompts — é o bloco de cena da
`long-form-video-continuity`, estendido com posição no mapa. Só os
valores de posição variam por parte (ver §2). Exemplo (o bloco real da
produção Cyberfibra, com as posições):

```
SCENE — residential street, same day, bright daylight
Light: bright midday sun, clear sky, warm daylight, soft shadows.
Location: same narrow residential street, running north–south.
  WEST side (camera-left): blue house; green metal gate; red-brick
  pillar covered in posters, next to the gate.
  EAST side (camera-right): wooden utility pole with black cables;
  red extension ladder leaning on the pole; blue van with
  "Cyberfibra" in white and orange parked behind the pole,
  no phone numbers, no small text.
Palette: vivid blue, warm skin tones, green gate, red ladder.
```

### 1.3 Luz e paleta

- Uma hora do dia por produção, travada na bíblia: **sol de meio-dia,
  céu claro, luz quente, sombras suaves** (Cyberfibra). Luz dramática
  grava sombra na identidade e contamina os próximos clipes.
- Paleta travada: azul vivo (uniforme + van), pele morena quente,
  portão verde, escada vermelha, tijolo. Se uma parte sair com outra
  paleta (casas rosa/amarelas no reverso da v6 P3), o cenário derivou.
- A luz vem sempre do mesmo lado: sol alto, sombras curtas caindo para
  o mesmo lado em todas as partes.

### 1.4 Posições e linhas de visão

A bíblia traz, para cada momento da história, onde está cada
personagem no mapa — uma tabela de posições (ver o exemplo completo
no §5). E as linhas de visão:
- O vizinho, no portão, olha para a rua (para o leste, em direção ao
  poste).
- O técnico, no poste, olha para a casa (para o oeste, em direção ao
  portão) quando ouve o grito.
- Quando um personagem olha para o outro, ele olha para o LADO CERTO
  do mapa. Olhar para o lado errado é olhar para o nada — e denuncia
  que o cenário não existe.

## 2. Bloqueio (blocking)

Bloqueio é: onde cada personagem está, para onde anda e para onde olha
em cada parte. Sem bloqueio escrito, o modelo decide sozinho — e ele
decide deixar o técnico parado na frente da casa (v8 P1) ou pular a
caminhada (v9 P5).

### 2.1 A caminhada (as regras que faltavam)

A caminhada é a ação que o modelo mais comprime e mais pula. Regras:

- **Comece no meio do passo.** O vídeo (ou a parte) começa com o
  personagem JÁ andando, no meio da passada — nunca parado, nunca
  começando a andar do zero. "He is walking when the video begins, he
  is NOT standing still." (v9 P1 funcionou assim.)
- **A caminhada ocupa a maior parte do clipe.** Num clipe de 10 s, a
  caminhada dura **pelo menos 5–6 s**; as falas e o aperto de mãos vêm
  SÓ depois da chegada. Escreva a duração em segundos no prompt ("he
  walks for most of the clip, about 6 seconds") e coloque a caminhada
  PRIMEIRO na descrição da ação — o modelo comprime o que vem por
  último (v7 P5: 1–2 s; v8 P5: ~4 s; v9 P5: corte interno pulou a
  caminhada inteira).
- **O destino está visível desde o início.** Quem caminha anda em
  direção a uma coisa que já está no quadro (o poste, o portão). Andar
  sem destino visível vira andar no lugar.
- **Sem fala durante a caminhada.** As falas começam depois da
  chegada. Fala durante a caminhada vira fala andando — e o modelo
  corta a caminhada para chegar na fala.
- **A caminhada é a ação do clipe, não o preâmbulo.** Se a parte é "ele
  caminha até o portão", a caminhada É o clipe. Não peça caminhada +
  aperto + duas falas em 10 s e espere que caiba tudo (v7 P5).

### 2.2 Linhas de visão e olhares

- Cada olhar tem uma direção no mapa: o técnico no poste olha para o
  oeste (casa); o vizinho no portão olha para o leste (rua/poste).
- Quando o técnico ouve o grito, ele vira a cabeça E os ombros para a
  casa — não só os olhos. O giro do corpo é o que vende que ele ouviu
  alguma coisa vindo de lá.
- O ouvinte nunca olha para a câmera no meio da fala do outro (v4 P3:
  vizinho olha para a câmera por ~1 s — cosmético, mas denuncia que o
  cenário não existe para ele).

### 2.3 Separação (zonas)

- Cada personagem tem uma zona: **o técnico é da rua/poste; o vizinho
  é do portão/casa.** Eles só se encontram no portão, no final (P5).
- Os dois nunca estão no mesmo quadro antes do encontro — salvo o
  plano/contraplano com corte duro ENTRE as falas (ver §3.3).
- O técnico nunca fica parado na frente da casa do cliente. A casa é
  a zona do vizinho; o técnico só vai até lá caminhando, no final.
- A escada nunca está colocada antes do vídeo começar. Colocar a
  escada é uma ação do técnico, na primeira parte (v8 P1: escada já
  apoiada no poste desde o frame 1 — a ação foi roubada dele).

### 2.4 O que nunca acontece (lista do bloqueio)

- O técnico parado na frente da casa do cliente.
- A escada já colocada quando o vídeo começa.
- Os dois juntos no quadro antes do encontro final.
- Um personagem andando sem destino visível no quadro.
- Um personagem olhando para o lado errado do mapa.
- A caminhada durando 1–2 s e o resto do clipe parado no destino.

## 3. Gramática de câmera cinematográfica

### 3.1 Tamanho de plano (quando usar cada um)

| Plano | Quando usar | Exemplo (Cyberfibra) |
|---|---|---|
| Plano aberto (wide) | Geografia, caminhadas, chegadas — tudo que precisa mostrar ONDE as coisas estão | P1 (caminhada até o poste), P5 (caminhada até o portão) |
| Plano médio (medium) | Diálogo — um falante, câmera nele, travada | P2 (vizinho no portão), P3 beat 1 (técnico), P4 (técnico) |
| Close (close-up) | Reação, detalhe — com moderação, nunca como substituto do contraplano | O vizinho sorrindo no fim da P5 |
| Plano duplo (two-shot) | SÓ no encontro final, quando os dois estão juntos de propósito | O aperto de mãos no portão (P5) |

### 3.2 Câmera travada no diálogo (sempre)

- Em todo plano de diálogo, a câmera é **travada** (`locked-off,
  static, no movement`). Câmera que passeia redesenha o cenário a cada
  quadro — e o cenário redesenhado é outro lugar (v2: push-in/giro
  inventando outra casa, multidão, outro poste).
- Um único movimento por plano, nunca dois ao mesmo tempo. E o
  movimento tem que ter um motivo: seguir a caminhada, acompanhar a
  subida (tilt de acompanhamento na v7 P4 — cosmético, o lugar não
  mudou).

### 3.3 NUNCA pan ou corte para o ouvinte no meio da fala (a lição da v9 P3)

- **A regra mais importante desta skill.** Durante uma fala, a câmera
  fica NO FALANTE do início ao fim da linha. O corte para o ouvinte
  acontece SÓ ENTRE as falas — nunca dentro de uma linha.
- O que aconteceu na v9 P3 (defeito FATAL): durante "Não, senhor.
  Acabei de chegar. Não mexi em nada ainda." a câmera fez um PAN do
  técnico para o vizinho e terminou nele sozinho — e a boca dele se
  moveu em 3.4 s ("mexi") e 4.0 s ("ainda", dentes visíveis) enquanto
  soava a voz do técnico. O take 2, com prompt reforçado ("HARD CUT at
  5.0 s", "vizinho fora do quadro nos primeiros 5 s"), cortou para o
  vizinho no meio da linha (~1,5–2 s) e repetiu o defeito — e ainda
  mudou a voz do vizinho para um terceiro timbre.
- **O texto do prompt NÃO impede isso.** O modelo desobedece a ordem
  de câmera travada. A saída é ESTRUTURA, não texto: **uma fala por
  parte** (a linha do técnico sozinha numa parte, a do vizinho na
  seguinte), ou um still de referência em plano médio FECHADO do
  falante (sem o portão — e sem o ouvinte — no quadro). Se o ouvinte
  não está no quadro, a câmera não tem para onde ir.
- Plano/contraplano com timestamps (dois tempos numa parte) só funciona
  quando o corte cai ENTRE as falas. Se a fala do primeiro tempo for
  longa, o corte cai no meio dela — e o defeito volta. Por isso, na
  dúvida, uma fala por parte.

### 3.4 Um movimento por plano

- Um plano, um movimento, com um motivo. Exemplos que passam:
  tilt de acompanhamento na subida (v7 P4); push-in leve que não
  redesenha o cenário (v6 P1, cosmético).
- Dois movimentos ao mesmo tempo (pan + tilt, push-in + reframing)
  viram deriva: o modelo redesenha o fundo no meio do movimento.

### 3.5 Como filmar a caminhada para ela aparecer de verdade

- Plano aberto travado, personagem cruzando o quadro OU andando em
  profundidade em direção ao destino visível. Nunca close na caminhada
  (close não mostra para onde ele vai).
- A caminhada é a ação do clipe (ver §2.1): começa no meio do passo,
  dura a maior parte do clipe, sem fala durante, destino visível desde
  o início.
- Na junta entre partes, a caminhada continua: o still de fim da parte
  N (personagem no meio do caminho) é o still de início da parte N+1
  — a cadeia de stills da `long-form-video-continuity` vale para a
  caminhada como para qualquer ação.
- Se a caminhada some no corte (v9 P5: corte interno pulou descida e
  caminhada), o defeito é de bloqueio: o prompt pediu caminhada +
  aperto + duas falas em 10 s. Na próxima versão, ou a caminhada ganha
  a parte inteira, ou o aperto vai para a parte seguinte.

### 3.6 Enquadrar quem ouve uma voz fora de quadro

- A voz fora de quadro é o gatilho nº 1 de boca errada se movendo
  (v8 P1/P2, v9 P3): o modelo anima a boca de quem está em quadro
  conforme o áudio, mesmo com "mouth stays closed" no prompt.
- Por isso: **prefira que toda fala aconteça em quadro, com o falante
  visível.** Voz off só quando o roteiro exigir.
- Se a voz off for inevitável: enquadre o ouvinte **de costas ou de
  perfil, sem a boca visível** durante a fala off (v9 P1: o técnico de
  costas o clipe inteiro — a boca dele nunca é visível, então nenhuma
  voz pode animar a boca errada). Ou deixe o ouvinte fora do quadro.
- Nunca um close frontal do ouvinte enquanto outra voz fala.

### 3.7 Sem corte interno em plano de ação

- Um plano de ação é **um único plano travado do início ao fim da
  ação**. Um corte no meio vira outro lugar (v5 P4 take 1: técnico
  andando numa rua diferente, sem escada/poste/van).
- Se a ação atravessa dois lugares (do poste ao portão), ou um único
  plano aberto cobre os dois, ou o corte acontece NA CHEGADA (um
  tempo da história), nunca no meio da ação (v9 P5: corte interno
  ~3–5 s do poste direto para o portão, com ângulo invertido).
- Na montagem, o dissolve de 0,2 s amortece um pequeno reenquadramento
  entre partes — mas não esconde troca de lugar nem corte interno.

### 3.8 O reverso (contraplano)

- O contraplano mostra a MESMA rua do outro lado — nunca outra rua.
  Antes de animar o reverso, gere o still dele no storyboard e
  aprove: se o still do reverso mostrar casas rosa/amarelas onde o
  cânone tem casas azuis (v6 P3 beat 2), o reverso está errado e a
  parte nem deve ser gerada.
- No reverso, esquerda e direita invertem (é a natureza do contraplano)
  — mas os marcos não somem: o poste continua sendo o poste, o portão
  continua sendo o portão, a van continua atrás do poste.

### 3.9 Horizonte e verticais

- O poste fica vertical e o portão fica nivelado em todas as partes.
  Enquadramento torto é defeito (v3 P4: tilt-up na subida, P5 continua
  no enquadramento inclinado).
- Confira o horizonte e as verticais no still do storyboard, antes de
  animar: torto no still, torto no vídeo. Conserto em edição (rotação/
  crop) custa borda — melhor não gerar torto.

## 4. Como derivar os prompts

O vídeo é gerado EM CIMA do cenário. A ordem é fixa:

```
roteiro aprovado → bíblia de cenário → lista de planos (shot list)
→ prompt completo de cada parte → geração → costura → verificação
```

### 4.1 A lista de planos (shot list)

Uma linha por parte, antes de qualquer prompt:

| Parte | Duração | Plano | Câmera | Assunto | Bloqueio (de → para) | Diálogo | Âncoras |
|---|---|---|---|---|---|---|---|
| P1 | 10 s | aberto | travada | técnico | rua (sul) → poste | — (sem fala) | escada no ombro; destino visível |
| P2 | 10 s | médio | travada | vizinho | portão (parado) | L1 | só ele em quadro |
| P3 | 10 s | médio | travada | técnico → vizinho | poste → portão | L2 → L3 | corte ENTRE as falas |
| P4 | 10 s | médio→aberto | travada | técnico | poste (parado → subindo) | L4 → L5 | sobe no fim |
| P5 | 10 s | aberto | travada | os dois | poste → portão | L6 → L7 | aperto só na chegada |

A shot list é aprovada junto com o roteiro. Se o bloqueio de uma
parte não cabe numa linha da tabela, a parte está pedindo demais em
10 s — quebre em duas partes ou corte a ação.

### 4.2 O template de prompt (copiar e preencher)

Todo prompt segue a fórmula de cinco partes, nesta ordem fixa (a
mesma da `long-form-video-continuity`, com o bloco de cenário
substituído pelo bloco da bíblia):

```
[Cinematografia] + [Bíblia — bloco de cenário verbatim]
+ [Bloqueio] + [Ação] + [Diálogo com timestamps]
+ [Lista negativa]
```

Template literal (diálogo em português brasileiro; resto do prompt em
inglês):

```
Locked-off [wide/medium] shot, 24fps, vertical 9:16.
[IDENTITY — PERSONAGEM verbatim]
[SCENE — bloco da bíblia verbatim, com posições no mapa]
Use reference image 1 as the character identity for [personagem]
and as the environment lock: the same [cenário da bíblia].
Animate this still. Continue the exact same scene, same character,
same clothes, same location, same lighting.
BLOCKING: [personagem] starts [posição inicial no mapa] and
[anda/fica] to [posição final no mapa]. [Ele/ela] is [sozinho/com
quem] in the frame for the whole clip. [Para onde olha, em termos
do mapa: toward the gate / toward the pole.]
[Uma ação principal, com verbo físico e DURAÇÃO: he walks for most
of the clip, about 6 seconds, then ...]
Base ambience: [ambiente da cena]. Then dialogue.
At the [N]-second mark, [personagem] speaks in a [descrição da voz]:
"[fala em português, 1 frase curta]".
[Personagem] speaks only in this shot, on camera, with his mouth
moving; nobody else is in the frame. The camera stays on [personagem]
for the whole line — no pan, no cut to the listener during the line.
No narration. No narrator voice. No voiceover. Only [personagem]
speaks in this clip.
[Lista negativa — incluindo a da LISTA-PREVENCAO.md]
```

**O que mudou em relação aos prompts da v9:** na v9, o bloco SCENE
descrevia o lugar ("same narrow residential street; blue house...").
Aqui, o bloco da bíblia descreve o lugar **com posição no mapa**
(lado oeste/leste, portão à esquerda do poste) e o prompt ganha as
linhas de BLOCKING (de → para, duração da caminhada, para onde olha)
e a ordem de câmera ("stays on the speaker for the whole line — no
pan, no cut to the listener during the line"). O resto do prompt da v9
— identidades verbatim, lista negativa, timestamps — continua igual.

## 5. Exemplo trabalhado: a bíblia completa da Cyberfibra

Esta é a bíblia do vídeo "Você parou a minha internet", pronta para a
próxima versão (v10) nascer em cima dela. Nada aqui é inventado: cada
linha vem do cânone (`.v5build/canon-still-v5.jpg`), dos stills
aprovados (`.v7build/still-rua-v7.jpg`, `.v7build/still-portao-v7.jpg`)
e das lições da v1–v9.

### 5.1 Mapa (o mesmo do §1.1)

Rua estreita norte–sul. Oeste (esquerda da câmera): casa azul, portão
verde, pilar de tijolo com cartazes. Leste (direita): poste de madeira,
escada vermelha, van azul atrás do poste. Sol de meio-dia, céu claro.
A câmera do plano aberto fica no sul, olhando para o norte.

### 5.2 Locações verbatim

```
SCENE — residential street, same day, bright daylight
Light: bright midday sun, clear sky, warm daylight, soft shadows.
Location: same narrow residential street, running north–south.
  WEST side (camera-left): blue house; green metal gate; red-brick
  pillar covered in posters, next to the gate.
  EAST side (camera-right): wooden utility pole with black cables;
  red extension ladder leaning on the pole; blue van with
  "Cyberfibra" in white and orange parked behind the pole,
  no phone numbers, no small text.
Palette: vivid blue, warm skin tones, green gate, red ladder.
```

### 5.3 Bloqueio por parte (roteiro da v9, direção do Anderson)

| Parte | Quem | De → para | Olha para | Câmera | Diálogo |
|---|---|---|---|---|---|
| P1 | técnico | sul da rua → poste (caminhando, escada no ombro) | casa (oeste), de costas para a câmera ao ouvir o grito | aberto, travada | — (sem fala) |
| P2 | vizinho | portão (parado, apoiado) | rua/poste (leste) | médio, travada | L1 "Ei, você parou a minha internet!" |
| P3 | técnico → vizinho | poste → portão (corte ENTRE as falas) | um para o outro, através da rua | médio, travada | L2 → L3 |
| P4 | técnico | poste (parado → subindo no fim) | casa, depois para cima (poste) | médio, travada | L4 → L5 |
| P5 | técnico + vizinho | poste → portão (caminhando, maior parte do clipe) | um para o outro; aperto no portão | aberto, travada | L6 → L7 (só na chegada) |

### 5.4 O que a v10 precisa corrigir (pendência registrada)

- **P3:** uma fala por parte (a linha do técnico sozinha numa parte,
  a do vizinho na seguinte) OU um still de referência em plano médio
  FECHADO do técnico (sem o portão no quadro) — o modelo falha
  sistematicamente nesta linha quando ela é dirigida a alguém fora de
  quadro (v8, v9 take 1 e take 2). O texto do prompt não impede; só o
  enquadramento impede.
- **P5:** a caminhada (descida + rua até o portão) precisa ocupar a
  maior parte do clipe, sem corte interno — ou a descida vai para a
  parte anterior e a caminhada ganha a parte inteira.

## 6. Integração com as outras skills

- **`long-form-video-continuity` (produção) — esta skill a alimenta.**
  A bíblia fornece os blocos verbatim que vão em todos os prompts; o
  quadro canônico é o plano aberto da geografia da bíblia; o
  encadeamento pelo último frame preserva a geografia de uma parte
  para a outra; a shot list daqui é a shot list de lá. O que fica na
  continuidade e NÃO se repete aqui: identidade dos personagens, elenco
  de vozes, encadeamento, montagem (dissolves, loudnorm, faststart) e
  o limite de 6 gerações.
- **`video-quality-analyzer` (verificação) — verifica o cenário contra
  a bíblia.** A análise confere, parte a parte: geografia (checklist
  de 5 itens — casa, portão, poste, van, rua — contra a bíblia, não
  contra a parte anterior); bloqueio (a caminhada durou o pedido? o
  técnico ficou parado na frente da casa? os dois apareceram juntos
  antes da hora?); câmera (pan para o ouvinte no meio da fala? corte
  interno em plano de ação? reverso com cenário diferente? horizonte
  torto?). Os defeitos de cenário da taxonomia dela (C1–C8, D4) são
  violações da bíblia — e cada violação encontrada vira linha na
  LISTA DE PREVENÇÃO, que alimenta a próxima bíblia.
- **A bíblia só cresce.** Novas regras de cenário ( vindas da análise
  ou do Anderson) entram na bíblia e nos prompts seguintes. A geografia
  — mapa, marcos, lados — só muda com a aprovação do Anderson.

## 7. O que aprendemos em campo (v1–v9) — causa de cada falha de cenário

| Versão | O que aconteceu | Causa | Lição codificada |
|---|---|---|---|
| v2 | Cenário mudando DENTRO das partes (outra casa azul, multidão, poste fino vira poste grosso de madeira, van escondida) | Push-in/giro de câmera inventando fundo novo | Sem bíblia, cada clipe inventa o lugar. Câmera travada no diálogo; mapa travado antes de gerar |
| v3 | Enquadramento inclinado (tilt-up na subida, P5 continua torto) | Câmera acompanhando a ação sem travar o horizonte | Poste vertical, portão nivelado — conferir no still do storyboard |
| v5 | P4 take 1 cortou para outra rua (técnico andando sem escada/poste/van) | Corte interno em plano de ação | Um único plano travado por ação; sem corte interno |
| v6 | P1 push-in; P4 reenquadra (close → médio → aberto); P3 beat 2 com casas rosa/amarelas em vez das azuis do cânone | Câmera respirando; reverso sem still aprovado | Um movimento por plano; aprovar o still do reverso antes de animar |
| v7 | P1/P2: voz fora de quadro puxa a segunda pessoa para o quadro; P5 take 1: vizinho DUPLICADO no portão; P5: caminhada de 1–2 s | Voz off visualiza quem fala; cânone de duas pessoas como referência; caminhada sem duração no prompt | Não passar cânone de duas pessoas em plano de uma pessoa só; punch-in como plano B; caminhada com duração em segundos no prompt |
| v8 | P1: técnico PARADO na frente da casa do cliente, escada já colocada, sorrindo para a câmera; A1 visual nas falas fora de quadro (boca do técnico aberta no grito do cliente; boca do vizinho aberta em "Não mexi em nada ainda") | Roteiro pedia ele parado na escada; voz off anima a boca de quem está em quadro | O vídeo começa com ele CAMINHANDO (direção do Anderson); preferir fala em quadro; ouvinte de costas/perfil sem a boca visível |
| v9 | P3: PAN para o ouvinte no meio da fala do técnico (FATAL); take 2 repetiu com corte duro e mudou a voz do vizinho; P5: corte interno pulou descida e caminhada, ângulo invertido | Texto do prompt não segura a câmera; caminhada + aperto + 2 falas em 10 s | NUNCA pan/corte para o ouvinte no meio da fala; uma fala por parte; caminhada ocupa a maior parte do clipe, sem corte interno; esquerda/direita nunca trocam |

## 8. Limites honestos (dizer antes de prometer)

- **O modelo desobedece o texto de câmera.** Na v9 P3 take 2, o
  prompt dizia "HARD CUT at 5.0 s" e "vizinho fora do quadro nos
  primeiros 5 s" — o modelo cortou para o vizinho em ~1,5–2 s mesmo
  assim. Texto é pedido; enquadramento é imposição: a correção
  confiável é estrutural (uma fala por parte; still fechado sem o
  ouvinte no quadro).
- **O modelo comprime caminhadas.** Pedir "ele caminha até o portão"
  rende 1–2 s (v7), ~4 s (v8) ou um corte que pula a caminhada (v9
  P5). Só funciona quando a caminhada é a ação do clipe, com duração
  em segundos no prompt — e mesmo assim a analisadora precisa medir a
  duração no vídeo pronto.
- **O modelo inventa texto de fundo** (telefones na van, cartazes do
  pilar, placas) mesmo com lista negativa — cosmético; só sai com
  inpainting ou nova geração. O número certo vai no cartão de
  fechamento, feito na edição.
- **O reverso pode mostrar outra rua.** Só se resolve aprovando o
  still do reverso no storyboard antes de animar.
- **Lip-sync com dois personagens é ~40%.** A bíblia trava o lugar,
  não a boca — a boca é da `long-form-video-continuity` e da
  analisadora.
- **A bíblia não trava voz.** Voz é elenco, da continuidade; timbre é
  verificação, da analisadora.

## As dez regras

1. Bíblia de cenário criada UMA VEZ, antes de qualquer geração, e
   aprovada pelo Anderson; geografia nunca regenerada sem ordem dele.
2. O vídeo é gerado EM CIMA do cenário: roteiro → bíblia → shot list
   → prompt. Nunca o contrário.
3. Mapa de cima antes de qualquer prompt: marcos fixos, lados fixos,
   caminho e linhas de visão desenhados.
4. Bloqueio escrito por parte (de → para, para onde olha, duração da
   caminhada); sem bloqueio, o modelo decide — e decide errado.
5. Câmera travada em todo plano de diálogo; um movimento por plano.
6. NUNCA pan ou corte para o ouvinte no meio de uma fala; o corte para
   o ouvinte cai ENTRE as falas — ou uma fala por parte.
7. A caminhada começa no meio do passo, ocupa a maior parte do clipe,
   sem fala durante, destino visível desde o início.
8. Voz fora de quadro só com o ouvinte de costas/perfil, sem a boca
   visível — de preferência, toda fala acontece em quadro.
9. Sem corte interno em plano de ação; esquerda e direita nunca trocam;
   o reverso mostra a mesma rua, com o still aprovado antes.
10. A analisadora verifica o cenário contra a bíblia — e cada violação
    vira linha na lista de prevenção da próxima versão.
