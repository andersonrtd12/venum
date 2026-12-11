# Vídeo longo contínuo em partes (long-form-video-continuity)

## Quando usar

- Use SEMPRE que um vídeo for longo demais para um único clipe (~10 s por
  geração) e precisar parecer **uma cena só, fluida, sem cortes visíveis**:
  mesmos personagens, mesmas roupas, mesmo cenário, mesmas vozes do início
  ao fim.
- Use ANTES de gerar o primeiro clipe. **Continuidade é fluxo de trabalho,
  não conserto.** Quem tenta consertar continuidade depois do vídeo pronto
  gasta as gerações de reserva e entrega um remendo.
- Vale para Cyberfibra, Jota e qualquer série em partes (anúncio, filme,
  série, tutorial dramatizado).
- NÃO use para vídeo de um clipe só (não há costura para derivar) nem para
  montagem de clipes independentes (cada clipe pode ter sua própria cena).

## Fonte / origem

- Skill própria da MuMu, criada em 2026-12-11 a pedido do Anderson, para
  ser o método fixo de todo vídeo longo em partes.
- Consolida quatro skills carregadas antes (leia-as quando precisar do
  detalhe de cada camada; esta skill é a camada que as amarra):
  - `character-continuity` (Nagacash, CC-BY-4.0) — identidade: quadro
    canônico, blocos verbatim, auditoria contra o cânone.
  - `video-sequence-storyboard` (creators-studio, ai-cinematographer,
    venice-video-model-routing, higgsfield) — sequência: storyboard,
    referência de cenário separada, árvore de modos, câmera.
  - `dialogue-dubbing` (gemini-tts, elevenlabs, Aladdin, voice-isolate,
    higgsfield) — áudio: roteiro FALA/NARRAÇÃO/AMBIENTE, elenco de vozes.
    **Nesta skill ela entra como caminho PROIBIDO como correção** (ver §8).
  - `veo3-native-dialogue` (veo3/Sebfranklin, google-flow,
    serial-story-reels, gemini-vibecut) — diálogo nativo: a voz nasce com
    a cena.
- Prova de campo: vídeo "Você parou a minha internet" (Cyberfibra),
  5 partes de 10 s, versões v1–v5 em
  `workspace/cyberfibra-telecom/identidade/` (relatórios em `.v2build/`,
  `.v3build/`, `.v4build/`, `.v5build/`). As lições da §8 são desse
  histórico — nada ali é teoria sem teste.

## Os dois princípios

1. **Invariância vence fidelidade.** Um rosto levemente imperfeito que
   nunca muda passa. Um rosto melhor que muda entre tomadas não passa.
   Escale algo que dá para segurar.
2. **A voz nasce com a cena.** O modelo gera imagem e áudio num único
   passe: a boca se move porque a voz está sendo gerada. Qualquer voz
   colocada depois — por melhor que seja — é uma voz sobre uma boca que
   falou outra coisa, em outro ritmo. Por isso, quando o diálogo é o
   centro da cena, a correção de áudio ruim é **REGENERAR o clipe, nunca
   dublar por cima**.

## O pipeline em 6 estágios

```
roteiro + shot list → escala (cânone + blocos + vozes) → storyboard (stills)
→ geração (5 partes + 1 reserva) → costura → verificação
```

A ordem segue o gradiente de custo: cada estágio é mais caro que o
anterior, então o portão de aprovação fica no último momento barato.
Nenhum vídeo é gerado sem o roteiro aprovado.

## 1. Roteiro e shot list (antes de qualquer geração)

- Quebre o roteiro em partes de ~10 s. **Uma ação principal por parte.
  No máximo 2 frases de diálogo por parte** — 3 frases num clipe de 10 s
  saem cortadas, aceleradas ou com pausas longas demais (v5, P2).
- Marque cada linha do roteiro como `FALA` ou `AMBIENTE`. **Zero
  `NARRAÇÃO`.** Sem linha de narração no roteiro, não existe voz de
  narrador para vazar.
- Monte a shot list por parte: número, duração, câmera, assunto, ação,
  cenário, áudio, âncoras de consistência.
- **Anderson aprova o roteiro e a folha de revisão antes de qualquer
  vídeo.** Se qualquer still for regenerado depois da aprovação, a
  revisão expira e precisa ser refeita.

## 2. Escala — travar antes de filmar

Produza estes recursos por personagem, todos antes de existir um único
clipe:

### O quadro canônico (canon frame)
- Uma imagem mestra aprovada. Aprovada, **nunca é regenerada**. Todo o
  resto desce dela.
- Para cena com dois personagens e um lugar fixo, o quadro canônico é o
  **plano aberto da locação com os dois personagens** (o "canon still"
  do set) — ele trava personagens E cenário juntos.
- De frente, expressão neutra, boca fechada, olhos para a câmera; luz
  suave e neutra (luz dramática grava sombra na identidade e contamina
  os próximos clipes); fundo limpo; cabeça e ombros com respiro.
- Julgue por **característica distintiva, não beleza**: rosto com um
  traço específico segura melhor que um rosto médio bonito, que regride
  para o rosto médio do modelo.

### O bloco de identidade travado (verbatim)
- Escreva uma vez por personagem e cole **verbatim, sem mudar uma
  palavra**, em todos os prompts da produção. Termine declarando o que é
  travado e o que é livre.
- Exemplo (o bloco real da produção Cyberfibra):
  ```
  IDENTITY — TÉCNICO
  Age: ~30. Build: medium, ~175cm. Face: round, brown skin, short curly
        dark hair, thick eyebrows, friendly smile. Skin: brown, natural texture.
  WARDROBE (locked): bright blue short-sleeve work shirt with small
        "Cyberfibra" logo on the chest, dark navy work pants, black work
        boots, black tool belt with pliers and screwdrivers.
  LOCKED: face structure, hair, skin tone, wardrobe, logo placement.
  FREE: expression, pose, head angle.
  ```

### O bloco de cena travado (verbatim)
- Mesma estrutura em todas as partes — só os valores variam:
  ```
  SCENE — residential street, same day, bright daylight
  Light: bright midday sun, clear sky, warm daylight, soft shadows.
  Location: same narrow residential street; red-brick pillar covered in
        posters; green metal gate; wooden utility pole with black cables
        and a white box; red extension ladder leaning on the pole; blue van
        with "Cyberfibra" in white and orange, no phone numbers, no small text.
  Palette: vivid blue, warm skin tones, green gate, red ladder.
  ```
- **Referência de cenário separada da de personagem:** além do canon
  still, um `scene still` (o set vazio ou com os personagens parados)
  vai como imagem de referência em todos os clipes, com o papel
  declarado no prompt ("use image 2 as the environment lock").

### O elenco de vozes (travar antes da produção)
- Um registro voz-por-personagem, igual ao bloco de identidade visual:
  ```
  ELENCO DE VOZES — vídeo Cyberfibra (vizinho x técnico)
  TÉCNICO:  voz masculina, ~30 anos, calma, paciente, grave,
            sotaque nordestino leve. NUNCA usa a voz do vizinho.
  VIZINHO:  voz masculina, ~50 anos, rouca, impaciente, reclamão,
            sotaque nordestino. NUNCA usa a voz do técnico.
  NARRADOR: NÃO EXISTE nesta produção. Nenhuma linha, nenhuma voz.
  ```
- Um personagem = uma voz, em todos os clipes, sem exceção. A voz é
  identidade: se a voz derivar, regenere a fala, não troque a voz.

### Lista negativa (somar em todos os prompts)
```
different person, altered face shape, age change, changed eye colour,
changed nose or jaw, generic face, beauty filter, plastic skin, waxy skin,
extra fingers, deformed hands, morphing, warping,
different house, different gate, different pole, different van,
different street, changed background, new building, moved van,
changed uniform, changed logo, text on van, phone number on van,
different lighting, different time of day
```

### Ordem de montagem do prompt
Identidade → cena → ação → lista negativa. A câmera vem primeiro no
texto do prompt (o modelo pesa muito os primeiros tokens).

## 3. Storyboard — a cadeia de stills

- Para cada parte, gere o par de stills início/fim. **O still de fim da
  parte N é o still de início da parte N+1** — desenhe a cadeia inteira
  antes de animar qualquer coisa.
- Gere os stills a partir do quadro canônico + do `scene still`, nunca
  do zero: o still é uma edição/variação do cânone, não uma nova invenção.
- Um ângulo por imagem de referência. Nunca junte ângulos numa folha
  composta.
- O still de fim mostra a POSE e a POSIÇÃO finais dos personagens (para
  onde olham, onde estão parados), não só o cenário.
- Se um still de fim sair com o cenário trocado, regenere SÓ ele (e o
  início da parte seguinte, que é o mesmo still) — o resto da cadeia
  não mexe.

## 4. O prompt padrão (template — copiar e preencher)

Todo prompt segue a fórmula de cinco partes, nesta ordem fixa:

```
[Cinematografia] + [Assunto] + [Ação] + [Contexto] + [Estilo e Áudio]
```

Template literal (diálogo em português brasileiro; resto do prompt em
inglês):

```
Locked-off wide shot, 24fps.
[IDENTITY — PERSONAGEM 1 verbatim]
[IDENTITY — PERSONAGEM 2 verbatim]
[SCENE verbatim]
Use reference image 1 as the character identity for [personagem 1],
reference image 2 as the character identity for [personagem 2],
and reference image 3 as the environment lock: the same [cenário].
Animate this still. Continue the exact same scene, same characters,
same clothes, same location, same lighting.
[Uma ação principal, com verbo físico: ele segura / entrega / desce / aperta a mão]
Base ambience: [ambiente da cena]. Then dialogue.
At the [N]-second mark, [personagem] speaks in a [descrição da voz]:
"[fala em português, 1 frase curta]".
No narration. No narrator voice. No voiceover. Only the two characters speak.
[Lista negativa]
```

### Regras do prompt que não se negociam

- **Câmera travada em todo plano de diálogo** (`locked-off, static
  camera, no movement`). Um único movimento por plano, nunca dois ao
  mesmo tempo. Câmera que passeia redesenha o cenário a cada quadro.
- **Um falante por plano, câmera em quem fala.** Em cada fala o prompt
  nomeia o falante com a descrição da voz e declara que o outro NÃO
  fala e fica de boca fechada só ouvindo. É o que impede a troca de
  falas (v5).
- **Dois falantes na mesma parte = plano/contraplano com timestamps.**
  Beat 1 (0–4 s) câmera no falante 1; beat 2 (4–10 s) a câmera CORTA
  para o falante 2. Nunca dois personagens falando no mesmo plano.
- **Tempo marcado em cada fala** (`At the 2-second mark...`). Sem marca
  de tempo o modelo fala quando quer, às vezes fora do plano do
  personagem. O modelo nem sempre cumpre o marcador — por isso as falas
  são curtas e os marcadores, cedo (1–2 s).
- **Mãos e objetos declarados.** Objetos nas mãos são o ponto fraco do
  modelo: se o personagem não segura nada, escreva explicitamente
  ("his hands are completely empty... he holds NOTHING, no card, no
  phone"). Se ele segura algo, declare o quê, em qual mão, e quando
  solta — objeto que some e reaparece denuncia o corte (v4, cartão
  duplicado na P5).
- **Sem corte interno em plano de ação.** Um plano que corta no meio
  para outro lugar vira outra rua (v5, P4 take 1): um único plano
  travado do início ao fim da ação.
- **Texto na tela e logo só na edição, nunca na geração.** O modelo não
  renderiza texto legível de forma confiável e inventa textos pequenos
  (telefone falso na lateral da van persiste mesmo com lista negativa).
- **Modo de geração:** image-to-video a partir do último frame da parte
  anterior (`Animate this still. Continue the exact same scene...`).
  `resume_from_snapshot_id` FALHOU em 2026-12-11 (erro `invalid_args`,
  downstream 400) — não insistir; o fallback do último frame é
  determinístico e funcionou em todas as juntas da v4 e da v5.
- **Modo errado = cenário deriva qualquer que seja o texto.** Sem imagem
  de origem (text-to-video puro), não há âncora — evitar para sequência.

## 5. Geração — o orçamento de 6

- **Limite: no máximo 6 vídeos gerados por pedido.** Uma produção de 5
  partes deixa **1 geração de reserva**. Planeje assim desde o início.
- A reserva vai para a PIOR parte, não para a primeira que falhar. Se 2
  partes falharem, regenere só a pior e **reporte a outra** — não gaste
  o que não existe.
- Um clipe reprovado no áudio volta para a geração (mesmo prompt, talvez
  com a fala mais curta ou mais cedo). **Nunca se conserta áudio nativo
  ruim com TTS por cima** — isso é a `dialogue-dubbing`, outro fluxo,
  rejeitado quando o sincronismo labial importa.
- Mude uma variável por vez. Se personagem, câmera e luz mudam ao mesmo
  tempo, a deriva vira indiagnosticável.

## 6. Costura (montagem final)

- ffmpeg. **Dissolves de 0,2 s em todas as juntas** quando o
  enquadramento é o mesmo dos dois lados; corte seco só quando o
  enquadramento muda de propósito. **Nunca xfade de 0,04 s** (1 frame):
  na v3 ele quebrou o encadeamento e a montagem saiu com 10 s de vídeo.
- Título e textos só na edição (ffmpeg drawtext); logo exato colado na
  edição, nunca gerado.
- **Grade unificada** (mesmo visual em todos os clipes: primeiro
  equilibre cada parte contra a MELHOR parte, depois aplique o visual
  compartilhado).
- **Cama de ambiente contínua** sob o vídeo todo (não deixe o fundo
  sumir e voltar entre as falas; pode ser um trecho limpo do próprio
  áudio nativo, em loop baixo).
- Mix normalizado por sonoridade em duas passadas (loudnorm): alvo
  **−14 LUFS, pico −1 dBTP**.
- Formato final: **H.264 yuv420p, AAC 48 kHz estéreo, faststart**
  (moov nos primeiros 4 KB — sem faststart o Meta recusa o upload).
- **Nunca** suba o volume de uma fala para cobrir resto de áudio, nem
  cole TTS por cima do nativo "só num trechinho" — um trecho dublado
  denuncia o vídeo inteiro.

## 7. Verificação — portões obrigatórios (antes de entregar)

Nenhuma parte entra no corte e nenhum vídeo é entregue sem passar por
estes dois portões:

### 7.1 Áudio — transcrição do mix final
- Transcreva o áudio final com timecodes (faster-whisper, modelo
  `small`, pt) e confira:
  1. Cada fala aparece **exatamente uma vez**, em ordem.
  2. Cada fala está na boca do personagem certo (a transcrição não diz
     quem falou — confira no frame: a boca se move no tempo da fala?).
  3. Nenhuma voz que não seja dos personagens (narração vazada =
     regenerar; não existe "tirar a narração" do áudio nativo — é um
     áudio só).
  4. A fala está completa, sem palavra engolida ou cortada no fim da
     parte (fala cortada = pedir a fala mais cedo no prompt, ou
     encurtar a frase).
  5. Nenhuma fala duplicada (fala duplicada = o modelo falou duas
     vezes = regenerar).

### 7.2 Imagem — frames nas juntas
- Extraia frames antes/depois de cada dissolve de 0,2 s e compare
  **contra o quadro canônico, não contra a parte anterior** — a parte
  anterior pode já ter derivado. Encadeie para continuidade, audite
  contra o cânone.
- Checklist de 5 itens de cenário, um por um: casa, portão, poste, van,
  rua. Mesma roupa, mesmo rosto, mesma posição de tela.
- A cada 5 partes, faça um contact-sheet de todos os stills de início
  contra o quadro canônico: a deriva lenta é invisível parte a parte e
  óbvia no agregado.
- **Rejeite qualquer versão mais nítida, mas menos reconhecivelmente a
  mesma pessoa.**
- Só o Anderson confirma voz e fluidez ouvindo/assistindo. **Nunca
  poste sem a aprovação dele** do vídeo final e da legenda exata.

## 8. O que aprendemos em campo (v1–v5) — causa de cada falha

| Versão | O que aconteceu | Causa | Lição codificada |
|---|---|---|---|
| v1 | Fala nativa enrolada na P1 ("Ei, separou a minha internet"); P4 com o vizinho de camisa azul (segundo técnico); P5 com o TÉCNICO navegando no celular em vez do vizinho | Modelo gera fala e roupa sem âncora forte | Regenerar o clipe com o defeito (mesmo prompt, ênfase na roupa/fala); nunca aceitar personagem trocado |
| v2 | Juntas limpas, mas (a) voz de narrador vazando junto com o TTS; (b) cenário mudando DENTRO das partes | (a) janelas de mute curtas e desalinhadas — o áudio nativo falava cada frase uma segunda vez, mais lenta; (b) push-in/giro de câmera inventando fundo novo (outra casa, multidão, outro poste) | Nunca misturar áudio nativo com TTS no mesmo vídeo. Câmera travada no diálogo. Regra de ouro da dublagem: mutar 100% ou não dublar |
| v3 | Narrador eliminado, cenário travado; mas lip-sync aproximado (boca nativa rápida, TTS lento, 2 frases aceleradas ×1,5 e ×1,4) | A dublagem resolve o áudio e quebra a atuação: a boca falou outra coisa, em outro ritmo | **Anderson rejeitou a dublagem.** A partir daqui, diálogo é nativo ou não é. TTS por cima vira proibição, não opção |
| v4 | Diálogo nativo: voz nasce com a cena; juntas invisíveis; P5 corrigida no take 2 (aperto de mãos vazias); `resume_from_snapshot_id` falhou | `invalid_args` (downstream 400) no resume; objetos nas mãos duplicados (cartão na mão do técnico no aperto) | Fallback do último frame como método padrão. Declarar mãos vazias explicitamente. Guardar a reserva para a parte com mais ações de mãos |
| v5 | Troca de falas resolvida com um falante por plano + plano/contraplano com timestamps; P4 take 1 reprovada (cortou para outra rua + "Resolvido." duplicado); P2 com pausas longas entre 3 frases; J3 com pequeno salto de câmera | Corte interno em plano de ação; 3 frases num clipe; reenquadramento no início da P4 | Sem corte interno em plano de ação. Máximo 2 frases por clipe. Dissolve de 0,2 s amortece reenquadramento pequeno, mas não esconde troca de lugar |

**A regra de ouro final:** corrigir áudio ruim = regenerar o clipe.
Nunca dublar por cima. Nunca tentar separar narrador de personagem com
Demucs/Spleeter/Voice Isolator — todos separam voz de música, não voz de
voz. O resultado seria as duas vozes juntas e mais limpas.

## 9. Limites honestos (dizer antes de prometer)

- **Lip-sync com dois personagens é ~40%** (fonte: google-flow). Mesmo
  com o método certo, um clipe pode sair com a boca desalinhada ou com
  a voz trocada entre os personagens. Planeje gerações de reserva.
- **A voz nativa varia entre clipes.** O modelo não trava timbre de voz
  como trava roupa: o mesmo personagem pode soar levemente diferente de
  um clipe para o outro. É o preço do áudio nativo — e é justamente o
  que soa natural, porque a voz muda com a atuação.
- **Texto pequeno inventado persiste** (ex.: telefone falso na lateral
  da van) mesmo com lista negativa — só sai com retoque/inpainting ou
  nova geração.
- **"poste" soando "post" é elisão coloquial, não defeito.** Sentido
  intacto; não justifica regenerar.
- **O modelo nem sempre cumpre o marcador de tempo da fala** (v4: pediu
  2 s, falou aos 5,5 s). Para falas longas, marcadores cedo (1 s) e
  frases curtas, para nada ser cortado no fim dos 10 s.
- **Limite de 6 vídeos por pedido.** Uma produção de 5 partes deixa 1
  de reserva. Se 2 partes falharem, escolha a pior para regenerar e
  reporte a outra.

## 10. Versionamento — nunca sobrescrever

- Cada versão tem nome próprio: `video-<nome>-completo-vN.mp4`,
  partes `parte1-vN.mp4` … `parte5-vN.mp4`, pasta de trabalho
  `.vNbuild/` (scripts de build, transcrições, frames de diagnóstico).
- A versão anterior fica intacta para sempre. Um defeito de uma versão
  nunca se corrige editando o arquivo dela — gera-se a próxima versão.
- Arquivos com defeito conhecido ficam guardados e marcados (ex.:
  parte com o vizinho de camisa azul, parte com corte para outra rua)
  — **não usar**, mas não apagar: eles documentam o que já falhou.

## As dez regras

1. Roteiro aprovado antes de qualquer vídeo; revisão trava a cadeia.
2. Quadro canônico aprovado e nunca regenerado; audite contra ele.
3. Blocos de identidade e cena verbatim em todos os prompts.
4. A voz nasce com a cena: nada de TTS por cima do áudio nativo.
5. Um falante por plano, câmera em quem fala; dois falantes =
   plano/contraplano com timestamps.
6. Câmera travada em todo plano de diálogo; um movimento por plano.
7. Encadeie pelo último frame; audite contra o cânone.
8. Fala duplicada, cortada ou narrada = regenerar o clipe, nunca dublar.
9. Reserve 1 geração do limite para a pior correção; reporte o resto.
10. Nunca sobrescreva uma versão; nunca poste sem a aprovação do Anderson.
