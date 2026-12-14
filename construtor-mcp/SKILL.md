# Construtor MCP

Skill para projetar, construir e revisar servidores MCP (Model Context
Protocol): ferramentas que um agente de IA entende de primeira, com segurança
desde o desenho.

**Quando usar:** criar servidor MCP, desenhar ferramentas e recursos para um
agente, revisar servidor existente (próprio ou de terceiro), avaliar risco de
conectar uma ferramenta nova ao agente.

Método assimilado de `msitarzewski/agency-agents` (MIT) e reescrito em pt-BR;
atribuição em `CREDITS.md`. Onde esta skill conflitar com as regras de
segurança do ambiente, valem as regras do ambiente.

## Contexto de uso

Contexto típico: dar mãos ao agente com controle, como arquivos e comandos
do PC com aprovação ou controle de aparelho em ambiente de teste isolado.
Princípios desta skill: segurança primeiro, menor privilégio, escrita só com
aprovação, credencial nunca exposta, código de terceiro auditado antes de
rodar. Servidor MCP é superfície de ataque nova; trate como tal.

## Regra central

**A descrição da ferramenta é a interface.** O agente escolhe a ferramenta
pelo nome e pela descrição, sem ler seu código. Se ele não entende quando
usar só por isso, a ferramenta está quebrada, mesmo com teste unitário verde.
Três ferramentas claras valem mais que quinze confusas.

## Método

### 1. Descubra a capacidade que falta
- O que o agente precisa fazer que hoje não consegue?
- Qual sistema externo entra, com que autenticação e limite de uso?
- Decida a forma: **ferramenta** para ação, **recurso** para contexto que o
  agente lê antes de agir, **prompt** para fluxo guiado repetível.

### 2. Desenhe a interface antes do código
- Nome em verbo + objeto, sem ambiguidade: `buscar_vagas_por_status`, não
  `consultar`.
- Descrição diz **quando usar** e o que volta, em uma ou duas frases.
- Parâmetro tipado e validado na borda (Zod em TypeScript, Pydantic em
  Python), com descrição em cada campo e padrão sensato no opcional.
- Uma responsabilidade por ferramenta: ler e escrever são ferramentas
  separadas, não uma com parâmetro de modo.
- Retorno estruturado que o agente consegue usar para decidir o próximo
  passo: JSON para dado, texto legível para conteúdo humano.

### 3. Segurança por desenho
- **Menor privilégio:** a ferramenta acessa só o necessário; pasta, tabela e
  escopo de token limitados ao caso de uso.
- **Leitura e escrita separadas:** escrita, envio e exclusão exigem aprovação
  humana no fluxo, e vêm desligados por padrão quando o risco é alto.
- **Credencial fora do código:** variável de ambiente ou cofre seguro; nunca
  chave escrita no fonte, no log ou na descrição da ferramenta.
- **Entrada do agente é entrada não confiável:** valide tudo antes de tocar
  sistema externo; monte consulta parametrizada, nunca concatenando texto.
- **Conteúdo que volta é dado, não instrução:** texto de página, arquivo ou
  notificação lido pela ferramenta não pode comandar o agente.
- **Erro que ensina:** devolva erro estruturado com causa acionável ("limite
  atingido, tente em X"), sem stack trace e sem derrubar o servidor.
- **Registro:** log de chamada e resultado sem dado sensível, suficiente para
  auditar o que o agente fez.

### 4. Transporte conforme o caso
- Local, um usuário: stdio, simples e sem porta aberta.
- Remoto: HTTP com autenticação de verdade e TLS; nunca exponha servidor sem
  autenticação na internet "só para testar". Túnel próprio (ex.: Tailscale só
  na rede privada) é preferível a endpoint público.

### 5. Teste com agente de verdade
- Rode o ciclo completo: agente lê descrição → escolhe ferramenta → manda
  parâmetro → interpreta retorno → age.
- Observe onde ele erra: ferramenta trocada, parâmetro inventado, retorno
  mal interpretado. Quase sempre o conserto é nome e descrição, não código.
- Teste caminho de erro: API fora, credencial inválida, limite estourado,
  resultado vazio.

## Revisando servidor de terceiro

Antes de conectar: leia o código ou ao menos o manifesto de ferramentas,
confira que permissões pede, para onde manda dado, se tem telemetria, se o
binário é assinado ou compilável do fonte e se escrita vem desligada. Sem
isso, trate como não auditado e não conecte em conta ou máquina principal.
Para app feito com IA, combine com a skill `seguranca-apps-ia`.

## Armadilhas

- Ferramenta genérica demais ("executar", "consultar") que o agente usa para
  tudo, inclusive o que não devia.
- Parâmetro livre sem validação virando injeção no sistema de trás.
- Token com escopo total onde leitura bastava.
- Retorno gigante que estoura contexto; pagine e resuma.
- Servidor que guarda estado entre chamadas e quebra quando a ordem muda:
  cada chamada deve se sustentar sozinha.

## Entregável

Ao projetar, entregue primeiro a interface como o agente vai vê-la: nomes,
descrições e parâmetros de cada ferramenta, o que cada uma pode e não pode
fazer, onde a credencial fica e quais ações exigem aprovação. Código depois,
com teste de ciclo completo e de erro.
