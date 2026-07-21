# Diretriz de design — Portal Logística

## Abordagens consideradas

### 1. Operação Industrial Transparente
**Very Brief Intro:** Preserva o aspecto técnico e confiável do portal, priorizando o registro visual claro do carregamento e estados fáceis de verificar. A experiência deve comunicar rastreabilidade sem adicionar ruído à operação.

**Probability:** 0.06

### 2. Central de Evidências de Campo
**Very Brief Intro:** Dá maior protagonismo às imagens operacionais, usando prévias, contadores e visualização ampliada para transformar cada agendamento em uma evidência auditável. Mantém a linguagem sóbria do ambiente industrial.

**Probability:** 0.08

### 3. Painel Logístico de Alta Densidade
**Very Brief Intro:** Privilegia eficiência para usuários que percorrem muitos agendamentos, com informações compactas e feedback direto em cada atualização. O foco é reduzir ações ambíguas e impedir perda de dados.

**Probability:** 0.03

## Direção escolhida: Operação Industrial Transparente

**Design Movement:** Interface operacional industrial, de alta legibilidade e foco em rastreabilidade.

**Core Principles:** O fluxo deve tornar o estado de cada foto explícito; a seleção deve mostrar uma prévia antes de salvar; o usuário deve receber confirmação verdadeira após a persistência; e as imagens já anexadas devem permanecer acessíveis ao trocar de agendamento.

**Color Philosophy:** A base neutra, grafite e branca comunica precisão operacional, enquanto o laranja existente destaca ações, alertas e progresso sem competir com as evidências fotográficas.

**Layout Paradigm:** O painel de atualização e a galeria lateral formam uma estação de trabalho: a ação ocorre à esquerda e a verificação visual permanece visível à direita.

**Signature Elements:** Contadores de capacidade, prévias das fotos pendentes e galeria de evidências com ampliação.

**Interaction Philosophy:** Toda ação de foto deve ser reversível antes do salvamento, e toda atualização deve refletir imediatamente o agendamento selecionado.

**Animation:** Transições discretas de até 200 ms para prévias, remoções e abertura da imagem, respeitando `prefers-reduced-motion`.

**Typography System:** Mantém Oswald para títulos operacionais e uma sans-serif legível para campos, tabelas e mensagens de status.

**Brand Essence:** Um portal operacional para equipes logísticas que precisam registrar e conferir evidências de carregamento sem ambiguidade. Personalidade: confiável, objetiva e rastreável.

**Brand Voice:** Títulos e mensagens devem ser diretos, específicos e confirmáveis. Exemplos: “2 fotos prontas para salvar neste agendamento.” e “As fotos foram vinculadas ao agendamento AG-20260720-0001.”

**Wordmark & Logo:** Preservar a identidade visual ArcelorMittal já utilizada no portal, sem substituição de marca durante esta correção funcional.

**Signature Brand Color:** Laranja operacional `#FF8C00`.

## Style Decisions

- Mesmo na entrada, a interface se comporta como uma estação operacional logística: base branca e grafite, laranja `#FF8C00` reservado para ações, status e pontos de controle, além de divisórias técnicas e superfícies de painel.
- A assinatura institucional é construída por um bloco gráfico consistente, acompanhado de “ArcelorMittal · Pecém” e “Portal Logística”, evitando dependência de uma imagem externa que possa falhar.
- A mensagem de entrada deve sempre relacionar o acesso aos agendamentos, motoristas, status ou evidências, priorizando precisão operacional em vez de chamadas genéricas.
