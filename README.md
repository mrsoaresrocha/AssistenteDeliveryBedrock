# AssistenteDeliveryBedrock
Desafio Bootcamp Dio
# 🛵 Assistente de Delivery Inteligente com AWS Step Functions e Amazon Bedrock

![AWS Step Functions](https://img.shields.io/badge/AWS-Step%20Functions-orange?logo=amazon-aws)
![Amazon Bedrock](https://img.shields.io/badge/Amazon-Bedrock-blue?logo=amazon-aws)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-green)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

Projeto desenvolvido como parte do Desafio Prático da **DIO (Digital Innovation One)**, focado em criar um fluxo de orquestração de pedidos de delivery utilizando o **AWS Step Functions** para coordenação de tarefas e o **Amazon Bedrock** para geração de mensagens personalizadas e recomendações aos clientes via IA Generativa.

---

## 📌 Visão Geral do Projeto

O objetivo deste projeto é demonstrar a automação e orquestração end-to-end de um processo de delivery serverless. O fluxo trata desde a entrada do pedido, validação de dados, processamento de pagamento simulado, até a notificação paralela à cozinha/cliente e conclusão da entrega.

Para elevar a experiência do cliente, o fluxo integra o **Amazon Bedrock (Claude 3 Haiku)** no meio do processo para analisar os itens comprados e gerar, em tempo real, uma mensagem amigável de confirmação com sugestão personalizada para a próxima compra.

---

## 📐 Arquitetura da Solução

O diagrama abaixo ilustra o fluxo de trabalho orquestrado pela máquina de estado do AWS Step Functions:
