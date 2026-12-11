# Skills

Skills são métodos fixos em texto (formato `SKILL.md`) que a MuMu usa nos
projetos do Anderson. Cada pasta é uma skill, com o método passo a passo,
o template de prompt e as regras de verificação.

## long-form-video-continuity

Método padrão para gerar vídeo longo em partes (~10 s por clipe) que pareça
uma cena só, fluida, sem cortes visíveis: mesmos personagens, mesmas roupas,
mesmo cenário, mesmas vozes do início ao fim.

Consolida o que foi aprendido nas versões v1–v5 do vídeo "Você parou a
minha internet" (Cyberfibra): quadro canônico travado, blocos de identidade
e cena colados verbatim em todo prompt, encadeamento pelo último frame,
um falante por plano com a câmera em quem fala, diálogo 100% nativo
(sem dublagem TTS por cima, sem narrador), câmera travada no diálogo,
dissolves de 0,2 s nas juntas, verificação obrigatória por transcrição e
frames, e limite de 6 vídeos gerados por pedido.

Ver `long-form-video-continuity/SKILL.md`.

## video-quality-analyzer

Analisadora de vídeo pronto: encontra os defeitos ("bugs") do vídeo em
partes, classifica cada um como FATAL (regenerar), CONSERTÁVEL em edição
ou COSMÉTICO (anotar e entregar), e transforma os defeitos encontrados
numa lista de prevenção que é colada nos prompts da próxima geração —
para o defeito não acontecer de novo. Nenhum vídeo é entregue ao Anderson
sem o veredito dela.

Taxonomia com os defeitos reais das versões v1–v7 do vídeo "Você parou a
minha internet" (Cyberfibra): voz trocada, narrador vazando, dublagem por
cima do áudio nativo, fala duplicada/faltando/trocada/inventada,
personagem trocado ou duplicado, intrusão da segunda pessoa no quadro,
cena torta, câmera desobedecendo, junta visível, rabo mudo, texto falso
inventado, lip-sync aproximado, elisão de pronúncia, formato
(H.264 yuv420p, AAC 48 kHz, faststart, −14 LUFS).

Ver `video-quality-analyzer/SKILL.md`.

## cinematic-scenario

Cenários cinematográficos para vídeo em partes: cria a bíblia de cenário
(mapa de cima, locações, luz e paleta, posições e linhas de visão), o
bloqueio (onde cada personagem está, para onde anda e para onde olha) e
a gramática de câmera (quando usar plano aberto, médio e close, câmera
travada no diálogo, nunca pan ou corte para o ouvinte no meio da fala,
como filmar a caminhada para ela aparecer de verdade). O vídeo é gerado
EM CIMA do cenário: roteiro aprovado → bíblia → lista de planos →
prompt de cada parte.

Nasceu das falhas de cenário das versões v1–v9 do vídeo "Você parou a
minha internet" (Cyberfibra): o técnico começando parado na frente da
casa do cliente, a rua mudando entre as partes, a câmera indo para o
ouvinte no meio da fala (v9 P3), diálogo fora de quadro fazendo a boca
da pessoa em quadro se mover, caminhada curta demais ou ausente. Traz
a bíblia completa da Cyberfibra como exemplo trabalhado, pronta para a
v10.

Ver `cinematic-scenario/SKILL.md`.

## film-crew

Time de filmagem para vídeo em partes, tratado como um filme de verdade:
cada agente tem um papel com responsabilidade própria — Diretor (aprova
cada etapa), Produtor/Coordenador (roda o pipeline e controla o orçamento
de 6 gerações por pedido), Roteirista (roteiro e falas), Cenógrafo
(bíblia de cenário), Diretor de fotografia (shot list, câmera, bloqueio),
Som (vozes por personagem, sem TTS, sem narrador), Continuidade (mesmos
personagens, roupas e cenário em todas as partes), Montador (costura,
formato, loudness) e Analisador de qualidade (portão final, com
veredito). O Anderson é o diretor-geral: a palavra final é dele.

Pipeline com portões: pré-produção (roteiro aprovado → bíblia → shot
list → prompts, cada etapa aprovada) → produção (gerar as partes) → pós
(montagem + verificação da analisadora) → entrega (só depois do
veredito). Mapeia cada defeito real das versões v1–v9 para UM papel
dono, com a checagem exata que impede o defeito, e define como os
agentes passam o trabalho um para o outro (arquivo de saída + checklist
de aceite por etapa — nada avança com pendência).

Ver `film-crew/SKILL.md`.
