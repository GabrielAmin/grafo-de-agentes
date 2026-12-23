# Grafo de agentes

Skill para o [Claude Code](https://claude.com/claude-code): um método para construir um sistema grande com vários agentes especializados sem que eles se atropelem.

A ideia central: **agentes não conversam entre si. Conversam com um contrato escrito e com o Maestro.** Cada agente é dono de pastas, não de assuntos, e nenhum relato de agente vale como prova.

## Instalar

```bash
git clone https://github.com/GabrielAmin/grafo-de-agentes ~/.claude/skills/grafo-de-agentes
```

Depois, no Claude Code, digite `/grafo-de-agentes` seguido do que quer construir.

## O que tem aqui

- `SKILL.md`: o método (papéis, fases, regras do Maestro, armadilhas).
- `modelos/`: esqueleto do contrato e os briefs de construtor, revisor e percurso real.

São só arquivos de texto. A skill não roda nenhum programa, não acessa a rede e não coleta nada.

## Licença

MIT. Veja `LICENSE`.
