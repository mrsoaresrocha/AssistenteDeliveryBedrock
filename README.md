# Assistente de Delivery Serverless com AWS Step Functions e Amazon Bedrock

![AWS Step Functions](https://img.shields.io/badge/AWS-Step%20Functions-FF9900?style=flat-square)
![Amazon Bedrock](https://img.shields.io/badge/AWS-Bedrock-232F3E?style=flat-square)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-2E7D32?style=flat-square)

Laboratório do Bootcamp DIO para modelar e orquestrar um processo de delivery com serviços gerenciados da AWS. A proposta integra automação de processos e IA generativa para recomendações personalizadas.

## Arquitetura

![Diagrama da máquina de estados do AWS Step Functions](stepfunctions_graph.png)

O fluxo definido em [asl.json](asl.json) utiliza Amazon States Language (ASL).

| Etapa | Finalidade |
| --- | --- |
| ValidarPedido | Validar a entrada do pedido. |
| VerificarEstoqueEValidade | Decisão sobre a continuidade do fluxo. |
| ProcessarPagamento | Processamento de pagamento simulado. |
| PagamentoAprovado? | Encaminhar o pedido aprovado ou tratar falha. |
| GerarRecomendacaoBedrock | Integração com Amazon Bedrock para recomendação. |
| NotificarCozinhaEDelivery | Executar notificações em paralelo. |
| AguardarEntrega / FinalizarPedido | Simular a conclusão da entrega. |

Estados de falha: `PedidoRecusado` e `FalhaNoPagamento`.

## Como explorar

1. Examine a definição [asl.json](asl.json) e o diagrama.
2. Em uma conta AWS de laboratório, valide a definição de máquina de estados no AWS Step Functions.
3. Configure os recursos e permissões referenciados na definição para o seu ambiente antes de executar.
4. Valide cenários de pedido aprovado, estoque inválido e falha de pagamento.

O repositório contém a definição da máquina de estados e o diagrama; não inclui uma infraestrutura completa de provisionamento nem comprovação de execução em produção.

## Segurança e resiliência

- Utilizar IAM com permissões mínimas e evitar credenciais no código.
- Usar pedidos fictícios e evitar enviar dados pessoais ao modelo de IA.
- Considerar retries, timeouts, tratamento de exceções e monitoramento com CloudWatch.
- Avaliar custos de transições e chamadas ao Bedrock antes dos testes.

## Evoluções propostas

- Infraestrutura como código.
- Testes de integração com entradas simuladas.
- Alarmes, métricas e rastreamento de falhas.

**Autor:** Marcelo Rocha · [Portfólio](https://github.com/mrsoaresrocha)
