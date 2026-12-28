# claude-fabrica

Minha configuração do Claude Code. Funciona em qualquer máquina e com qualquer conta.

## Instalar

```bash
claude update
claude plugin marketplace add SEU_USUARIO/claude-fabrica
claude plugin install fabrica@jackson-fabrica
```

Se o repositório for privado, a máquina precisa ter acesso a ele pelo git.

## Usar

```bash
claude --model fable --fallback-model opus --effort max
```

O orquestrador usa o Fable se a conta tiver acesso. Se não tiver, cai para o Opus. Executores e revisor usam sempre o Opus.

Para encurtar, coloque no `~/.zshrc` ou `~/.bashrc`:

```bash
alias fabrica='claude --model fable --fallback-model opus --effort max'
```

Dentro da sessão: `/fabrica:fabrica-de-software <o que construir>`

## Atualizar

```bash
claude plugin marketplace update jackson-fabrica
claude plugin update fabrica@jackson-fabrica
```

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `skills/fabrica-de-software/SKILL.md` | Fluxo com orquestrador, executores e revisor |
| `regras.md` | Regras de código carregadas no início de toda sessão |
| `hooks/hooks.json` | Carrega o `regras.md` |

## Testar sem instalar

```bash
claude --plugin-dir ./claude-fabrica
```
# code-builder
