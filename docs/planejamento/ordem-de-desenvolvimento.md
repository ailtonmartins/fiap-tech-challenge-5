# Vaga de Volta — Ordem de desenvolvimento

[Plano geral](hackathon-fase-5.md) · [Contratos HTTP e Kafka](../contratos/http-e-kafka.md) · [Frontend](frontend.md)

**Proposta de execução de 23/12/2026.** Começar com o ambiente e o simulador. Filas e Agendamentos podem avançar em paralelo assim que os exemplos de entrada estiverem definidos. Ofertas integra os dois. Notificações pode ser desenvolvido com mensagens simuladas antes da integração final.

```mermaid
flowchart TD
    I["0 · Ambiente e contratos"] --> S["1 · Simulador SUS"]
    S --> F["2 · Filas"]
    S --> A["3 · Agendamentos"]
    F --> O["4 · Ofertas"]
    A --> O
    O --> N["5 · Notificações"]
    N --> T["6 · Validação integrada"]
    T --> E["7 · Entrega FIAP"]
    I -.-> UI["Frontend com dados simulados"]
    UI -.-> T
```

## Sequência e critérios de saída

Os dias são estimativas de esforço sequencial de backend e infraestrutura. A soma de **20 dias úteis** inclui a preparação da entrega. O calendário depende da disponibilidade da equipe e do prazo da FIAP. O frontend é complementar e requer capacidade em paralelo.

| Etapa | Esforço | Complexidade | Trabalho e evidência de conclusão |
|---|---:|---|---|
| 0 · Infraestrutura | 2 dias | Média | Subir Kafka e cinco instâncias PostgreSQL no Compose. Preparar projetos Spring Boot, migrações, OpenAPI, segurança, CI e saúde. Demonstrar isolamento das credenciais e reinício preservando volumes. |
| 1 · `sus-simulator-service` | 2 dias | Baixa | B14–B15. Publicar pacientes, unidades, profissionais, especialidades, agendas e encaminhamentos fictícios. Validar referências e repetir uma importação sem duplicar ou sobrescrever uma troca. |
| 2 · `waiting-list-service` | 3 dias | Média | B0, B1, B8. Registrar unidades, canais, encaminhamento e prioridade regulada. Testar FIFO dentro da prioridade, incompatibilidade e bloqueio concorrente do mesmo inscrito. |
| 3 · `appointment-service` | 3 dias | Alta | B2, B5, B11–B13. Importar agenda, controlar preparo e cancelar. Publicar VagaLiberada pela outbox. Consumir SolicitarReserva e produzir um único resultado. Com 20 tentativas concorrentes, provar reserva ativa única. |
| 4 · `offer-service` | 4 dias | Muito alta | B3–B6, B10, B11, B16. Selecionar e bloquear candidato, emitir oferta, controlar token, prazo, recusa e expiração. Orquestrar Saga e projeções CQRS. Demonstrar confirmação, rejeição e cascata com duas antecipações. |
| 5 · `notification-service` | 2 dias | Média | B7–B9. Consumir OfertaCriada, simular WhatsApp, SMS e e-mail, respeitar preferências e interromper após sucesso. Quando todos falharem, registrar ocorrência e convocar o próximo uma única vez. |
| 6 · Integração | 2 dias | Alta | I2–I4. Testar recuperação após indisponibilidade, Kafka duplicado, DLT e reconciliação. Conferir métricas, histórico, autorização e cenários do frontend disponível. |
| 7 · Documentação e apresentação | 2 dias | Média | Executar em ambiente limpo, revisar o relatório, gravar pitch e MVP com até oito minutos cada, testar links públicos e preparar o arquivo de submissão. |

## Distribuição sugerida em sprints

Esta distribuição detalha a ordem de implementação, sem substituir as metas do [plano geral](hackathon-fase-5.md). Uma história que cruza serviços pode começar com um contrato simulado e só terminar no teste integrado.

| Sprint | Backend e infraestrutura | Frontend em paralelo | Marco |
|---|---|---|---|
| 1 · dias 1–5 | Ambiente, simulador e início de Filas | Estrutura, acesso e inscrição | Importar cenário repetidamente e consultar a fila de exemplo. |
| 2 · dias 6–10 | Finalizar Filas e Agendamentos | Fila, agenda e cancelamento | Cancelar, observar o evento e testar reserva com comando simulado. |
| 3 · dias 11–15 | Ofertas e início de Notificações | Respostas e preparo | Acompanhar o aceite até o resultado e a liberação seguinte. |
| 4 · dias 16–20 | Concluir Notificações, integrar e entregar | Indicadores, histórico e ajustes | Demonstrar falha de canais, cascata e recuperação. Reservar os dois últimos dias para entrega. |

## Estrutura sugerida

```text
fiap-tech-challenge-5/
├── backend/
│   ├── sus-simulator-service/
│   ├── waiting-list-service/
│   ├── appointment-service/
│   ├── offer-service/
│   └── notification-service/
├── frontend/
├── infraestrutura/
│   ├── docker-compose.yml
│   ├── kafka/
│   ├── postgres/
│   └── observabilidade/
├── docs/
│   ├── planejamento/
│   ├── arquitetura/
│   └── contratos/
├── ui-ux/
├── .github/workflows/
└── README.md
```

## Pronto para integrar

- Versionar exemplos de sucesso e erro junto do contrato. Conferir os mesmos exemplos no produtor e no consumidor antes da integração.
- Usar Spring Data JPA, Hibernate e JDBC. Executar cada método transacional síncrono em executor limitado fora das threads de eventos do WebFlux. Adotar Flyway para migrações independentes como proposta técnica.
- Incluir testes de domínio, integração com Testcontainers, acesso por unidade e titular, Actuator, Micrometer e rastreamento desde o primeiro serviço. Manter tokens, contatos e dados clínicos fora dos logs.
- Automatizar build e testes na CI. Condicionar eventual implantação ao ambiente definido pela equipe. Documentar como subir, testar e restaurar a base sintética.
