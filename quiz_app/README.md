# Quiz — Ácidos Inorgânicos

App de quiz independente (PWA), sobre **nomenclatura, classificação e ionização dos ácidos
inorgânicos**. Reaproveita a estrutura "data-driven" de quizzes do app de Ácidos, mas é
autocontido: **sem 3D, sem dependências externas**.

## Como usar
Abra o `index.html` num servidor (ou hospede numa URL) — como é PWA, precisa de HTTP(S),
não `file://`. Ex. local:

```
python -m http.server 8000
# depois abra http://localhost:8000/
```

## Estrutura
- `index.html` — app completo (HTML + CSS + JS inline). Banco de questões no array `BANCO`.
- `sw.js` — service worker (cache/offline). Bumpe `CACHE` a cada alteração.
- `manifest.json` — PWA instalável.
- `audios/` (opcional) — narração por questão: `audios/<faixa>.mp3` (`q1`…`q11`). Se não
  existir, o app roda em silêncio (efeitos de acerto/erro são gerados via WebAudio).

## Conteúdo
11 questões cobrindo os quizzes 1–5 do app original. As questões que no app eram
**visuais/interativas** (béqueres, pipeta, tornassol, arrastar) foram **reformuladas como
múltipla escolha** — marcadas com `[REFORMULADO]` no código. O bloco de nomenclatura
(questões 9–11) foi portado fielmente.

Editar/adicionar questões: basta mexer no array `BANCO` (`modo`: `texto` | `frasco` | `nome`;
`correta` é 0-indexado).
