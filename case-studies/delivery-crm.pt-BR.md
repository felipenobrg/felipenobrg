# Delivery CRM: mais de R$ 1 milhão vendido pela IA em um fluxo 100% automatizado

**Felipe Nóbrega — Engenharia de Software / IA Aplicada** · [Perfil profissional](https://www.felipenobrega.com.br/felipe-nobrega) · [English](delivery-crm.md)

**A IA do CRM Delivery vendeu mais de R$ 1 milhão em um fluxo de vendas 100% automatizado.** A fotografia de produção abaixo registra aproximadamente R$ 1,76 milhão em vendas pagas/finalizadas de origem IA.

## Contexto e meu papel

Este CRM de um cliente conecta atendimento comercial a dados de catálogo, clientes e pedidos. O desafio de engenharia é transformar uma solicitação em um fluxo operacional válido, com regras de negócio e permissões explícitas.

Pela Nóbrega.dev, meu trabalho abrange requisitos, arquitetura, modelagem de dados, implementação backend/frontend, integrações, testes e evolução em produção.

## Decisões de engenharia

- **Respostas apoiadas nos dados do negócio.** RAG com PostgreSQL/pgvector recupera informações relevantes; 19 ferramentas de IA conectam o assistente aos fluxos de catálogo e pedidos.
- **Validação no backend.** Permissões, regras de negócio e estado persistido governam as ações. O texto gerado não substitui essas verificações.
- **Confirmação e deduplicação dos efeitos.** Confirmação do cliente, validação de estado e idempotência ajudam a evitar ações duplicadas em solicitações repetidas.
- **Revisão humana disponível.** O fluxo permite passagem para uma pessoa quando o sistema não consegue concluir a solicitação com segurança.
- **Trabalho assíncrono e qualidade conversacional avaliados separadamente.** Filas, webhooks, visibilidade operacional e cenários de avaliação tratam problemas distintos.

## Evidência de produção

Fotografia verificada em **8 de dezembro de 2026**:

| Medida | Valor observado |
|---|---:|
| Vendas pagas/finalizadas na plataforma CRM | Aproximadamente R$2,01 milhões |
| Vendas pagas/finalizadas de origem no canal IA | Aproximadamente R$1,76 milhão |
| Pedidos de origem IA nessa fotografia | 13.273 |

Pedidos cancelados foram excluídos. Os valores representam transações na plataforma do cliente, e não minha receita pessoal. O fluxo de vendas da IA é 100% automatizado, conforme minha confirmação em 20 de dezembro de 2026; a passagem para uma pessoa permanece disponível para exceções. Os totais acima são uma fotografia datada das transações e não uma medição de aumento causal nas vendas provocado pela IA.

## Referência pública executável

[LLM Workflow Reliability Demo](https://github.com/felipenobrg/llm-workflow-reliability-demo) é uma referência independente em Python/FastAPI, com seis cenários sintéticos e 26 testes automatizados. Permite inspecionar escopo de tenant, ferramentas tipadas, confirmação, idempotência durável e resultados incertos.

A referência usa dados fictícios e propostas roteirizadas, sem chamadas reais a LLMs, pagamentos ou mensagens. Ilustra conceitos de engenharia; não é o código do cliente, um benchmark de produção ou uma reprodução dos valores da tabela.

## O que posso explicar em uma entrevista

1. Como uma solicitação de negócio se transforma em contrato de ferramenta e validação backend.
2. Por que confirmação e idempotência resolvem problemas diferentes.
3. Em que ponto as tentativas param e a revisão humana se torna necessária.
4. Como avaliar o texto do assistente separadamente das regras determinísticas de negócio.

Código do cliente e registros de clientes permanecem privados. Este case utiliza informações agregadas e minha confirmação sobre o fluxo de vendas automatizado.

[Experiência profissional e contato](https://www.felipenobrega.com.br/felipe-nobrega) · [LinkedIn](https://www.linkedin.com/in/felipenobrg/)
