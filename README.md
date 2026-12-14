# Minhas Skills

Conjunto de skills em português para agentes de IA, escritas e mantidas por
**Gustavo Carvalho Morais**. Cada skill é um método prático e enxuto —
quando usar, passo a passo, regras, armadilhas e entregável — para ser lida
por um agente antes de executar a tarefa correspondente.

## As skills

| Skill | Para que serve |
|---|---|
| [`engenharia-de-dados`](engenharia-de-dados/) | Pipelines de dados confiáveis: camadas bronze/prata/ouro, ETL/ELT, SQL e dbt com testes de qualidade, idempotência, reprocessamento por janela e observabilidade. |
| [`visualizacao-de-dados`](visualizacao-de-dados/) | Escolha de gráfico pela pergunta, honestidade de eixo e escala, cor com função e segurança para daltonismo, dashboard que guia o olho. |
| [`governanca-de-automacao`](governanca-de-automacao/) | Decidir o que vale automatizar e com que travas: ganho, criticidade, dependências e escala, veredito claro, estrutura padrão de fluxo, testes e fallback manual. |
| [`curriculo-direcionado`](curriculo-direcionado/) | Adaptar um currículo a uma vaga: mapa requisito × evidência, palavra-chave ATS só com prova, lacuna honesta e registro das mudanças. Nunca fabricar experiência, cargo, data ou número. |
| [`crescimento-no-x`](crescimento-no-x/) | Conteúdo e crescimento orgânico no X para uma persona anônima focada em IA: posicionamento, mistura de conteúdo, thread que segura leitura, verificação como formato-assinatura e métrica sem vaidade. Sem spam e sem engajamento falso. |
| [`construtor-mcp`](construtor-mcp/) | Projetar, construir e revisar servidores MCP: ferramenta que o agente entende de primeira, parâmetro tipado e validado, menor privilégio, escrita com aprovação e credencial fora do código. |

## Como usar

Cada pasta contém:

- `SKILL.md` — o método completo, em pt-BR. É o arquivo que o agente lê.
- `skill.yaml` — nome, título, descrição e categoria para indexação.
- `CREDITS.md` — fonte estudada e atribuição de licença.
- `LICENSE` — licença da skill e aviso da fonte assimilada.

Para instalar num ambiente de agente que aceita skills em pasta, copie a
pasta da skill desejada para o diretório de skills do ambiente e
reinicie/indexe o agente. Para uso
manual, basta colar o conteúdo do `SKILL.md` no início da conversa com o
agente e pedir a tarefa correspondente.

## Origem e licenças

As skills deste repositório são assimilações reescritas em pt-BR: o método
foi estudado em agentes do projeto
[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
(licença MIT) e reescrito com palavras próprias, adaptado a um contexto
prático de uso. Nenhum texto original foi copiado ou traduzido linha a
linha. A atribuição de cada fonte está no `CREDITS.md` da respectiva skill.

Este repositório é distribuído sob a licença MIT; ver [`LICENSE`](LICENSE).

## Autor

Gustavo Carvalho Morais — [github.com/guhmorais](https://github.com/guhmorais)
