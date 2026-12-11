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
