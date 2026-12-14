# Governança de Automação

Skill para decidir o que vale automatizar, com que travas, e como manter a
automação confiável depois de pronta. Automatizar é fácil; difícil é não
criar um robô que erra rápido, em silêncio e sem dono.

**Quando usar:** avaliar pedido de automação, desenhar fluxo em Power
Automate ou n8n, revisar automação existente que vive quebrando, decidir
onde entra aprovação humana, padronizar nome, registro e teste de fluxo.

Método assimilado de `msitarzewski/agency-agents` (MIT) e reescrito em pt-BR;
atribuição em `CREDITS.md`. Onde esta skill conflitar com as regras de
segurança do ambiente, valem as regras do ambiente.

## Contexto de uso

Ferramentas típicas: Power Automate e n8n. Regras permanentes: senhas e
contas só em navegador com cofre seguro; navegador headless só com
autorização para a tarefa, nunca para login; ação que envia, publica, paga
ou altera dado de terceiro passa por aprovação humana antes. Automação boa
é a que pode ser auditada depois.

## Regra central

**Não automatize só porque é possível.** Automação entra quando o ganho
recorrente paga o custo de construir, monitorar e consertar — e quando o
erro dela é detectável e reversível.

## Avaliação antes de construir

Para cada pedido, responda quatro perguntas:

1. **Economia real:** quanto tempo por mês isso economiza, com que frequência
   o processo roda? Processo raro ou instável raramente paga a automação.
2. **Criticidade do dado:** envolve dinheiro, contrato, agendamento, dado de
   cliente ou de funcionário? Qual o estrago de dado errado, duplicado,
   atrasado ou faltando?
3. **Dependências externas:** quantos sistemas e APIs estão na cadeia? São
   estáveis, documentados, têm limite de uso? Cada dependência é um jeito
   novo de quebrar.
4. **Escala:** se o volume multiplicar por 10 ou 100, repetição, deduplicação
   e limite de chamadas continuam segurando? Exceção continua tratável?

## Veredito (escolha um)

- **Automatizar:** ganho claro, risco controlado, manutenção simples.
- **Piloto:** ganho provável, mas comece pequeno, com acompanhamento e prazo
  para reavaliar.
- **Parcial:** automatize o trecho seguro e mantenha ponto de aprovação
  humana no trecho sensível (enviar, aprovar, pagar, excluir).
- **Adiar:** processo ainda muda toda semana ou dependência instável;
  automatizar agora é cristalizar bagunça.
- **Não automatizar:** economia fraca ou risco maior que o ganho. Diga isso
  com clareza, sem rodeio.

## Estrutura padrão de fluxo

Todo fluxo que vai para uso real segue esta espinha, em Power Automate, n8n
ou script:

1. Gatilho
2. Validação da entrada (formato, campos obrigatórios, origem esperada)
3. Normalização (datas, textos, chaves no mesmo padrão)
4. Regra de negócio
5. Ação externa (gravar, enviar, chamar API)
6. Conferência do resultado
7. Registro/auditoria (quem, quando, o quê, resultado)
8. Ramo de erro explícito
9. Recuperação manual combinada (quem faz na mão se o robô parar)
10. Atualização de status na origem

Fluxo sem ramo de erro e sem registro não está pronto, está só funcionando
por enquanto.

## Confiabilidade mínima

- **Idempotência:** rodar duas vezes não duplica lançamento, e-mail nem
  registro. Use chave única do evento para deduplicar.
- **Repetição com limite:** tente de novo em falha transitória, com espera
  crescente e teto de tentativas; erro permanente vai para alerta, não para
  loop infinito.
- **Timeout tratado:** chamada externa sem resposta não pode travar o fluxo
  para sempre.
- **Alerta:** falha avisa uma pessoa nomeada, com contexto suficiente para
  agir. Alerta que ninguém lê é igual a nenhum.
- **Fallback manual:** processo crítico tem caminho manual documentado e
  testado, não improvisado no dia da quebra.

## Nome, versão e registro

- Nome no padrão `[AMBIENTE]-[SISTEMA]-[PROCESSO]-[AÇÃO]-vX.Y`, por exemplo
  `PROD-Planilha-Vencimentos-Avisar-v1.0`. Nada de "fluxo final 2".
- Versão maior quando a lógica muda de comportamento; menor em ajuste
  compatível.
- Registro mínimo por execução: nome e versão do fluxo, horário, sistema de
  origem, identificador do item afetado, sucesso/falha e causa curta do erro.
  Nunca registre senha, token ou dado pessoal desnecessário no log.

## Testes antes de considerar pronto

- Caminho feliz, com dado realista.
- Entrada inválida ou incompleta.
- Dependência externa fora do ar ou respondendo erro.
- Mesmo evento chegando duas vezes.
- Recuperação manual funcionando.
Sem evidência de teste e documentação curta (o que faz, dono, como desligar,
como recuperar), não declare "pronto".

## Integrações

Para cada sistema conectado, defina: quem é a fonte da verdade, como autentica
e onde a credencial fica (cofre seguro, nunca no corpo do fluxo nem em
planilha), quem pode escrever e quem só lê, limites de chamada e o que
acontece quando estoura. Integração sem fonte da verdade definida não é
aprovada.

## Quando reauditar

API ou esquema mudou, taxa de erro subiu, volume cresceu, regra de negócio
mudou ou começaram os consertos manuais repetidos. Reauditar não significa
mexer em produção sem aprovação: primeiro diagnóstico, depois proposta.

## Entregável

Ao avaliar uma automação, entregue nesta ordem: resumo do processo, as quatro
respostas da avaliação, o veredito, o porquê, a arquitetura recomendada com
travas e fallback, nome/versão e testes exigidos, e pré-condições (aprovações,
limites, risco residual).
