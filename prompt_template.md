# PROMPT — App educacional narrado sobre **Cinética Química** (mesma estrutura do app de Ácidos)

Quero que você construa um aplicativo educacional interativo, no formato "audiobook
animado", sobre **Cinética Química**, voltado para **ensino médio / início de graduação**,
em **português**. Use EXATAMENTE a arquitetura descrita abaixo — ela já é testada e eu vou
evoluir o app te dando comandos incrementais depois.

---

## 1. Stack e arquivos
- **Um único arquivo HTML** autocontido (`cinetica.html`) com TODO o CSS e JS inline
  (sem build, sem dependências externas além do Three.js via `<script>`).
- **`sw.js`** (service worker) + **`manifest.json`** → o app é um **PWA** instalável.
- Cena 3D com **Three.js**. Overlays de texto/UI em HTML por cima do canvas.
- Pastas de assets: `audios/` (narração .mp3 por faixa + efeitos sonoros) e `imagens/`.
- Sem frameworks de UI. JS vanilla, funções globais, estilo direto e legível.

---

## 2. Arquitetura OBRIGATÓRIA (mantenha estes padrões e nomes de conceito)

**a) Faixas de áudio (roteiro linear).** Um array `FAIXAS = [{ id, arquivo, titulo }]`
na ordem de reprodução. Um único elemento `<audio>` toca a faixa atual. Um botão de
**play** toca/avança. Funções `tocarFaixa(i)` e `idxFaixa('id')`.

**b) Coreografia por tempo de áudio.** Um mapa `EVENTOS = { [id da faixa]: () =>
rodarStory([...]) }`. Cada `rodarStory` recebe cues `{ t: <segundos>, fn: () => {...} }`
que disparam quando `player.currentTime >= t` (loop via `requestAnimationFrame`). É assim
que TODA animação/texto entra sincronizado com a narração. Ex.: em 4s aparece o gráfico,
em 12s a câmera se aproxima, em 20.7s pulsa a energia de ativação.

**c) Câmera esférica.** `irParaCamera({ theta, phi, dist, target:[x,y,z] }, suave=true,
durMs=1100)` com easing (easeInOutCubic). Posições nomeadas como constantes (`CAM_1`,
`CAM_2`...). Modo câmera-livre opcional pra eu descobrir coordenadas (clicando no selo de
versão, por exemplo).

**d) Overlays HTML.** Divs `position: fixed`, `z-index` acima do canvas, mostrados/
escondidos por classes `.show` com `transition`. Efeito **máquina de escrever** sincronizado
ao áudio (`digitar(id, texto, t0, t1)` guiado por `currentTime`). Animações "dramáticas"
(pop/escala/entrada com overshoot) reutilizáveis.

**e) Quizzes interativos.** Suporte a: (i) botões de alternativa, (ii) arrastar-e-soltar,
(iii) interação 3D. Padrão de resposta:
- **acerto** → `playSfx('applause')` + `playSfx('funfare')` + `festaConfete()` e segue.
- **erro** → `playSfx('error')` + treme a tela em vermelho (`tremerVermelho()`) e marca a
  alternativa correta.
- Ramos de acerto/erro podem ter **faixas de áudio próprias** (ex.: `q1R` = acerto,
  `q1W` = erro). Quizzes maiores são **data-driven**: um array de questões, cada uma com
  itens `{ enunciado/figura, alternativas[], correta, faixa?, revelarEm? }` e a engine
  cuida de revelar no tempo do áudio, tocar efeitos e transitar (deslizar pra fora à
  direita, a próxima entra pela esquerda). Sons de transição entre itens (ex.: "próxima").

**f) Navegação rápida (sumário).** `SUMARIO = [{ titulo, faixa, acao? }]`. Clicar chama
`acao()` (reconstrói o estado da cena e toca a faixa) ou, sem `acao`, faz `tocarFaixa`.

**g) Fluxo do botão de play (handler do evento `ended`).** No fim de cada faixa, um handler
decide caso a caso: mostrar o play, esconder o play e abrir opções de quiz, auto-avançar,
pular um ramo (ex.: acerto pula a faixa de erro), etc. Deixe explícito e comentado por faixa.

**h) Persistência de cena.** Uma lista de ids de faixa para as quais a cena compartilhada
NÃO deve ser desmontada na troca de faixa (cenas que atravessam várias faixas — ex.: o
mesmo experimento continua enquanto a narração explica).

**i) Efeitos utilitários.** `playSfx(nome)` (applause, funfare, error, click...),
`festaConfete()`, `tremerTela()` / `tremerVermelho()` (shake + flash vermelho),
`pausaCurta(ms)` (pausa curta da narração pra dar tempo dramático).

**j) PWA + versionamento.** `sw.js` com uma constante `CACHE = 'cinetica-v1.0.0'`
(network-first pro HTML/navegação; cache em runtime pros assets). `manifest.json`. Um
**selo de versão visível** (ex.: `v1.0.0`) no canto da tela. **REGRA CRÍTICA: a cada
alteração que você fizer, incremente a versão no HTML E no `CACHE` do `sw.js`** (senão o
celular fica com a versão velha em cache). Faça commit/push a cada mudança se estiver em git.

---

## 3. Conteúdo — Cinética Química

**Objetivos de aprendizagem:**
1. Entender o que é **velocidade de reação** e como medi-la (variação de concentração no tempo).
2. **Teoria das colisões**: colisões efetivas × não efetivas (orientação + energia mínima).
3. **Energia de ativação (Ea)** e o **complexo ativado**, lidos num diagrama de energia.
4. **Fatores que alteram a velocidade**: concentração, superfície de contato, temperatura, catalisador.
5. Como o **catalisador** age (abaixa a Ea, cria um novo caminho) — sem ser consumido.
6. (Opcional/avançado) **Lei da velocidade** e **ordem de reação**; distribuição de energia (Maxwell-Boltzmann).

**Roteiro sugerido de seções/faixas (ordem):**
1. `intro` — o que a Cinética estuda (por que umas reações são rápidas e outras lentas).
2. `velocidade` — definição de velocidade média de reação (gráfico concentração × tempo).
3. `colisoes` — teoria das colisões (moléculas 3D colidindo; efetiva × não efetiva).
4. `ativacao` — diagrama de energia: reagentes → complexo ativado (Ea) → produtos; endo/exotérmica.
5. `fator_conc` — efeito da **concentração** (mais partículas → mais colisões).
6. `fator_superficie` — efeito da **superfície de contato** (pó × pedaço; efervescência).
7. `fator_temp` — efeito da **temperatura** (curva de Maxwell-Boltzmann deslocando).
8. `fator_catalisador` — o **catalisador** abaixa o morro da Ea (nova rota no diagrama).
9. `quiz1`, `quiz2`, ... — quizzes de fixação (ver abaixo).
10. `encerramento` — recapitulação + créditos.

**Ideias de quiz (data-driven):**
- **Q01 — Identifique o fator:** mostra um cenário (ex.: "triturar o comprimido efervescente")
  e pede qual fator está sendo alterado (concentração / superfície / temperatura / catalisador).
- **Q02 — Leia o diagrama:** dado um diagrama de energia, pergunta "qual seta é a Ea?" ou
  "a reação é endo ou exotérmica?".
- **Q03 — Colisão efetiva:** mostra duas colisões (orientação certa × errada) e pergunta qual
  gera produto.
- **Q04 — Catalisador:** "o catalisador altera o quê?" (Ea / ΔH / produto final).

Para os arquivos de **áudio**, deixe os `FAIXAS` apontando para `audios/<id>.mp3`
(eu forneço os mp3 depois; crie placeholders/silêncio se precisar testar).

---

## 4. DESIGN TEMÁTICO sugerido (Cinética Química)

**Ambiente 3D — "bancada de reações":**
- Uma **bancada de laboratório** estilizada (cartoon/toon shading, como no app de Ácidos):
  béqueres/erlenmeyers com líquido, um comprimido efervescente soltando **bolhas** (partículas
  3D subindo) para representar visualmente a **velocidade** (mais bolhas = mais rápido).
- Um **bico de Bunsen / placa aquecedora** ligável para a cena de temperatura (chama e o
  líquido borbulhando mais forte quando esquenta).
- Uma **"arena molecular"**: uma caixa transparente com **esferas coloridas** (moléculas) se
  movendo e colidindo — mostre colisão **efetiva** (orientação/energia ok → viram produto, com
  flash) e **não efetiva** (ricocheteiam). A temperatura aumenta a velocidade das esferas.
- Um **parede/quadro** ao fundo para projetar os **gráficos** (overlay), como no app de Ácidos.

**Overlays 2D (SVG/HTML) — o "coração didático":**
- **Diagrama de energia** desenhável e animável: eixo "energia" × "caminho da reação",
  a curva com o **morro da Ea**, marcas de reagentes/complexo ativado/produtos, ΔH. Anime a
  curva do catalisador surgindo mais baixa (morro menor) por cima da original (tracejada).
- **Curva de Maxwell-Boltzmann**: número de moléculas × energia, com a linha da Ea; ao
  "esquentar", a curva desloca pra direita e a área além da Ea cresce (destaque).
- **Gráfico concentração × tempo** com a reta/curva sendo traçada conforme a narração.
- Máquina de escrever para fórmulas e definições (ex.: `v = ΔC / Δt`).

**Paleta / clima visual (sugestão):**
- Base escura "laboratório" (fundo verde-petróleo/grafite escuro), como o app atual, para o
  3D e o texto brilharem.
- **Acentos temáticos de energia**: laranja/âmbar (`#ff9d33`) e vermelho-quente (`#ff5a3c`)
  para **calor, Ea e energia**; azul-claro (`#6fb7ff`) para **frio/baixa energia**;
  verde-limão (`#a6e534`) para acertos/UI (botões, selo de versão).
- Colisão **efetiva** = flash verde/amarelo; **não efetiva** = cinza, sem brilho.
- Catalisador = destaque **roxo/rosa** (`#c86bff`) para diferenciar a "nova rota".

**Microinterações:**
- Pulsar o **morro da Ea** quando a narração cita "energia de ativação".
- Ao adicionar catalisador, o morro **encolhe com animação dramática** e as bolhas do béquer
  aceleram ao mesmo tempo.
- No fator temperatura, um **termômetro** subindo sincronizado com a curva se deslocando.

---

## 5. Como vou trabalhar com você depois (importante)
Vou evoluir o app com comandos incrementais e MUITO específicos por **tempo de áudio**,
tipo: *"na faixa `ativacao`, em 8s desenha a curva; em 13s aparece a seta da Ea; em 20.7s
ela pulsa; ao final mostra o botão de quiz"*. Estruture o código pra facilitar isso: cues
por segundo, funções pequenas e nomeadas, dados de quiz em arrays fáceis de editar, e cada
decisão de fluxo comentada. Ao terminar cada mudança, **bumpe a versão + `CACHE` e me diga
o que mudou**.

---

## 6. Comece agora
Gere a estrutura inicial completa (`cinetica.html` + `sw.js` + `manifest.json`) já
funcionando, com: a **bancada 3D** base + a **arena molecular**, o sistema de
**faixas/cues/câmera**, o **botão de play**, o **sumário**, um **diagrama de energia** de
exemplo (overlay) e **um quiz de exemplo** (data-driven). Use a paleta e as ideias de design
temático acima. Depois eu vou detalhando faixa por faixa.
