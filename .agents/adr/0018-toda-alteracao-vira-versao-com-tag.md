# Toda alteração do plugin vira versão com tag, e a versão diz o porquê

## Decisão

- Nenhuma alteração deste repositório fica sem versão. Mudou qualquer arquivo versionado (código, skill, subagent, template, documentação, CI), a alteração só está concluída quando sai numa `release/X.Y.Z` (ou `hotfix/X.Y.Z`), chega a `main` e recebe a tag anotada `vX.Y.Z`.
- A release sai junto com a alteração. A `develop` não acumula mudança esperando "juntar mais coisa": terminou a alteração, sai a versão, nem que seja um patch só de documentação.
- O número segue o SemVer, pelo maior impacto do que entrou: formato rastreável ou comportamento incompatível é maior; skill, utilitário ou opção nova é menor; correção, documentação e CI são patch.
- Cada versão diz **o que mudou e por quê** em dois lugares: a seção dela no `CHANGELOG.md` e a mensagem da tag anotada. "versão X.Y.Z" sozinho não serve como mensagem de tag.
- A versão do `.claude-plugin/plugin.json`, o título da seção no `CHANGELOG.md` e a tag são sempre o mesmo número.
- Cada tag ganha a release correspondente no GitHub, com o trecho do changelog.

## Por quê

- **A instalação se atualiza pela versão.** O Claude Code compara o `version` do `plugin.json` para decidir se há atualização. Uma correção que entra em `main` sem subir a versão não chega a quem já instalou.
- **Os pipelines dos projetos clonam o plugin pela tag** (`SDD_VERSAO`, com `git clone --branch vX.Y.Z`). O que não tem tag não pode ser fixado, e o que está fixado não muda sozinho. Sem tag nova, o projeto fica entre continuar com o defeito e apontar para uma branch que se move.
- **Mudança sem versão não tem endereço.** Um problema relatado precisa de um número para se saber se a correção já está na máquina de quem relata. Foi o que aconteceu com o job ShellCheck, que falhava em `main` desde a 2.1.0, e com a correção que ficou parada num pull request até a 2.2.2.
- **O porquê se perde mais rápido que o quê.** O diff mostra o que mudou. O motivo só existe na cabeça de quem fez, e este repositório é mantido por uma pessoa e por agentes que não lembram da sessão anterior. Escrito no changelog e na tag, o motivo está onde o próximo vai procurar, inclusive com `git show vX.Y.Z` sem abrir o repositório no navegador.
- **Release pequena é barata e reversível.** Uma versão com uma alteração tem uma causa possível quando algo quebra. Uma versão com dez tem dez.

## Consequências

- Mais versões de patch, e números que sobem rápido. É o custo aceito.
- Uma alteração só de documentação também sobe a versão, e quem instalou recebe uma atualização sem mudança de comportamento. O changelog diz isso na seção.
- O passo a passo está em [CONTRIBUINDO.md](../../CONTRIBUINDO.md#publicando-uma-versão). A regra para agentes está no [CLAUDE.md](../../CLAUDE.md#versões) e no [AGENTS.md](../../AGENTS.md).
- A regra é do repositório do plugin. Nos projetos que usam o SDD, a versão continua saindo dos commits, com a decisão humana no `/sdd:release` ([ADR 0016](0016-versao-pelos-commits.md)).
- Complementa a [ADR 0015](0015-git-flow-com-nomes-fixos.md) (a tag `vX.Y.Z` em `main`) e a ADR 0016 (SemVer e Keep a Changelog).
