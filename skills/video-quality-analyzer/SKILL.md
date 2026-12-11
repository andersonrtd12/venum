# Analisador de qualidade de vídeo em partes (video-quality-analyzer)

## Quando usar

- Use SEMPRE que um vídeo em partes ficar pronto — por parte (antes de
  entrar no corte) e no vídeo final montado — **ANTES de mostrar ao
  Anderson**.
- Use também quando uma parte voltar da geração com suspeita de defeito:
  a analisadora diz se é FATAL, CONSERTÁVEL em edição ou COSMÉTICO — e o
  que fazer com cada um.
- NÃO use para decidir gosto (ritmo, enquadramento bonito, atuação boa):
  a analisadora julga defeito objetivo contra o roteiro aprovado e o
  quadro canônico, não estética.
- NÃO use no lugar do ouvido do Anderson: só ele confirma voz e fluidez
  assistindo/ouvindo.

## Fonte / origem

- Skill própria da MuMu, criada em 2026-12-11 a pedido do Anderson, para
  ser a camada de verificação de todo vídeo longo em partes.
- Prova de campo: vídeo "Você parou a minha internet" (Cyberfibra),
  5 partes de 10 s, versões v1–v7 em
  `workspace/cyberfibra-telecom/identidade/` (relatórios em `.v3build/`…
  `.v7build/`; a v2 não tem arquivo de relatório — os defeitos dela estão
  documentados no diagnóstico da v3). **Cada defeito da taxonomia abaixo
  aconteceu de verdade numa dessas versões — nada ali é teoria sem
  teste.**
- Trabalha EM CIMA da `long-form-video-continuity` (o método de
  produção): a continuidade gera, a analisadora verifica. A analisadora
  não gera vídeo e não muda prompt sozinha — ela produz o relatório de
  defeitos e a lista de prevenção que alimentam a próxima geração.
- Camadas que ela consolida (leia-as quando precisar do detalhe):
  `veo3-native-dialogue` (áudio nativo e seus limites),
  `character-continuity` (identidade e auditoria contra o cânone),
  `video-sequence-storyboard` (sequência e câmera),
  `dialogue-dubbing` (entra aqui como **defeito**: TTS por cima do áudio
  nativo é método proibido, não correção).

## Os três princípios

1. **A transcrição não diz quem falou — o frame e o timbre dizem.** A
   transcrição prova que a fala existe, uma vez, em ordem. Só o frame
   (com amostragem densa) prova que ela saiu na boca do personagem
   certo, e só o timbre (F0/MFCC) prova que a voz é do personagem certo
   — a voz pode estar certa e a boca errada, e são dois defeitos
   diferentes. Os três juntos são o portão de áudio; um sozinho não
   basta.
2. **Audite contra o cânone, não contra a parte anterior.** A parte
   anterior pode já ter derivado. O quadro canônico é a única referência
   que não se move.
3. **Defeito sem severidade não é diagnóstico.** Todo defeito encontrado
   vira uma linha com severidade e correção decidida — FATAL
   (regenerar), CONSERTÁVEL (editar) ou COSMÉTICO (anotar e entregar).
   Sem severidade, o relatório vira lista de achados que ninguém sabe o
   que fazer.

## 1. Taxonomia de defeitos (com severidade e correção)

Severidades:

- **FATAL** — o vídeo não pode ser entregue assim. Corrige-se
  REGENERANDO a parte (custa 1 geração do limite; a reserva existe para
  isso). Se não houver geração de sobra, reporta-se ao Anderson e a
  correção vira novo pedido.
- **CONSERTÁVEL EM EDIÇÃO** — corrige-se sem gastar geração:
  crop/punch-in, ajuste de dissolve, corte de silêncio, rotação,
  re-encode, re-desenho de texto queimado. Custa nitidez ou tempo de
  edição, nunca geração.
- **COSMÉTICO** — anota-se no relatório e entrega-se. Não justifica
  regenerar nem editar. Só o Anderson pode promover um cosmético a
  FATAL (ouvindo/assistindo).

### A. Áudio — a fala é o centro da cena

| Código | Defeito | Como detectar | Exemplo real (v1–v7) | Severidade | Correção |
|---|---|---|---|---|---|
| A1 | Voz trocada (fala na boca do personagem errado) | Transcrição + frame (amostragem densa) + timbre (F0/MFCC): a fala existe no tempo certo, mas a boca que se move é do outro personagem. O timbre separa os dois casos: voz certa + boca errada = A1 visual; voz errada = A1 de áudio | v4/v5 antes do método um-falante-por-plano (Anderson apontou a troca de falas); v8 — a voz do grito era do cliente (F0 274,7 Hz ≈ L5 271,6 Hz) e a BOCA que se movia era a do técnico | FATAL | Regenerar a parte com um falante por plano + câmera em quem fala |
| A2 | Narrador vazando | Transcrição mostra a frase duplicada ou uma voz extra; o áudio nativo vazou junto com o TTS | v2 — janelas de mute curtas/desalinhadas: P1 nativa 3,55–8,46 s; P2 nativa vazando 6,1–9,37 s; P4 nativa 6,51–8,37 s vazando inteira | FATAL | Regenerar o clipe com diálogo 100% nativo. Nunca tentar separar com Demucs (separa voz de música, não voz de voz) |
| A3 | Dublagem/TTS por cima do áudio nativo | Ouvir: a boca falou outra coisa, em outro ritmo; frases aceleradas (×1,5, ×1,4) para caber na janela da boca | v3 — Anderson rejeitou: atuação e boca não combinavam com a voz dublada | FATAL (de método) | O vídeo não é o método aprovado; regenerar com diálogo nativo. Dublagem é proibida como correção desde a v3 |
| A4 | Fala duplicada | A mesma frase aparece duas vezes na transcrição | v5 P4 take 1 — "Resolvido." duplicado (7,38–8,06 e 8,60–9,28) | FATAL | Regenerar a parte |
| A5 | Fala faltando ou cortada | Uma fala do roteiro não aparece na transcrição, ou aparece sem a última palavra / cortada no fim dos 10 s | v2 — o "em" de "Não mexi em nada ainda" sumiu na nativa | FATAL | Regenerar com a fala mais cedo no prompt ou frase mais curta |
| A6 | Fala completamente errada / inventada | A transcrição mostra outra frase no lugar da do roteiro | v6 P5 take 1 — "Bárbara, bárbara, bárbara!" em vez de "Bem-vindo à Cyberfibra!" | FATAL | Regenerar (é para isso que existe a reserva) |
| A7 | Ordem das falas trocada | As falas existem, mas fora da ordem do roteiro | — (nunca aconteceu, mas a transcrição com timecodes é o que pegaria) | FATAL | Regenerar a parte (a ordem nasce na geração; não se reordena áudio nativo sem quebrar o lip-sync) |
| A8 | Voz nativa variando entre clipes | O mesmo personagem soa levemente diferente de uma parte para outra | v4–v7 (documentado em todas as versões) | COSMÉTICO | É o preço do áudio nativo; soa natural porque a voz muda com a atuação. Só vira FATAL se o timbre mudar tanto que pareça outra pessoa (aí é A1) |
| A9 | Rabo mudo / janelas de silêncio | Trechos sem som no fim da parte ou entre falas que deveriam ter ambiente; pausas longas demais entre frases do mesmo personagem | v5 P2 — pausas longas entre 3 frases (3,5–9,2 s); vídeo "testes antes do suporte" com rabos mudos de ~3,9 s e ~2,9 s | CONSERTÁVEL EM EDIÇÃO | Cortar o silêncio / colar cama de ambiente contínua. Se 3 frases num clipe causaram as pausas, a prevenção é no roteiro (máx. 2 frases por clipe) |
| A10 | Fala enrolada / pronúncia incompreensível | A transcrição não reconhece a frase do roteiro (o modelo enrolou as palavras) | v1 P1 — "Ei, separou a minha internet" | FATAL | Regenerar. Cuidado com o falso positivo (ver §2, passo 9): "separou" pode ser só o ouvido do Whisper `small` numa pronúncia rápida — reconferir com o modelo `base` antes de condenar |

### B. Imagem — personagem

| Código | Defeito | Como detectar | Exemplo real (v1–v7) | Severidade | Correção |
|---|---|---|---|---|---|
| B1 | Personagem trocado (rosto/roupa mudando no meio do vídeo) | Frames de cada parte contra o cânone, lado a lado | v5 — queixa do Anderson ("o técnico muda de pessoa", "o senhorzinho do final é outra pessoa") gerou a v6; v1 P4 — vizinho de camisa azul (segundo técnico) | FATAL | Regenerar a parte com o cânone + blocos verbatim |
| B2 | Personagem duplicado no mesmo quadro | Contar as pessoas no frame | v7 P5 take 1 — dois vizinhos idênticos de camisa cinza no portão; v4 P5 take 1 — técnico com cartão + os dois com celular | FATAL | Regenerar a parte (a reserva existe para isso). Nunca tentar apagar um dos dois em edição |
| B3 | Intrusão da segunda pessoa no quadro | Varredura quadro a quadro dos primeiros segundos de cada parte | v7 P1/P2 — a voz fora de quadro faz o modelo visualizar quem fala; o cânone de duas pessoas como referência reforça | FATAL no original; CONSERTÁVEL EM EDIÇÃO quando o áudio está certo | Punch-in 9:16 recortando para o lado do personagem certo (v7: P1 `crop=400:711:304:250`, P2 `crop=340:604:0:250`, upscale ~2,7×). Custo: a parte fica levemente mais suave. Se a intrusão cobrir o personagem principal, volta a ser FATAL |
| B4 | Ação no personagem errado | A ação do roteiro acontece, mas quem faz é o outro personagem | v1 P5 — o TÉCNICO navegando no celular em vez do vizinho | FATAL | Regenerar a parte |
| B5 | Objeto duplicado / objeto que some e reaparece | Em cada parte: o que cada personagem segura, em qual mão, e quando solta? | v4 P5 take 2 — cartão duplicado por ~2 s no início (resolveu sozinho no aperto); v2/v3 — cartão branco na mão do técnico no aperto, entregue ao vizinho na P4 | FATAL se o objeto ficar o clipe inteiro; COSMÉTICO se sumir sozinho em ~2 s | Regenerar com mãos/objetos declarados ("his hands are completely empty... he holds NOTHING, no card, no phone") |
| B6 | Personagem olhando para a câmera | Frame no meio da fala: o olhar está na câmera em vez de no outro personagem? | v4 P3 — vizinho olha para a câmera por ~1 s ao dizer "Mas minha internet parou!" | COSMÉTICO | Anotar |
| B7 | Roupa ou posição de tela trocada entre partes | Contact-sheet das partes contra o cânone | — (nunca aconteceu com roupa; posição de tela varia levemente em v5 J3 e v7 J4) | FATAL se for roupa; COSMÉTICO se for só posição de tela pequena (o dissolve amortece) | Regenerar (roupa) ou anotar (posição) |

### C. Cena e câmera

| Código | Defeito | Como detectar | Exemplo real (v1–v7) | Severidade | Correção |
|---|---|---|---|---|---|
| C1 | Cenário mudando dentro da parte | Checklist de 5 itens (casa, portão, poste, van, rua) no início, meio e fim de cada parte | v2 — P1 outra casa azul com janelas verdes e palmeiras; P3 multidão (mulher de rosa, crianças, homem sem camisa); P4 poste fino cinza vira poste grosso de madeira, van escondida | FATAL | Regenerar com câmera travada. Causa raiz: push-in/giro de câmera |
| C2 | Corte interno em plano de ação → outra rua | O plano corta no meio da ação e o personagem aparece em outro lugar | v5 P4 take 1 — técnico andando numa rua diferente, sem escada/poste/van | FATAL | Regenerar com um único plano travado, sem corte interno |
| C3 | Câmera desobedecendo (push-in, reenquadramento, tilt, deriva) | Comparar o enquadramento no início e no fim do clipe | v6 P1 push-in (aberto → médio-fechado), P4 reenquadra (close → médio → aberto); v7 P3 push-in leve, P4 tilt acompanhando a subida | COSMÉTICO quando lugar e pessoas não mudam (o enquadramento só "respira"); vira CONSERTÁVEL se quebrar a junta (dissolve de 0,2 s amortece); vira FATAL se redesenhar o cenário (aí é C1) | Anotar, ou regenerar se virar C1 |
| C4 | Cena torta (horizonte/enquadramento inclinado) | Linha do horizonte / poste / portão tortos no frame | v3 P4 tilt-up na subida, P5 continua no enquadramento inclinado | CONSERTÁVEL EM EDIÇÃO | Rotação/crop na edição (custa borda). COSMÉTICO se a inclinação for leve e o lugar for o mesmo |
| C5 | Ângulo reverso expõe cenário diferente | O contraplano mostra um fundo que não é o do cânone | v6 P3 beat 2 — casas rosa/amarelas em vez das azuis do cânone; v3 P2 close-up com outra vista da rua (árvores, casas coloridas, carros) | COSMÉTICO se for a mesma rua de outro ângulo; FATAL se parecer outro lugar | Prevenção: gerar o still do reverso no storyboard e aprovar antes de animar |
| C6 | Junta visível / salto de câmera entre partes | Frames antes/depois de cada dissolve de 0,2 s | v5 J3 — pequeno salto de câmera (reenquadramento no início da P4); v7 J4 — reenquadramento P4→P5 | COSMÉTICO (o dissolve amortece; lê-se como pequeno salto, não troca de cenário) | CONSERTÁVEL se o salto for grande: re-cortar o dissolve ou trocar o still de início |
| C7 | Pedestres e fundo variando | Pessoas passando ao fundo mudam de uma parte para outra | v4–v7 (documentado em todas as versões) | COSMÉTICO | Vida de rua natural; não são personagens da cena |
| C8 | Texto falso inventado (telefones na van, placas) | Zoom nos textos pequenos da van/poste/casa | v2–v7 — persiste mesmo com lista negativa ("5999" visível em close na v7 P4/P5) | COSMÉTICO | Só sai com inpainting ou nova geração; em close não é legível como número real. O número certo está no cartão de fechamento. Nunca pedir texto na geração (texto e logo só na edição) |

### D. Montagem

| Código | Defeito | Como detectar | Exemplo real (v1–v7) | Severidade | Correção |
|---|---|---|---|---|---|
| D1 | Junta quebrada por xfade curto | Duração do vídeo final diferente do esperado | v3 — primeira montagem saiu com só 10 s de vídeo (xfade de 0,04 s, 1 frame, quebrou o encadeamento) | CONSERTÁVEL EM EDIÇÃO | Refazer com dissolves de 0,2 s em todas as juntas. Regra: nunca xfade de 0,04 s |
| D2 | Texto queimado ilegível | Ler o título na tela no tempo em que aparece | v7 P1 — título conferido e legível (0,5–5,5 s); quando não estiver, é defeito | CONSERTÁVEL EM EDIÇÃO | Refazer o drawtext na edição |
| D3 | Logo errado no fechamento | O logo do cartão final não é o logo exato, ou o telefone está errado | — (nunca aconteceu; o fechamento foi conferido em todas as versões: logo exato + "(81) 4042-2008") | FATAL de montagem | Refazer o cartão com o logo exato colado (nunca gerado) |
| D4 | Ação pedida que quase não aparece | A cena cumpre o roteiro no papel, mas a ação principal dura 1–2 s | v7 P5 — caminhada curta: o técnico já chega ao portão por volta de 1–2 s; as falas vêm depois do aperto, não durante a chegada | COSMÉTICO | A cena funciona; a prevenção é no roteiro da próxima versão (pedir a caminhada com mais tempo, ou aceitar) |
| D5 | Cama de ambiente sumindo e voltando | O fundo sonoro some entre as falas ou entre as partes | — (nunca aconteceu porque a cama contínua é regra da montagem desde a v3) | CONSERTÁVEL EM EDIÇÃO | Cama contínua em loop baixo sob o vídeo todo |

### E. Formato (checar antes de qualquer outra análise)

| Código | Defeito | Como detectar | Severidade | Correção |
|---|---|---|---|---|
| E1 | Resolução / proporção errada (não é 1080×1920 vertical 9:16) | `ffprobe` | FATAL de montagem | Re-escalar na edição (se a fonte for 720×1280, escalar; se for outra proporção, recortar) |
| E2 | Codec / pixel format errado (não é H.264 yuv420p — o Meta recusa) | `ffprobe` | CONSERTÁVEL EM EDIÇÃO | Re-encode |
| E3 | Sem faststart (moov não está no início do arquivo — o Meta recusa o upload) | `ffprobe` (moov antes de mdat; moov nos primeiros 4 KB) | CONSERTÁVEL EM EDIÇÃO | Re-encode com faststart |
| E4 | Loudness fora do alvo (não está perto de −14 LUFS / pico acima de −1 dBTP) | loudnorm measure (2-pass) | CONSERTÁVEL EM EDIÇÃO | Loudnorm em duas passadas |
| E5 | Áudio fora de 48 kHz / mono (não é AAC 48 kHz estéreo) | `ffprobe` | CONSERTÁVEL EM EDIÇÃO | Re-encode AAC 48 kHz estéreo |

## 2. Método de análise (passo a passo)

**Passo 0 — Reunir o material.** Roteiro aprovado (falas exatas, ordem,
falante, parte), quadro cânone, stills de início de cada parte, vídeo
final montado + partes brutas. Sem o roteiro e o cânone na mão, não há
análise — há palpite.

**Passo 1 — Formato primeiro.** `ffprobe` + loudnorm measure: resolução,
codec, pix_fmt, áudio (48 kHz estéreo), faststart (moov antes de mdat),
LUFS/TP. Se o formato estiver errado, anote E1–E5 e corrija na edição
antes de analisar o resto — não faz sentido auditar imagem de um arquivo
que vai ser re-encodado.

**Passo 2 — Transcrição do áudio final com timecodes.** faster-whisper,
modelo `small`, pt, no áudio do vídeo final montado. Monte a tabela
esperado × encontrado, fala a fala: texto, tempo, parte. Marque: cada
fala aparece exatamente 1 vez? Em ordem? Completa? Alguma voz extra?
Alguma frase que não está no roteiro?

**Passo 3 — Falante no frame (amostragem densa da boca).** Para cada
fala, NÃO use um único frame no meio do timecode: a boca abre e fecha ao
longo da fala, e um frame só pode pegar um instante de boca fechada
entre duas sílabas e absolver (ou condenar) errado — foi assim que a
análise da v8 afirmou "boca fechada (t=7,5 s)" quando a boca estava
articulando em 7,1 / 7,7 / 8,3 s. Amostre a boca em NO MÍNIMO 3 frames
por fala (início, meio e fim das palavras, a cada ~0,3 s), sempre DENTRO
dos word timestamps da transcrição, com crop de rosto ampliado. A boca
do falante tem que estar se movendo em pelo menos um dos frames
amostrados, e a boca do ouvinte tem que estar FECHADA em TODOS os
frames amostrados — um frame só não prova nada. **Nunca valide "boca
fechada ouvindo" com um instante sem fala tocando:** confira o timecode
do frame contra a transcrição antes de julgar — o frame t=13 s do final
da v8 caía num intervalo de silêncio entre duas falas e a prova era
vazia. **Desconfie por padrão de fala fora de quadro:** o modelo anima
a boca de quem está em quadro conforme o áudio, mesmo com a ordem de
boca fechada no prompt — o texto do prompt não é prova, só o frame é.
Voz off é o gatilho nº 1 de A1 visual: toda fala off exige esta
checagem densa. Na geração, prefira reestruturar para cada fala
acontecer em quadro com o falante visível; se a voz off for inevitável,
declare "lips pressed together, mouth completely still, no lip movement
at all" e, quando possível, enquadre o ouvinte de costas ou de perfil
sem a boca visível.

**Passo 4 — Timbre: a voz é do personagem certo?** A transcrição não
diz quem falou e o frame não diz de quem é a voz — sem timbre, não há
como saber se a voz é do personagem certo. Para cada fala, meça o pitch
mediano (F0) e os MFCC (cosseno c1–c12) do trecho da fala e compare com
as outras falas do mesmo personagem e com as falas do outro personagem:
falas do mesmo personagem se agrupam (F0 próximo e MFCC alto entre si);
a fala de um personagem fica longe das falas do outro (F0 distante e
MFCC baixo). Regra: se o F0 mediano da fala suspeita está perto do F0
das falas certas de um personagem e longe do outro, a voz é daquele
personagem — mesmo que a boca em quadro seja do outro (aí o defeito é
A1 visual, não de áudio). Exemplo real (v8): o grito tinha F0 274,7 Hz
≈ 271,6 Hz da fala certa do cliente (MFCC 0,886 com ela) e longe de
todas as falas do técnico (146–201 Hz) — a voz era do cliente; a boca
que se movia era a do técnico. Sem o timbre, a correção tentaria
consertar a voz errada.

**Passo 5 — Frames nas juntas e no meio das partes.** Extraia
antes/depois de cada dissolve de 0,2 s e um frame no meio de cada parte;
compare contra o quadro cânone (nunca contra a parte anterior) com o
checklist de 5 itens de cenário (casa, portão, poste, van, rua) + rosto +
roupa + posição de tela. A cada 5 partes, contact-sheet de todos os
stills de início contra o cânone: a deriva lenta é invisível parte a
parte e óbvia no agregado.

**Passo 6 — Varredura de mãos e textos.** Em cada parte: o que cada
personagem segura, em qual mão, e quando solta? Algum texto inventado na
van/poste/casa? Título queimado legível? Logo exato + telefone certo no
fechamento?

**Passo 7 — Ritmo e silêncios.** Meça os silêncios no fim de cada parte
(rabo mudo) e entre as falas; pausas longas entre frases do mesmo
personagem; fala cortada no fim dos 10 s.

**Passo 8 — Monte o relatório de defeitos (modelo abaixo) e dê o
veredito.**

**Passo 9 — Regra do falso positivo (antes de condenar).** Se a
transcrição ouvir algo estranho ("separou" em vez de "parou", "post" em
vez de "poste", "não mexe" em vez de "não mexi"), reconfira o trecho
isolado com o modelo `base` antes de condenar. O Whisper `small` erra
pronúncia rápida/colada; o `base` acerta (v5 P1: `small` ouve "separou",
`base` ouve "parou" corretamente). **Elisão coloquial não é defeito:**
"poste" soando "post", "não mexi" saindo "não mexe", "a gente" colado —
sentido intacto, não justifica regenerar.

### Modelo de relatório de defeitos

```
# Análise — <vídeo> vN — <data>
Veredito: APROVADO / APROVADO COM RESSALVAS / REPROVADO
Formato: <resolução, codec, áudio, faststart, LUFS> — OK / <defeitos E1–E5>
Áudio: <tabela esperado × encontrado com timecodes>
| # | Defeito | Onde / quando | Severidade | Correção | Custo |
| 1 | <código + nome> | P3, 20–25 s | FATAL | Regenerar P3 ... | 1 geração |
| 2 | <código + nome> | P1, 0–3 s | CONSERTÁVEL | Punch-in ... | 0 gerações |
| 3 | <código + nome> | ... | COSMÉTICO | Anotar | — |
Prevenção gerada: <linhas que entram na LISTA DE PREVENÇÃO>
```

### Decisão

- **APROVADO** — zero FATAL, zero CONSERTÁVEL pendente. Vai para o
  Anderson.
- **APROVADO COM RESSALVAS** — só COSMÉTICOS. Vai para o Anderson com a
  lista de ressalvas anotada no relatório.
- **REPROVADO** — qualquer FATAL. Não vai para o Anderson. A parte volta
  para geração (reserva) ou o defeito é consertado em edição e o vídeo é
  **re-analisado**. Se não houver geração de sobra, reporta-se ao
  Anderson: qual parte falhou, por quê, e que a correção é um novo pedido.

## 3. O laço de prevenção (o ponto central)

A análise do vídeo pronto alimenta a correção **antes** do próximo vídeo
ser gerado. O defeito encontrado hoje vira a restrição do prompt de
amanhã.

- Todo defeito FATAL ou CONSERTÁVEL encontrado vira uma linha na
  **LISTA DE PREVENÇÃO** da produção. A lista vive em
  `<pasta da produção>/LISTA-PREVENCAO.md` (para a Cyberfibra:
  `workspace/cyberfibra-telecom/identidade/LISTA-PREVENCAO.md`) e **só
  cresce**: nada sai dela sem o Anderson pedir.
- Antes da próxima geração, a lista é colada em dois lugares: (1) nos
  prompts, como restrições negativas e ordens positivas; (2) na folha de
  revisão do storyboard, como checklist.
- A lista da versão anterior é a base da próxima: a análise da vN
  alimenta os prompts da vN+1. É assim que o vídeo melhora sem gastar
  geração com o mesmo erro duas vezes.

### Como transformar defeito em prevenção (exemplos reais)

- "Vizinho duplicado no portão" (v7 P5, B2) → prompt: "exactly ONE
  neighbour in the frame. Only one older man. No duplicate person." +
  revisão: contar as pessoas no frame antes de aprovar o still.
- "Intrusão por voz fora de quadro" (v7 P1/P2, B3) → não passar o
  cânone de duas pessoas como referência em plano de uma pessoa só; usar
  só o still de início + blocos em texto; e manter o punch-in como plano
  B documentado (ele salva o áudio certo).
- "Cartão duplicado" (v4 P5, B5) → prompt: "his hands are completely
  empty... he holds NOTHING, no card, no phone" + revisão: o que cada
  mão segura?
- "Corte interno → outra rua" (v5 P4, C2) → prompt: um único plano
  travado, sem corte interno; revisão: o plano tem um corte no meio?
- "Fala inventada" (v6 P5 "Bárbara!", A6) → não há prevenção de texto
  que garanta a fala; a prevenção é de processo: a reserva de 1 geração
  existe para isso, e a análise por parte pega o erro antes da montagem.
- "Telefone falso na van" (v2–v7, C8) → lista negativa ("no phone
  numbers, no small text on van") + aceitar como cosmético: o modelo
  inventa mesmo com a proibição; só sai com inpainting ou nova geração.
- "Narrador vazando" (v2, A2) → a prevenção é o método inteiro: diálogo
  100% nativo, zero TTS no mesmo vídeo, zero linha de narração no
  roteiro.

### Template da lista de prevenção

```
# LISTA DE PREVENÇÃO — <produção>
Atualizada após a análise da vN (<data>). Colar nos prompts da próxima geração.
## Restrições negativas (colar na lista negativa de todos os prompts)
- ...
## Ordens positivas (colar no prompt, por plano)
- ...
## Checklist da folha de revisão (conferir still a still, antes de gerar vídeo)
- [ ] ...
## Plano B em edição (quando o defeito aparecer e o áudio estiver certo)
- ...
```

### Lista de prevenção inicial (o que a v1–v7 já ensinou — base pronta)

```
## Restrições negativas
- different person, altered face shape, changed uniform, different house,
  different gate, different pole, different van, different street,
  text on van, phone number on van, duplicate person, two identical men,
  second person in frame, narrator voice, voiceover
## Ordens positivas
- exactly ONE neighbour in the frame when the shot is the neighbour alone;
  exactly ONE technician in the frame when the shot is the technician alone
- the character who is NOT speaking keeps his mouth closed and only listens
- his hands are completely empty unless the script says otherwise
- one locked-off shot from start to end of the action, no internal cut
- no dialogue, no narration, ambient sound only (em clipes sem fala)
## Checklist da folha de revisão
- [ ] Contar as pessoas no frame: é o número certo?
- [ ] O que cada mão segura? (nada, salvo o roteiro)
- [ ] Casa, portão, poste, van e rua idênticos ao cânone?
- [ ] A câmera fez só o movimento declarado?
- [ ] Algum texto novo na van, no poste ou na casa?
## Plano B em edição
- Intrusão com áudio certo → punch-in 9:16 para o lado do personagem certo
  (custo: parte levemente mais suave, upscale ~2,7×)
- Junta quebrada por xfade curto → refazer com dissolves de 0,2 s
- Rabo mudo → cortar o silêncio / colar cama de ambiente contínua
- Cena torta leve → rotação/crop na edição
```

## 4. O portão (gate)

- **Nenhum vídeo é entregue ao Anderson sem o veredito da
  analisadora.** O relatório de defeitos é obrigatório antes de mostrar
  o vídeo a ele.
- O relatório vai em `.vNbuild/ANALISE-VN.md` (e o resumo entra no
  `RELATORIO-VN.md` da versão).
- Só o Anderson confirma voz e fluidez ouvindo/assistindo — a
  analisadora prova defeito objetivo, não gosto. Se ele disser que está
  bom, está bom, mesmo com cosméticos anotados.
- Nunca poste sem a aprovação dele do vídeo final e da legenda exata.

## 5. Caixa de ferramentas do conserto em edição (sem gastar geração)

| Conserto | Quando usar | Custo |
|---|---|---|
| Punch-in 9:16 (crop + upscale) | Intrusão da segunda pessoa no quadro, com o áudio certo (B3) | Parte levemente mais suave (upscale ~2,7×) |
| Dissolve de 0,2 s | Junta visível / salto pequeno de câmera (C6) | Nenhum (é o padrão da montagem) |
| Corte de silêncio / cama de ambiente | Rabo mudo, janelas de silêncio (A9, D5) | Nenhum |
| Rotação/crop | Cena torta leve (C4) | Perde borda do quadro |
| Re-encode / loudnorm 2-pass | Formato fora do alvo (E2–E5) | Tempo de render |
| Re-desenho de texto queimado | Título ilegível (D2) | Nenhum |

**Regra:** consertar em edição só vale se o áudio estiver certo e o
defeito for local. Se a identidade colapsou (B1, B2) ou a fala está errada
(A1, A2, A6), regenerar — restaurar um rosto errado dá um rosto errado
mais limpo.

## 6. O que aprendemos em campo (v1–v7) — o histórico que alimenta a taxonomia

| Versão | Defeito que a análise pegou | Causa | O que virou prevenção |
|---|---|---|---|
| v1 | Fala enrolada ("separou"); vizinho de camisa azul; TÉCNICO navegando no celular | Modelo gera fala e roupa sem âncora forte | Regenerar o clipe com o defeito; nunca aceitar personagem trocado ou ação no personagem errado |
| v2 | Narrador vazando junto com o TTS; cenário mudando DENTRO das partes; "em" sumido; cartão branco reaparecendo | Janelas de mute curtas/desalinhadas; push-in/giro de câmera inventando fundo | Nunca misturar áudio nativo com TTS. Câmera travada no diálogo. Mutar 100% ou não dublar |
| v3 | Lip-sync aproximado (2 frases aceleradas ×1,5 e ×1,4); xfade de 0,04 s quebrou a montagem (só 10 s de vídeo) | Dublagem resolve o áudio e quebra a atuação; xfade de 1 frame | Anderson rejeitou a dublagem: diálogo é nativo ou não é. Nunca xfade de 0,04 s |
| v4 | "poste" soa "post"; push-in na P1; cartão duplicado ~2 s na P5; vizinho olha para a câmera | Câmera não 100% travada; objetos nas mãos duplicados | Declarar mãos vazias explicitamente. Guardar a reserva para a parte com mais ações de mãos |
| v5 | P4 take 1 cortou para outra rua + "Resolvido." duplicado; P2 com pausas longas (3 frases); "separou" no ouvido do Whisper small | Corte interno em plano de ação; 3 frases num clipe; transcrição errando pronúncia rápida | Sem corte interno em plano de ação. Máximo 2 frases por clipe. Reconferir transcrição duvidosa com o modelo base |
| v6 | P5 take 1: "Bárbara!" em vez de "Bem-vindo à Cyberfibra!"; P3 beat 2 com casas rosa/amarelas; "não mexe" em vez de "não mexi" | O modelo pode errar a fala inteira mesmo com o prompt certo; reverso expõe cenário diferente | A reserva existe para a pior falha. Gerar o still do reverso no storyboard antes de animar |
| v7 | Intrusão da segunda pessoa em P1/P2 (voz off); vizinho DUPLICADO na P5 take 1; caminhada curta na P5 | Voz fora de quadro faz o modelo visualizar quem fala; cânone de duas pessoas como referência | Não passar cânone de duas pessoas em plano de uma pessoa só. Punch-in como plano B. Contar pessoas no frame na revisão |

## 7. Limites honestos (dizer antes de prometer)

- **Lip-sync com dois personagens é ~40%** (fonte: google-flow). A
  analisadora marca desalinhamento visível como cosmético, não como
  FATAL, salvo se a boca falar outra frase.
- **A analisadora não separa narrador de personagem, não recupera
  identidade colapsada e não conserta áudio nativo ruim com TTS** — ela
  só diz o que está errado e o que fazer.
- **A transcrição pode errar (falso positivo)** — reconferir com o
  modelo base antes de condenar.
- **Um defeito que só aparece em tela grande** (punch-in suave, por
  exemplo) é cosmético em tela de celular — o Anderson assiste no
  celular; anote onde ele vai ver.
- **Texto pequeno inventado persiste** mesmo com lista negativa — só sai
  com retoque/inpainting ou nova geração.

## As dez regras

1. Analise antes de mostrar: nenhum vídeo chega ao Anderson sem veredito.
2. Transcrição + frame: um sozinho não prova nada.
3. Audite contra o cânone, não contra a parte anterior.
4. Todo defeito tem severidade e correção decidida — sem severidade, não é diagnóstico.
5. FATAL = regenerar; CONSERTÁVEL = editar sem gastar geração; COSMÉTICO = anotar e entregar.
6. Todo FATAL e CONSERTÁVEL vira linha na lista de prevenção da próxima geração.
7. A lista de prevenção só cresce; nada sai sem o Anderson pedir.
8. Falso positivo de transcrição se reconfere com o modelo base antes de condenar.
9. Elisão coloquial ("post", "não mexe") não é defeito.
10. A analisadora não substitui o ouvido do Anderson — ele é o veredito final.
