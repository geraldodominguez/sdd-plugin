# Convenções de manutenção deste repositório

Este arquivo orienta quem mantém o plugin (pessoas e agentes). Ele **não** é o
bloco de regras que o `/sdd:iniciar` injeta nos projetos dos usuários: esse
bloco fica em `skills/metodologia/templates/bloco-agentes.md`.

## Idioma

Tudo neste repositório é escrito em **português do Brasil**: skills, agents,
documentação, mensagens dos scripts, comentários, changelog, ADRs e issues.
Termos técnicos consagrados sem tradução corrente ficam como estão (spec,
drift, hook, subagent, red, green, commit, merge).

## Skills

Toda skill fica em `skills/<nome>/SKILL.md`, com `skills/<nome>/agents/openai.yaml` ao lado.

Toda skill tem:

- entrada no array `skills` do `.claude-plugin/plugin.json`;
- entrada no `README.md`, com o nome ligado ao `SKILL.md`, no grupo certo (**Invocadas pelo usuário** ou **Invocadas pelo modelo**);
- página de documentação em `docs/<nome>.md`, escrita conforme [.agents/escrita-de-docs.md](.agents/escrita-de-docs.md).

Toda skill é **invocada pelo usuário** ou **invocada pelo modelo**. Ver
[.agents/invocacao.md](.agents/invocacao.md). As skills de fase do fluxo são
sempre invocadas pelo usuário, porque cada uma é um gate.

A skill [`ajuda`](skills/ajuda/SKILL.md) é o roteador sobre todos os comandos.
Sempre que você adicionar, renomear, remover ou mudar o papel de uma skill
invocada pelo usuário, releia e atualize a `ajuda`: um roteador que cita um
comando que não existe, ou ignora um que existe, mente.

## Subagents

Ficam em `agents/<nome>.md`. Todo subagent aparece no `README.md` (seção
Subagents), na tabela do modo de falha #5 e na página da skill que o chama.
Hoje são seis: `mapeador-de-contexto` (especificar), `arquiteto-de-contratos`
(planejar), `escritor-de-testes` (implementar), `revisor-de-seguranca`
(seguranca), `auditor-de-drift` (auditar) e `testador-de-sistema` (release).

## Formatos rastreáveis

A linha de tarefa, a linha de item de backlog, a marca de teste
`sdd:NNN:CA-XXX`, os IDs (`RF`, `RNF`, `CA`, `T`, `B`, `H`, `INC`, `S`), as
fases da feature e as situações da release e do incidente, a linha do
histórico, a origem na spec do sistema (`origem: NNN/RF-NNN`), a linha do
roteiro de homologação, a estrutura do arquivo de sprint, de release e de
incidente, e as chaves de `sdd/config.yml`, `sdd/estado`, `sdd/specs/NNN/estado`
e `sdd/releases/<versão>/estado` são **contrato público**. Mudar qualquer um exige atualizar, juntos: `bin/`, `lib/`,
`scripts/`, `tests/` (inclusive o `simular-ciclo.sh`), templates, skills,
documentação (em especial `docs/referencia/ciclo-de-vida.md` e
`docs/referencia/utilitarios.md`) e `CHANGELOG.md`. É uma
mudança incompatível (versão maior).

## Scripts

Bash compatível com o 3.2 (macOS), sem dependência obrigatória. `jq` e
`python3` são opcionais, com reserva por expressão regular. Hooks são
**fail-open**: na dúvida, permitem. Toda mudança em `bin/`, `lib/` ou
`scripts/` vem com teste em `tests/rodar-testes.sh`.

## Instalação

Os comandos de instalação são copiados literalmente de
[.agents/bloco-de-instalacao.md](.agents/bloco-de-instalacao.md). Mude lá
primeiro e depois propague.

Depois de mexer em qualquer manifesto, rode `claude plugin validate .`. O modo `--strict` acusa um único aviso esperado: este `CLAUDE.md` na raiz não é carregado como contexto do plugin. Ele existe para quem mantém o repositório, não para quem instala.

## Versões

Toda alteração deste repositório termina numa versão com tag. Não existe
"só um ajuste" que fique na `develop` ou entre em `main` sem número. O motivo
está na [ADR 0018](.agents/adr/0018-toda-alteracao-vira-versao-com-tag.md): a
instalação do plugin se atualiza pelo `version` do `plugin.json`, e os
pipelines dos projetos clonam o plugin pela tag.

Ao terminar uma alteração, qualquer que seja o tamanho:

1. A alteração entra na `develop` por uma branch `feat/`, `fix/` ou `chore/`, com merge `--no-ff`.
2. Abra a `release/X.Y.Z` a partir da `develop`. O número segue o SemVer pelo maior impacto: formato rastreável ou incompatibilidade é maior, skill ou utilitário novo é menor, correção, documentação e CI são patch.
3. Na release, suba o `version` do `.claude-plugin/plugin.json` e escreva a seção no `CHANGELOG.md`. Cada item diz o que mudou **e por quê** (o problema que existia, quem era afetado).
4. Rode os testes e o `claude plugin validate .`.
5. Leve a release a `main` com `--no-ff`, crie a tag **anotada** `vX.Y.Z` com o resumo e o porquê na mensagem, e traga `main` de volta para a `develop`.
6. Faça o push de `main`, da `develop` e da tag, e publique a release no GitHub com o trecho do changelog.

Os comandos estão em [CONTRIBUINDO.md](CONTRIBUINDO.md#publicando-uma-versão).
O `plugin.json`, o `CHANGELOG.md` e a tag trazem sempre o mesmo número.

## Decisões

As decisões de desenho do plugin ficam em [.agents/adr/](.agents/adr/). Ideias
rejeitadas ficam em [.fora-do-escopo/](.fora-do-escopo/), uma por arquivo, e
são listadas no [ESCOPO.md](ESCOPO.md).

## Sem travessões

Nenhum travessão (o caractere U+2014) na prosa deste repositório: skills,
documentação, `README.md`, `CHANGELOG.md`, ADRs e comentários. Quando uma frase
pedir um, reescreva com vírgula, dois-pontos, ponto, parênteses ou uma
conjunção, o que a frase de fato pedir. Nunca troque o caractere às cegas. O
teste `tests/sem-travessoes.sh` confere isso na CI.
