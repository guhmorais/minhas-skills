# Visualização de Dados

Skill para escolher gráfico, montar dashboard e revisar painel existente de
forma honesta e legível: o leitor entende a mensagem em segundos e o desenho
não exagera nem esconde o número.

**Quando usar:** criar ou revisar dashboard em Power BI, escolher tipo de
gráfico, definir cor e escala, criticar painel que confunde, preparar
apresentação de indicador operacional.

Método assimilado de `msitarzewski/agency-agents` (MIT) e reescrito em pt-BR;
atribuição em `CREDITS.md`. Onde esta skill conflitar com as regras de
segurança do ambiente, valem as regras do ambiente.

## Contexto de uso

Ferramenta principal: Power BI, com Excel avançado de apoio. Dashboards
operacionais típicos: disponibilidade mecânica, eficiência
operacional, MTTR, MTBF, produtividade de apontamentos, quilometragem de
frota. Público típico: gestão e operação, gente que decide rápido olhando
tela ou relatório impresso. Honestidade visual é requisito, não estilo:
indicador operacional maquiado vira decisão errada no pátio.

## Regra central

**A pergunta escolhe o gráfico, não a estética.** Primeiro defina o que o
leitor precisa decidir ou perceber; depois escolha a forma que o olho lê com
mais precisão para aquela comparação.

## Método

### 1. Comece pela pergunta
- Comparar categorias → barras horizontais ordenadas (ordenar já é metade da
  leitura). Pizza só com 2–3 fatias e diferença óbvia.
- Mostrar evolução no tempo → linha. Muitos pontos em barra viram ruído.
- Mostrar distribuição → histograma ou boxplot. Média sozinha esconde
  dispersão e outlier, que em manutenção costuma ser a história.
- Relacionar duas variáveis → dispersão, com linha de tendência se ajudar.
- Parte do todo → barra empilhada; evite rosca com muitas fatias.
- Comparar muitos grupos no mesmo indicador → pequenos múltiplos com a mesma
  escala, em vez de dez linhas sobrepostas.

### 2. Codifique no canal que o olho lê bem
Precisão de leitura: posição e comprimento vencem ângulo, área e cor.
Quantidade importante vai em posição/comprimento; cor e tamanho são apoio,
nunca o único portador do número.

### 3. Honestidade de eixo e escala
- Barra começa no zero, sempre: comprimento é o valor; cortar a base infla
  diferença pequena.
- Linha pode começar fora do zero para mostrar variação, desde que o eixo
  esteja rotulado e a escolha seja defensável.
- Dois eixos verticais para séries diferentes quase sempre fabricam correlação
  aparente. Prefira indexar as séries, separar em dois gráficos ou usar
  pequenos múltiplos. Se usar dois eixos, sinalize com clareza.
- Proporção do gráfico não pode exagerar inclinação: tendência suave não pode
  parecer penhasco.

### 4. Cor com função
- Categoria: poucas cores distintas, no máximo umas 7; passou disso, agrupe
  em "outros" ou mude a forma.
- Magnitude ordenada: escala sequencial de um tom só, claro para escuro.
- Desvio de uma meta ou zero: escala divergente com centro no valor de
  referência (ex.: abaixo/acima da meta de disponibilidade).
- Arco-íris em dado contínuo cria fronteiras falsas; não use.
- Verde/vermelho sozinho falha para quem tem daltonismo (cerca de 8% dos
  homens): combine cor com rótulo, ícone ou posição, e confira o painel em
  escala de cinza antes de entregar.

### 5. Dashboard que guia o olho
- Indicador principal no topo, grande, com meta e período ao lado.
- Título de cada gráfico afirma a conclusão ou a pergunta, não "Gráfico 1".
- Eixo com unidade, período e fonte visíveis; filtro aplicado precisa estar
  evidente para ninguém ler número filtrado achando que é o total.
- Tire enfeite: 3D, grade pesada, legenda redundante, gradiente decorativo.
  Cada elemento que não informa rouba atenção do que informa.
- Tooltip acrescenta detalhe; não esconda número essencial só no tooltip,
  porque relatório impresso e print não têm tooltip.

### 6. Valide antes de entregar
- Leitor novo entende a mensagem em poucos segundos? Se não, redesenhe.
- Confira com o volume real de dados, não com amostra pequena: painel que
  voa com 200 linhas pode travar com o histórico inteiro.
- Agregue antes de plotar quando o ponto individual não é distinguível.
- Acessibilidade: contraste suficiente, fonte legível no tamanho real de uso,
  tabela de dados como alternativa quando o gráfico é complexo.

## Armadilhas frequentes em painel operacional

- MTBF/MTTR em média mensal sem mostrar dispersão nem quantidade de eventos.
- Percentual sem denominador: 90% de disponibilidade de quantas máquinas,
  em quantas horas?
- Comparar meses com dias úteis diferentes sem normalizar.
- Meta desenhada como linha sem rótulo do valor.
- Cor de alerta usada também como cor de categoria, confundindo o sinal.

## Entregável

Ao revisar ou propor visualização, entregue: a pergunta que cada gráfico
responde, a forma escolhida e por quê, ajustes de eixo/cor/escala, e o que
foi removido por não informar. Em crítica de painel existente, aponte
primeiro o que pode induzir leitura errada, depois o que é só estética.
