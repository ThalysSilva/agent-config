# agent-config

Repositório com instruções, prompts e convenções de workflow reutilizáveis para desenvolvimento assistido por agentes de IA.

## Objetivo

Centralizar configurações e padrões que quero reutilizar em diferentes projetos e ferramentas, evitando repetir manualmente instruções de trabalho para cada agente.

## Conteúdo

- `AGENTS.md`: instruções globais e comandos semânticos para uso com agentes de IA.
- Outros prompts, templates e convenções podem ser adicionados conforme surgirem necessidades recorrentes.

## Exemplos de uso

O `AGENTS.md` define comandos de trabalho como:

- `help`
- `commit`
- `review`
- `review-develop`
- `review-main`
- `checkpoint`
- `sync`
- `describe-mr`
- `describe-mr-develop`
- `describe-mr-main`

Esses comandos servem para padronizar tarefas recorrentes, como:

- criar commits organizados;
- revisar branches;
- gerar descrições de merge request;
- registrar checkpoints;
- comparar branches com repositórios remotos.

## Filosofia

A configuração deste repositório busca:

- reduzir atrito em fluxos repetitivos;
- manter histórico Git mais limpo;
- preservar segurança em operações sensíveis;
- tornar o trabalho com agentes mais previsível e consistente;
- evitar automações excessivas que escondam decisões importantes.

## Evolução

Este repositório deve crescer conforme surgirem padrões realmente reutilizáveis no uso diário.  
A ideia não é antecipar todas as possibilidades, mas consolidar práticas que já se provaram úteis.