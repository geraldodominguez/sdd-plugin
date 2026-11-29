# Para agentes que mantêm este repositório

Este arquivo existe para os agentes que leem `AGENTS.md` (Codex, Gemini e
outros). As convenções de manutenção ficam num lugar só, o
[CLAUDE.md](CLAUDE.md). **Leia o `CLAUDE.md` inteiro antes de alterar qualquer
coisa.** Ele vale para todo agente, não só para o Claude Code.

Este arquivo **não** é o bloco de regras que o `/sdd:iniciar` grava no
`AGENTS.md` dos projetos dos usuários. Aquele fica em
`skills/metodologia/templates/bloco-agentes.md`.

## O mínimo, se você só ler isto

1. **Português do Brasil** em tudo: prosa, mensagens dos scripts, comentários, changelog, ADRs.
2. **Sem travessões** (U+2014) na prosa. O `tests/sem-travessoes.sh` confere.
3. **Bash compatível com o 3.2**, sem dependência obrigatória. Mudança em `bin/`, `lib/` ou `scripts/` vem com teste em `tests/rodar-testes.sh`.
4. **Os formatos rastreáveis são contrato público.** Mudar um é versão maior e exige atualizar tudo junto. A lista está no `CLAUDE.md`.
5. **Toda alteração vira versão com tag**, e o changelog e a tag dizem o porquê. Ver a seção "Versões" do `CLAUDE.md` e a [ADR 0018](.agents/adr/0018-toda-alteracao-vira-versao-com-tag.md).
6. **Nunca commit direto em `main`.** `main` só recebe `release/*` e `hotfix/*`.

## Antes de dizer que terminou

```bash
tests/rodar-testes.sh
tests/simular-ciclo.sh
tests/sem-travessoes.sh
shellcheck -x -S warning bin/* scripts/*.sh lib/*.sh tests/*.sh
claude plugin validate .
```

## Onde procurar

| Assunto | Arquivo |
|---|---|
| convenções de manutenção | [CLAUDE.md](CLAUDE.md) |
| como desenvolver, testar e publicar | [CONTRIBUINDO.md](CONTRIBUINDO.md) |
| decisões de desenho e seus motivos | [.agents/adr/](.agents/adr/) |
| o que não entra | [ESCOPO.md](ESCOPO.md) |
| o que cada versão mudou, e por quê | [CHANGELOG.md](CHANGELOG.md) |
| como o plugin funciona por dentro | [docs/referencia/ciclo-de-vida.md](docs/referencia/ciclo-de-vida.md) e [docs/referencia/utilitarios.md](docs/referencia/utilitarios.md) |
