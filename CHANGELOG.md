# Changelog

Todas as mudanças relevantes deste projeto são documentadas neste arquivo.

## [Unreleased]

## [0.3.5] - 2026-12-31

- O README ganha a seção "Apoio", com as empresas que apoiam a Promovaweb:
  StayCloud e Orkesio.

## [0.3.4] - 2026-12-05

- Liga cada skill de `skills/` em `.agents/skills/` e `.claude/skills/` por links relativos, para que o repositório tenha as skills no Claude Code, no Codex e no Antigravity (`agy`).
- Troca as chamadas `$skill` das skills e do `AGENTS.md` por "use a skill `<nome>`", forma que vale nos três agentes.
- Os comandos `npx skills add` do README e do guia listam `-a claude-code -a codex -a antigravity-cli -a opencode`.

## [0.3.3] - 2026-11-22

- Atualiza a identidade visual do projeto e sua apresentação no README.

## [0.3.2] - 2026-11-22

- Documenta a atualização das tarefas do ClickUp para pronto após o commit e publicado após o push.

## [0.3.1] - 2026-11-13

### Changed

- O guia do usuário passou a ser publicado em
  <https://promovaweb.com/docs/companify/>. O botão Documentação do cabeçalho
  e a seção Documentação do README apontam para essa página.
- Copy do guia do usuário revisada sob o contrato editorial da Promovaweb,
  com o título da fase 1 trocado e frases reescritas sem os termos vetados.
- Edição v0.3.1 do PDF e do EPUB, compilada das páginas atuais de `docs/`.

## [0.3.0] - 2026-11-13

### Changed

- Licença trocada de MIT para GNU AGPL 3.0 (SPDX `AGPL-3.0-only`), com o
  texto oficial integral em `LICENSE` e o campo `license` em
  `package.json`. A partir desta versão, o projeto é distribuído sob a GNU
  AGPL 3.0; versões anteriores continuam sob a licença com que foram
  publicadas.
- README e `CONTRIBUTING.md` atualizados com a nova licença e a ressalva de
  que ela não concede o uso do nome e do logo do Companify nem da marca
  Promovaweb (AGPL 3.0, seção 7, item e).
- Edição v0.3.0 do PDF e do EPUB, compilada das páginas atuais de `docs/`.

## [0.2.1] - 2026-11-13

### Changed

- README reorganizado para quem usa, com cabeçalho da Promovaweb, Discord,
  documentação, planos e os repositórios usados pelo Companify.
- `CONTRIBUTING.md` criado para quem contribui, com ambiente, organização do
  código, validação, commits e releases.
- Edição v0.2.1 do PDF e do EPUB, compilada das páginas atuais de `docs/`.

### Added

- Tradução inline de jargão nos worksheets/canvas (ICP, TAM/SAM/SOM,
  arquétipos de modelo de negócio, as seis camadas de produto e as siglas
  de C-level), para quem preenche sem conhecer os termos.
- `companify-market`, `companify-business-model` e `companify-cpo` agora
  conferem `.companify/company-context.md`/`company/market.md` antes de
  perguntar quem é o cliente, e confirmam em vez de repetir a pergunta.
- "Como a empresa será operada" (pessoas, agentes de IA ou híbrida) virou
  pergunta fundamental de `companify-ceo`; `product-strategy-canvas.md`
  orienta o CPO a tratar MVP como fluxo de agente quando aplicável.
- `companify-setup` passa a sincronizar também campos `Rótulo:` dentro de
  uma seção `## ` já existente, não só seções inteiras ausentes.

### Fixed

- `company-context-template.md` tinha o campo `Equipe:` duplicado, em
  `## Operação` e em `## Restrições`, sem diferenciação. Renomeados para
  refletir o que cada um mede de fato.

## [0.2.0] - 2026-08-16

### Added

- `companify-assistente`: porta de entrada conversacional para usuários
  leigos, em linguagem simples e rápida. Traduz os especialistas pelo
  [glossário](skills/companify-assistente/references/glossario-simples.md),
  roda `companify-setup` nos bastidores e prioriza um primeiro plano enxuto
  em uma conversa só, seguindo o
  [roteiro rápido](skills/companify-assistente/references/roteiro-rapido.md).
  Encaminha para `companify-builder` quando o usuário pedir a esteira
  completa.
- Convenção compartilhada de entrevista: toda skill `companify-*` que
  pergunta algo ao usuário reserva texto livre só para informação exclusiva
  da empresa e oferece de três a cinco alternativas concretas mais "outro"
  para o resto, documentada em
  [contrato-das-skills.md](docs/develop/contrato-das-skills.md#entrevista-e-progresso).
- `.companify/progresso.md`: artefato compartilhado que registra cada
  pergunta e resposta e o status de cada área do plano, para qualquer skill
  retomar uma entrevista interrompida sem repetir pergunta já respondida.
  Criado por padrão por `companify-setup`.
- `companify-setup` passa a sincronizar templates: acrescenta seções `## `
  ausentes em `.companify/company-context.md` e `.companify/progresso.md`
  já existentes quando o template evolui, sem sobrescrever conteúdo
  preenchido.
- Modelo de operação por agentes de IA: `.companify/company-context.md`
  ganha o campo "Modelo de operação" (humana, agentes de IA ou híbrida), e
  `companify-chro` passa a estruturar tanto sequência de contratação de
  pessoas quanto sequência de ativação de agentes, com uma seção de
  supervisão humana obrigatória para toda função executada por agente.

### Fixed

- `companify-builder/references/gates.md`: o Executive Alignment Gate
  omitia a revisão do CHRO; a checagem de `company/people.md` (ou do
  equivalente por agentes) agora é exigida como as demais oito lideranças.

## [0.1.0] - 2026-08-07

### Added

- Primeira versão do Companify: 17 skills para criar, estruturar e evoluir a
  empresa por trás de uma marca, produto ou projeto, organizadas em setup,
  descoberta, mercado, modelo de negócio, conselho executivo (CEO, CPO, CTO,
  CMO, CRO, CFO, COO, CHRO, `companify-ameacas`), board, plano de negócio e
  auditoria.
- Documentação completa (`docs/user/`, `docs/develop/`) e edição em PDF/EPUB
  publicada em `ebooks/`.

### Changed

- Taxonomia ajustada às proibições léxicas universais do Hub:
  `risco`/`riscos` virou `ameaça`/`ameaças` (skill `companify-risk` renomeada
  para `companify-ameacas`), `decisão`/`decisões` virou `escolha`/`escolhas`
  (registro `DEC-NNN` virou `ESC-NNN`), `evidência`/`evidências` virou
  `comprovação`/`comprovações`.

[0.2.1]: https://github.com/promovaweb/companify/releases/tag/v0.2.1
[0.2.0]: https://github.com/promovaweb/companify/releases/tag/v0.2.0
[0.1.0]: https://github.com/promovaweb/companify/releases/tag/v0.1.0
