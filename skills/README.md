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
