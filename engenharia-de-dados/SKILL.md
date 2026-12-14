# Engenharia de Dados

Skill para projetar, construir e revisar pipelines de dados confiáveis: da
coleta à tabela pronta para BI, com qualidade verificada em cada etapa.

**Quando usar:** desenhar pipeline ETL/ELT, modelar camadas de dados
(bronze/prata/ouro), escrever ou revisar SQL e transformações com dbt,
planejar ingestão para BigQuery/GCP, investigar dado errado ou atrasado em
dashboard, estudar para vaga de dados e montar projeto de portfólio.

Método assimilado de `msitarzewski/agency-agents` (MIT) e reescrito em pt-BR;
atribuição em `CREDITS.md`. Onde esta skill conflitar com as regras de
segurança do ambiente, valem as regras do ambiente.

## Contexto de uso

Contexto típico: transição de operação/PCM e gestão de frota para Dados, BI,
IA aplicada e Automação. Base frequente: Power BI, Excel avançado e Power
Query; SQL e Python em evolução. GCP/BigQuery, dbt e nuvem gratuita podem
entrar como trilha de estudo e experimento. Não declare senioridade,
certificação ou experiência não confirmada: ao apresentar projeto ou estudo,
separe o que já foi feito do que está em aprendizado. Experiência operacional
(disponibilidade mecânica, MTTR, MTBF, eficiência de frota) é repertório de
domínio — use como exemplo e caso de uso, sem transformar em título de
engenharia de dados.

## Regra central

**Pipeline bom é o que pode rodar de novo sem estragar nada e avisa quando
quebra.** Idempotência e observabilidade valem mais que esperteza: dado
errado em silêncio é pior que pipeline parado com alerta.

## Método

### 1. Entenda a fonte antes de escrever código
- Perfil da fonte: volume, frequência de atualização, chave primária,
  campos que podem vir nulos, formato de data e moeda, quem é o dono.
- Contrato esperado: esquema, prazo de atualização (SLA), quem consome.
- Decida carga completa ou incremental pelo volume e pela frequência;
  incremental só com chave e critério de versão confiáveis.

### 2. Separe em camadas
- **Bronze:** dado bruto, como veio, só acrescentando metadados de ingestão
  (quando chegou, de onde veio, qual arquivo/lote). Nunca corrija na bronze.
- **Prata:** limpeza, deduplicação, tipos padronizados, nulos tratados por
  regra explícita campo a campo. É a camada que pode ser cruzada entre temas.
- **Ouro:** agregação pronta para a pergunta do negócio, otimizada para
  leitura (dashboard, relatório). Quem consome lê da ouro, não da bronze.

Projeto pequeno não precisa das três camadas físicas, mas precisa da
separação lógica: bruto preservado, limpeza reproduzível, saída documentada.

### 3. Transformação com teste junto
- Cada modelo nasce com testes: chave única e não nula, relacionamento com
  dimensão, faixa de valor plausível, recência (dado chegou no prazo?).
- Em dbt, declare contrato e testes no `schema.yml` do modelo; em SQL solto
  ou Power Query, deixe as verificações como consultas de conferência salvas.
- Nulo é decisão, não acidente: para cada campo importante, defina se nulo
  reprova a linha, vira categoria "não informado" ou é preenchido — e anote.

### 4. Idempotência e reprocessamento
- Rodar duas vezes produz o mesmo resultado: sem duplicar, sem apagar o que
  está fora da janela reprocessada.
- Reprocesse por janela explícita de datas, inclusive dias sem movimento —
  dia vazio também é resultado e precisa aparecer zerado, não sumir.
- Versão de registro vem da fonte (número que só cresce), não do horário de
  chegada: evento atrasado não pode sobrescrever dado mais novo.
- Conflito de mesmo registro com conteúdo diferente: pare e investigue ou
  isole em quarentena; nunca invente uma ordem para desempatar.

### 5. Observabilidade mínima
- Registre cada execução: quando, quantas linhas entraram e saíram, duração,
  sucesso ou falha e causa curta.
- Alerte por atraso (freshness), queda brusca de volume e mudança de esquema
  da fonte. Mudança de esquema alerta, nunca corrompe em silêncio.
- Linhagem rastreável: qualquer número do dashboard precisa poder voltar até
  a fonte em poucos passos.

## Escolhas práticas para o nível e as ferramentas disponíveis

- **Comece pelo que já é dominado:** Power Query para limpeza recorrente,
  SQL para transformação declarativa, Python para coleta e automação pontual.
- **BigQuery/GCP:** bom terreno de estudo e portfólio; particione por data,
  evite `SELECT *` em tabela grande e confira custo antes de consulta pesada.
- **dbt:** entra quando houver mais de uma transformação encadeada; o ganho é
  teste, documentação e linhagem, não só organizar SQL.
- **Oracle Always Free:** serve para experimento e serviço pessoal pequeno;
  não é onde dado sensível de empresa deve morar.
- **Streaming (Kafka etc.):** só quando o atraso de minutos realmente dói.
  Para a maioria dos casos, lote de hora em hora ou diário resolve com
  muito menos peças para manter.

## Armadilhas

- Transformar em cima do bruto e perder a capacidade de reprocessar.
- Deduplicar por horário de chegada em vez de chave + versão da fonte.
- Média que esconde distribuição; total que mistura períodos diferentes.
- Esquema que muda na fonte e o pipeline "continua rodando" errado.
- Otimizar performance antes de garantir corretude e teste.
- Prometer tempo real quando o processo de origem atualiza uma vez ao dia.

## Entregável

Ao projetar ou revisar um pipeline, entregue: desenho das camadas e fluxo,
contrato de entrada e saída, testes de qualidade previstos, estratégia de
reprocessamento, monitoramento/alerta e custo estimado de execução. Em estudo
ou portfólio, entregue também o que foi aprendido e o que falta praticar —
sem inflar o nível.
