# Contribuindo

Antes de abrir uma issue ou um pull request, leia o [ESCOPO.md](ESCOPO.md): ele
diz o que entra e o que já foi decidido. As convenções de manutenção estão no
[CLAUDE.md](CLAUDE.md).

## Onde está cada documento

| Você quer | Leia |
|---|---|
| usar o plugin num projeto | [README.md](README.md) e os guias em [docs/referencia/](docs/referencia/) |
| entender um comando | a página dele em [docs/](docs/) |
| saber o que mudou em cada versão, e por quê | [CHANGELOG.md](CHANGELOG.md) |
| mexer no plugin (pessoa) | este arquivo |
| mexer no plugin (agente) | [CLAUDE.md](CLAUDE.md), que o [AGENTS.md](AGENTS.md) aponta para os agentes que não são o Claude Code |
| saber por que o plugin é como é | as ADRs em [.agents/adr/](.agents/adr/) |
| saber o que já foi recusado | [ESCOPO.md](ESCOPO.md) e [.fora-do-escopo/](.fora-do-escopo/) |
| saber o que ficou para depois | [.agents/proxima-versao.md](.agents/proxima-versao.md) |
| o significado de um termo | [GLOSSARIO.md](GLOSSARIO.md) |

## Estrutura do repositório

```
.claude-plugin/
  plugin.json          manifesto (nome "sdd", então os comandos são /sdd:*)
  marketplace.json     este repositório também é o marketplace "sdd-plugin"
  icon.png
skills/<nome>/
  SKILL.md             uma skill por pasta
  agents/openai.yaml   metadados para o Codex
skills/metodologia/    a skill invocada pelo modelo, com as referências e os templates
                       (inclusive os de release, incidente e pipeline)
agents/                os seis subagents
hooks/hooks.json       registra os hooks PreToolUse
scripts/               guarda-edicoes.sh, guarda-commits.sh
bin/                   sdd-iniciar, sdd-adotar, sdd-estado, sdd-sistema, sdd-release,
                       sdd-incidente, sdd-gitflow, sdd-backlog, sdd-sprint, sdd-status,
                       sdd-listar, sdd-pendencias, sdd-rastrear, sdd-verificar
                       (vão para o PATH)
lib/sdd-comum.sh       funções compartilhadas por bin/ e scripts/
tests/                 testes dos utilitários e hooks, a simulação do ciclo inteiro
                       e a checagem de travessões
docs/                  uma página por skill, e docs/referencia/ com os guias
exemplos/              os artefatos de uma feature completa
.agents/               convenções do repositório e ADRs do próprio plugin
.fora-do-escopo/       ideias rejeitadas, uma por arquivo
```

## Desenvolvendo

```bash
git clone https://github.com/geraldodominguez/sdd-plugin.git
cd sdd-plugin

tests/rodar-testes.sh                    # utilitários e hooks
tests/simular-ciclo.sh                   # o ciclo inteiro num projeto descartável (--manter para inspecionar)
tests/sem-travessoes.sh                  # prosa sem travessões
shellcheck -x -S warning bin/* scripts/*.sh lib/*.sh tests/*.sh
claude plugin validate .                 # estrutura do plugin (ver CLAUDE.md sobre o --strict)

# usar a versão local num projeto
cd ../meu-projeto
claude --plugin-dir ../sdd-plugin
```

Na sessão, `/reload-plugins` recarrega depois de editar.

## Mudando uma skill

1. Edite o `SKILL.md` e, se mudar o modo de invocação, o `agents/openai.yaml` junto. Ver [.agents/invocacao.md](.agents/invocacao.md).
2. Atualize a página em `docs/<nome>.md`, conforme [.agents/escrita-de-docs.md](.agents/escrita-de-docs.md).
3. Se mudou o papel da skill no fluxo, atualize a [`ajuda`](skills/ajuda/SKILL.md) e o `README.md`.
4. Registre no `CHANGELOG.md`.

## Mudando um script

Toda mudança em `bin/`, `lib/` ou `scripts/` vem com teste em
`tests/rodar-testes.sh`. O arquivo já roda os testes de hook com os três
leitores de JSON (jq, python e expressão regular).

Se a mudança mexe em fases, transições ou gates, rode também o
`tests/simular-ciclo.sh`: ele percorre o processo inteiro (backlog, spec,
plano, TDD, segurança, auditoria, consolidação, release, incidente com hotfix,
sprint) e falha se alguma etapa não chegar ao estado esperado. Atualize a
simulação, o [ciclo de vida](docs/referencia/ciclo-de-vida.md) e a
[referência dos utilitários](docs/referencia/utilitarios.md) junto.

## Publicando uma versão

**Toda alteração vira versão com tag.** Mudou qualquer arquivo versionado,
inclusive só documentação, a alteração termina numa release, sem esperar
juntar mais coisa. São dois os motivos práticos: quem já instalou o plugin só
recebe a mudança quando o `version` do `plugin.json` sobe, e os pipelines dos
projetos clonam o plugin pela tag (`SDD_VERSAO`). A decisão completa está na
[ADR 0018](.agents/adr/0018-toda-alteracao-vira-versao-com-tag.md).

### Que número usar

| A alteração | Sobe | De 2.2.1 vai para |
|---|---|---|
| muda um formato rastreável ou quebra quem já usa | maior | 3.0.0 |
| acrescenta skill, subagent, utilitário ou opção, sem quebrar | menor | 2.3.0 |
| corrige defeito, ou mexe só em documentação, testes ou CI | patch | 2.2.2 |

### Passo a passo

A alteração já está na `develop` (por uma branch `feat/`, `fix/` ou `chore/`,
com merge `--no-ff`).

```bash
git checkout develop && git checkout -b release/X.Y.Z

# 1. suba "version" em .claude-plugin/plugin.json
# 2. escreva a seção "## X.Y.Z - AAAA-MM-DD" no CHANGELOG.md
# 3. confira
tests/rodar-testes.sh && tests/simular-ciclo.sh && tests/sem-travessoes.sh
shellcheck -x -S warning bin/* scripts/*.sh lib/*.sh tests/*.sh
claude plugin validate .

git commit -am "chore: versão X.Y.Z"

# 4. main, com a tag anotada
git checkout main && git merge --no-ff release/X.Y.Z -m "Merge branch 'release/X.Y.Z' into main: versão X.Y.Z"
git tag -a vX.Y.Z -F mensagem-da-tag.txt

# 5. de volta para a develop
git checkout develop && git merge --no-ff main -m "chore: main em develop depois da X.Y.Z"

# 6. publique
git push origin main develop vX.Y.Z
gh release create vX.Y.Z --title "X.Y.Z" --notes-file trecho-do-changelog.md
```

Os modelos de pipeline em `skills/metodologia/templates/pipeline/` trazem
`SDD_VERSAO` como um campo que o `/sdd:pipeline` preenche no projeto. Não há
número para atualizar ali.

### O porquê, por escrito

Cada versão diz o que mudou e por quê em dois lugares:

- **`CHANGELOG.md`:** cada item começa pelo que mudou, em negrito, e segue com o problema que existia e quem era afetado. "Corrige o `.gitignore`" não basta. "O `sdd-iniciar` gravava no `.gitignore` o nome dos arquivos da pasta em vez de `.env.*`" explica.
- **Mensagem da tag anotada:** a primeira linha é `versão X.Y.Z`, depois uma linha em branco e o resumo do changelog, com o motivo. Quem roda `git show vX.Y.Z` lê o porquê sem abrir o navegador.

O diff guarda o que mudou. O motivo só fica guardado se alguém o escrever, e
quem mantém este repositório na próxima vez pode ser um agente que não se
lembra desta sessão.
