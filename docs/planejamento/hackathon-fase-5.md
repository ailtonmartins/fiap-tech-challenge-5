# Fase 5 | Vaga de Volta

**Escolha confirmada em 18/12/2026.** O usuário selecionou a opção A, Vaga de Volta, para reaproveitar automaticamente vagas de consultas canceladas no SUS.

**Plano original aprovado em 20/12/2026.** O usuário confirmou a decisão 15 e aceitou as recomendações apresentadas até esta data. As 15 decisões orientam o desenvolvimento. As 17 histórias de Backend e 4 de Infraestrutura estão planejadas, sem execução iniciada. A estimativa de quatro sprints depende da disponibilidade da equipe e do prazo oficial.

**Ampliação de escopo em 20/12/2026.** O pedido de planejamento do frontend acrescenta 10 histórias e 36 referências visuais ao plano original. A FIAP dispensa frontend. A entrega do backend, dos vídeos e do relatório permanece independente da implementação visual.

[Plano de frontend](frontend.md) · [Mapa de telas](../../ui-ux/mapa-de-telas.md) · [Roteiro do protótipo](../../ui-ux/README.md)

![Telas previstas por sprint e público](telas-por-sprint.png)

- [Ordem de desenvolvimento dos serviços](../planejamento/ordem-de-desenvolvimento.md)
- [Contratos HTTP e Kafka com exemplos JSON](../contratos/http-e-kafka.md)

**Primeira entrega verificável.** Subir os cinco serviços, cada um com PostgreSQL próprio, e o Kafka. Importar duas vezes o mesmo cenário sem duplicações e demonstrar a ordem da fila para duas unidades. Conferir o isolamento das bases antes de integrar a confirmação distribuída.

## 1. Resumo da demanda

Uma consulta de amanhã foi cancelada. A unidade consegue oferecê-la a quem já espera, passar ao próximo se o convite vencer e provar que só uma pessoa ficou com o horário? Essa é a demonstração proposta para o hackathon.

**Enunciado.** Hackaton-9ADJT.pdf (enunciado fornecido pela FIAP), pp. 2–4, pede inovação para otimizar o atendimento no SUS, MVP de backend e arquitetura, equipe de até cinco pessoas e permite qualquer linguagem ou ferramenta. As ideias listadas são exemplos. As páginas 4–6 definem entrega e avaliação. As sugestões de organização das páginas 6–9 são opcionais. A grade Webflux Warrior fornecida na conversa orienta as escolhas técnicas. O PDF não informa prazo.

**Evidência e limite.** A [Prefeitura de Ubatuba](https://www.ubatuba.sp.gov.br/noticias/absenteismosaude08dez26/) registrou 1.614 faltas em 5.523 agendamentos em novembro de 2026 (29,2%) e descreve a comunicação da desistência à UBS para redistribuir vagas. É um dado municipal. Só um cancelamento conhecido antes do horário aciona este MVP. Uma falta descoberta na hora não entra na conta de vagas recuperáveis.

**Hipótese de valor.** A equipe da unidade acompanha uma sequência de ofertas sem conferir manualmente cada prazo. O paciente pode aceitar uma antecipação ou permanecer na fila. O [Confirma Vitória](https://m.vitoria.es.gov.br/noticias/confirma-vitoria-11-unidades-de-saude-tem-reducao-de-faltas-as-consultas-27665) já exemplifica reaproveitamento. O diferencial a demonstrar é a combinação de oferta temporária, preservação da ordem e histórico verificável de cada tentativa. Evitar alegações de ineditismo nacional.

**Decisão 1 aprovada em 19/12/2026 — opção B.** A regulação médica atribui a prioridade clínica. O sistema ordena os pacientes elegíveis da maior para a menor prioridade. Em cada nível, quem entrou primeiro na fila recebe a oferta primeiro (FIFO).

**Decisão 2 aprovada em 19/12/2026 — opção C.** O prazo de resposta é configurável e varia conforme o tempo restante até o atendimento. Ao expirar, a oferta passa automaticamente ao próximo elegível.

| Tempo restante ao criar cada oferta | Prazo de resposta |
|---|---|
| Mais de 48 h | 4 h |
| De 24 h até 48 h, inclusive | 2 h |
| De 6 h até menos de 24 h | 30 min |
| Mais de zero e menos de 6 h | 10 min |

**Convenção para os testes.** Em exatamente 24 h, aplicar 2 h para eliminar a sobreposição entre faixas. Fixar o vencimento na criação de cada oferta, limitado ao início do atendimento. Recalcular o prazo para cada novo destinatário.

**Decisão 3 aprovada em 19/12/2026 — opção A.** Recusar uma oferta ou deixar o prazo vencer mantém a prioridade clínica e a ordem original de entrada do paciente. A vaga segue para o próximo elegível. O paciente continua elegível para outras vagas, sem penalidade. Registrar recusa e expiração como motivos distintos no histórico.

**Decisão 4 aprovada em 19/12/2026 — opção C.** No cadastro, o paciente escolhe em quais unidades aceita atendimento. Antes de ordenar a fila por prioridade e ordem de entrada, considerar apenas quem autorizou a unidade da vaga e tem encaminhamento ou pedido compatível com o procedimento.

**Decisão 5 aprovada em 19/12/2026 — opção C.** O MVP inclui um microsserviço de notificações com envio simulado de e-mail, SMS e WhatsApp.

**Decisão 6 aprovada em 19/12/2026 — opção C.** Tentar primeiro o canal preferencial do paciente. Somente em caso de falha de envio, tentar os demais canais autorizados, um por vez, até o primeiro sucesso. A ausência de resposta do paciente não caracteriza falha de envio.

**Decisão 7 aprovada em 19/12/2026 — opção C.** Se todos os canais autorizados falharem, registrar a ocorrência para a unidade responsável e encerrar a oferta ativa por falha de entrega. Chamar imediatamente o próximo elegível para a vaga, preservando a prioridade e a ordem de entrada do paciente anterior para outras vagas. Distinguir esse motivo de recusa e expiração.

**Decisão 8 aprovada em 19/12/2026 — opção C.** O paciente pode aceitar ou recusar por link individual com token temporário de uso único. Um atendente autenticado e autorizado da unidade da vaga também pode registrar a resposta do paciente.

**Decisão 9 aprovada em 19/12/2026 — opção C.** Ao aceitar uma antecipação para o mesmo procedimento, o paciente confirma a nova consulta e o sistema cancela automaticamente a reserva original. O horário liberado é oferecido ao próximo elegível pelas mesmas regras. A sequência termina quando alguém sem reserva anterior aceita ou quando não há mais candidatos elegíveis. Nesse último caso, a vaga fica livre e a unidade é avisada.

**Cenário de aceite proposto.** Uma desistência libera o dia 10. Ana troca o dia 15 pelo dia 10. Bruno troca o dia 22 pelo dia 15. Carla, que aguardava sem reserva, aceita o dia 22. Conferir três reservas finais, duas antecipações e uma pessoa a mais com consulta marcada. A sequência começa com uma única desistência.

**Decisão 10 aprovada em 19/12/2026 — opção B.** O MVP abrange consultas médicas e exames. Aplicar as regras de fila, oferta e antecipação aos dois tipos. Uma vaga de exame exige pedido compatível com o exame específico. A troca só pode liberar a reserva do mesmo procedimento. Cirurgias e demais procedimentos ficam fora do MVP.

**Decisão 11 aprovada em 19/12/2026 — opção C.** A unidade configura por exame a necessidade de preparo, a antecedência mínima e as orientações. Para exames com preparo, validar a antecedência na oferta e no aceite, apresentar as orientações antes da decisão e exigir confirmação explícita do paciente para aceitar. O atendente pode registrar a confirmação dada pelo paciente. A unidade responde pelo conteúdo clínico. Usar dados fictícios na demonstração.

**Regra para conciliar os prazos das decisões 2 e 11.** Usar o primeiro limite entre o vencimento normal e o início do exame menos a antecedência mínima. Não emitir oferta sem tempo útil de resposta. Exemplo fictício para teste — exame às 14h, antecedência de 2h e oferta às 11h55. O prazo normal de 10 minutos termina às 12h05, mas o limite de preparo antecipa o vencimento para 12h. A partir das 12h, rejeitar o aceite e preservar a reserva anterior.

**Decisão 12 aprovada em 19/12/2026 — opção C.** Um microsserviço simulador do SUS fornecerá dados exclusivamente fictícios de pacientes, unidades, profissionais, agendas e encaminhamentos por APIs. Os contratos são próprios do projeto.

**Decisão 13 aprovada em 19/12/2026 — opção B.** Cinco microsserviços separam simulação do SUS, filas, agendamentos, ofertas e notificações. A seção 6 detalha a integração.

**Decisão 14 aprovada em 19/12/2026 — opção B.** Apache Kafka será usado para comunicação assíncrona entre os microsserviços. A seção 6 define tópicos, grupos e recuperação.

**Decisão 15 aprovada em 20/12/2026 — opção B.** Cada microsserviço terá uma instância PostgreSQL independente, com credenciais, volume e migrações próprios. A integração entre serviços usa APIs e eventos. Cada transação é local ao serviço responsável.

**Premissas para simulação.** Duas unidades fictícias (Norte e Sul), consultas médicas e exames eletivos, dados fictícios, fila autorizada pela regulação, procedimento compatível e adesão voluntária. Usar relógio controlável nos testes. Validar com a equipe a capacidade e a data de entrega antes de fechar as sprints.

**Fora do MVP obrigatório.** Classificação clínica, prontuário, integração real com o SUS, envio real de mensagens e implantação em produção.

## 2. Épicos por frente

| Frente | Épico | Resultado demonstrável |
|---|---|---|
| Backend | B — Redistribuir uma vaga com segurança | Da desistência à nova reserva, com histórico e sem duplicidade |
| Infraestrutura | I — Reproduzir e observar a demonstração | Ambiente local restaurável, testes automatizados e evidências de falha e recuperação |

A frente de UX/UI revisa as referências e a de Frontend implementa os fluxos conforme o [plano complementar](frontend.md).

## 3. Histórias de usuário e critérios de aceite

### B · Backend

| ID | História | Aceite verificável |
|---|---|---|
| B0 | Como paciente, quero selecionar as unidades em que posso comparecer para receber ofertas compatíveis com meu deslocamento. | Registrar uma ou mais unidades no cadastro. Se Ana autorizou apenas Norte e Bruno autorizou Norte e Sul, ambos com encaminhamento compatível, somente Bruno pode receber a oferta da Sul, mesmo que Ana tenha prioridade maior. Ambos podem concorrer na Norte. |
| B1 | Como regulador, quero consultar a fila elegível para respeitar a prioridade clínica e a ordem de entrada. | Publicar OpenAPI com exemplos e erros. Excluir quem não autorizou a unidade ou não tem encaminhamento compatível, mesmo com prioridade maior. Se A entrou às 8h com prioridade comum e B e C entraram com prioridade alta às 9h e 10h, respectivamente, retornar B, C, A. Impedir acesso de outra unidade. |
| B2 | Como atendente, quero cancelar uma reserva para liberar o horário. | Cancelar uma reserva futura gera uma única liberação. Repetir a solicitação não duplica o evento. Bloquear horário passado. |
| B3 | Como paciente inscrito, quero receber uma oferta para agendar ou antecipar uma consulta ou um exame. | Criar uma oferta ativa para o primeiro elegível e gravar o evento OfertaCriada com o vencimento na mesma transação. Testar cada limite da tabela e os instantes imediatamente antes e depois. Sem candidato, deixar a vaga livre e sinalizar a unidade. |
| B4 | Como atendente, quero registrar uma recusa ou deixar o prazo vencer para chamar o próximo. | Ambos os caminhos avançam uma vez, preservam a inscrição anterior e impedem nova oferta da mesma vaga à mesma pessoa. Em testes separados de recusa e expiração, verificar o motivo no histórico e confirmar que A continua à frente de B para outra vaga se ambos permanecerem elegíveis e com a mesma prioridade e A tiver entrado antes. Se a primeira oferta sair 25 h antes da consulta e expirar após 2 h, a próxima terá 30 min. Não oferecer horário já iniciado. |
| B5 | Como paciente, quero confirmar a oferta para garantir o horário. | Só o destinatário ou operador autorizado pode confirmar. Mostrar confirmação pendente até a reserva ser efetivada. Encerrar a inscrição somente após receber ReservaConfirmada. Em 20 tentativas simultâneas, persistir uma reserva. Rejeitar aceite vencido mesmo antes de rodar o agendador. |
| B6 | Como gestor, quero consultar o histórico para avaliar o reaproveitamento. | Mostrar sequência, horários e motivos sem dados pessoais. Em três cancelamentos elegíveis com duas novas reservas, exibir 2/3 (66,7%). Sem denominador, informar ausência de dados. |
| B7 | Como paciente, quero receber o aviso da oferta com unidade, horário e prazo para decidir a tempo. | Demonstrar cada canal com dados fictícios, sem contatar provedores. Registrar resultado por oferta e canal. Reentregar o evento sem duplicar avisos. Simular falha transitória e recuperação. Suprimir avisos de ofertas encerradas ou vencidas antes de cada tentativa. |
| B8 | Como paciente, quero escolher o canal preferencial e autorizar alternativas para receber o aviso se o envio falhar. | Com WhatsApp preferencial, SMS autorizado e e-mail desautorizado, testar sucesso direto e falha seguida de sucesso por SMS. Nunca tentar e-mail. Se todos falharem, registrar o insucesso. Reprocessar após sucesso sem novo envio. |
| B9 | Como atendente, quero consultar falhas de entrega para identificar problemas de contato enquanto a fila avança. | Simular falha em todos os canais autorizados de A. Verificar uma ocorrência na unidade responsável, nenhuma exposição a outra unidade e uma única oferta para B sem aguardar o prazo de A. A mantém a posição para outras vagas. Se a fila acabar, sinalizar a vaga livre. Repetir o evento ou recebê-lo após aceite não deve gerar outra oferta nem desfazer a reserva. |
| B10 | Como paciente, quero aceitar ou recusar pelo link ou com ajuda da unidade para poder responder mesmo sem acesso digital. | Testar as duas respostas por ambos os caminhos. Abrir o link não consome o token. Rejeitar token vencido, reutilizado ou de outra oferta e atendente de outra unidade. Se o link e o atendente enviarem decisões opostas simultâneas, persistir apenas a primeira transição válida e seus efeitos. Auditar canal, horário, decisão e operador quando houver. |
| B11 | Como paciente, quero antecipar minha consulta ou meu exame sem perder a reserva se a troca falhar. | Validar o mesmo procedimento, o vínculo com a reserva original e o horário estritamente anterior. Executar o cenário da decisão 9. Recusa, expiração, falha de entrega ou falha na transação mantêm a reserva original. Repetir o aceite ou o evento não duplica a liberação. |
| B12 | Como paciente, quero receber ofertas compatíveis com meu pedido de exame para poder aproveitar o horário. | Com pedido para o exame X, excluir vagas do exame Y mesmo na mesma especialidade. Repetir a antecipação de B11 para X e verificar que a consulta e o exame Y permanecem inalterados. |
| B14 | Como desenvolvedor, quero consultar dados sintéticos por API para reproduzir os fluxos sem acessar sistemas reais. | Publicar OpenAPI dos cinco recursos, com identificadores estáveis. Validar referências entre agenda, unidade, profissional, paciente e pedido. Demonstrar consulta, exame e ID inexistente (404). |
| B15 | Como operador, quero importar o cenário do simulador para iniciar a demonstração com dados consistentes. | Importar duas vezes sem duplicar registros. Cancelar uma reserva e reimportar sem reativá-la. Simular indisponibilidade durante a carga, descartar o lote incompleto e retomar após recuperação. |
| B13 | Como paciente, quero conhecer as orientações da unidade antes de confirmar um exame para avaliar se consigo cumprir o preparo. | Apresentar as orientações no fluxo por link e ao atendente. Nos dois caminhos, impedir aceite sem confirmação explícita ou fora do prazo. Registrar confirmação, horário e canal. Permitir recusa sem confirmação. Para exame sem preparo, aplicar o prazo normal e dispensar a confirmação adicional. |
| B16 | Como paciente, quero consultar o resultado de um aceite interrompido para saber se minha reserva foi confirmada. | Parar o consumidor após a troca e antes da atualização da fila. Ao reiniciar, obter uma confirmação, uma baixa na fila e uma única liberação da vaga original. Se a troca for rejeitada, manter a reserva anterior e a inscrição. |

### I · Infraestrutura

| ID | História | Aceite verificável |
|---|---|---|
| I1 | Como desenvolvedor, quero iniciar um ambiente previsível para reproduzir o caso. | Docker Compose inicia os cinco serviços, Apache Kafka e cinco instâncias PostgreSQL com migrações independentes, perfis de teste e massa sintética. Validar que cada credencial só acessa o banco correspondente. Migrar uma base sem alterar as demais. O README explica inicialização e restauração isolada da base de demonstração. |
| I2 | Como mantenedor, quero detectar regressões para proteger as reservas. | CI executa testes de domínio e integração com PostgreSQL via Testcontainers. Falha se houver duas reservas ativas para a mesma vaga. |
| I3 | Como operador, quero detectar atrasos para recuperar ofertas pendentes. | Expor saúde, contagem de expirações e idade do evento pendente mais antigo. Interromper o consumidor, retomar e verificar no máximo um envio bem-sucedido por oferta, mesmo após troca de canal. Correlacionar logs sem nomes ou tokens. |
| I4 | Como operador, quero identificar e reprocessar mensagens com falha para recuperar o fluxo sem duplicar efeitos. | Monitorar atraso por grupo e volume nos tópicos de erro. Simular falha técnica persistente em Filas. Verificar que Ofertas recebe a confirmação, corrigir a causa e reprocessar em Filas. Conferir uma baixa, uma reserva e nenhum aviso duplicado. |

## 4. Dependências e condições de desbloqueio

| Dependente | Origem | Tipo e condição |
|---|---|---|
| B15 | B14, I1 | Integração · contrato publicado e simulador acessível no Compose |
| B0, B1, B2, B12 | B15 | Dados · pacientes, pedidos e horários importados liberam o teste integrado. Usar exemplos do contrato em testes isolados |
| B1 | B0 | Dados · integrar a seleção da fila quando o cadastro informar as unidades autorizadas |
| B0–B16 | I1 | Ambiente · integração liberada com bancos migrados e perfis funcionais |
| B3 | B1, B2 | Domínio · fila ordenada e liberação persistida |
| B4, B5 | B3 | Contrato · oferta com destinatário, versão e vencimento definidos |
| B10 | B3, B4, B5, B7 | Integração · link na mensagem simulada e comandos compartilhados de aceite e recusa disponíveis |
| B12 | B1, B3, B5, B11 | Integração · identificar o procedimento no pedido e na vaga. |
| B13 | B3, B5, B10, B12 | Contrato · disponibilizar requisitos por unidade e exame, prazo efetivo e confirmação nos dois caminhos de resposta |
| B16 | B1, B3, B5, I1 | Integração · contratos de reserva e resultado e Kafka disponíveis para ensaio de recuperação |
| B11 | B2, B3, B5, B16 | Integração · troca atômica e processamento de vaga liberada disponíveis para testar a sequência |
| B6 | B2–B5, B9, B11 | Dados · transições e motivos disponíveis para homologar os indicadores |
| I2 | B5, B11 | Testes · cenário concorrente executável libera a validação final da CI |
| B7 | B3, B8 | Contrato · exemplo de OfertaCriada, preferências de comunicação e consulta do estado atual liberam a integração do notificador |
| B9 | B3, B7, B8 | Integração · evento de falha definitiva por oferta e seleção do próximo elegível disponíveis |
| I3 | B3, B4, B7 | Observabilidade · eventos e prazos definidos liberam o ensaio de recuperação |
| I4 | I1, B16 | Recuperação · Kafka e grupos independentes de Filas e Ofertas disponíveis para testar reprocessamento |

## 5. Sequência de desenvolvimento

Estimativa preliminar de 20 dias úteis em quatro sprints, com Backend e Infraestrutura em paralelo. A previsão anterior de dez dias não incluía a recuperação de operações distribuídas nem o novo escopo de exames. Reestimar após confirmar equipe, dedicação e prazo da FIAP.

| Sprint | Backend | Infraestrutura e entrega | Demonstração |
|---|---|---|---|
| 1 · dias 1–5 | Event Storming, contratos, simulador e importação (B14–B15), inscrição e fila (B0–B1) | I1, início de I2, exemplos OpenAPI e contratos Kafka | Subir cinco serviços e importar duas vezes sem duplicidade |
| 2 · dias 6–10 | Cancelamento, oferta, aceite e recusa (B2–B5), primeiro aviso (B7), fluxo básico de B10 e B16 | CI, rastreamento por oferta e coleção Postman | Cancelar, avisar, aceitar e comprovar uma reserva em 20 tentativas |
| 3 · dias 11–15 | Concluir B7–B10, cascata B11, exames B12–B13 e recuperação B16 | I2–I4, testes de indisponibilidade e diagrama | Demonstrar recusa, expiração, falha de canais, troca em cascata e retomada após interrupção |
| 4 · dias 16–20 | Indicadores B6, correções e congelamento das funcionalidades | Teste em ambiente limpo, relatório, vídeos e revisão dos links | Executar os cenários de impacto e conferir o pacote público |

Reservar os dois últimos dias para entrega. Se faltar tempo, adiar painéis avançados e usar projeções simples para os indicadores.

## 6. Arquitetura e grade Webflux Warrior

![Arquitetura do Vaga de Volta com cinco serviços, PostgreSQL e Kafka](arquitetura-completa.png)

[Ampliar em SVG](arquitetura-completa.svg) · [Abrir PNG em alta resolução](arquitetura-completa.png)

| Banco local sugerido | Serviço aprovado | Responsabilidade e dados |
|---|---|---|
| `sus_simulator` | `sus-simulator-service` | Referências fictícias e agenda inicial. Reimportar sem sobrescrever alterações locais. |
| `waiting_list` | `waiting-list-service` | Inscrições, preferências, elegibilidade, prioridade, ordem de chegada e bloqueio temporário do candidato selecionado. |
| `appointment` | `appointment-service` | Único serviço que altera vagas e reservas. Executa cancelamentos e trocas e mantém requisitos de preparo por unidade e exame. |
| `offer` | `offer-service` | Coordena seleção, vencimento, token, resposta e acompanhamento da reserva. Mantém projeções de histórico e indicadores. |
| `notification` | `notification-service` | Tentativas simuladas, troca de canal e resultado de entrega. |

Usar Java com Spring Boot e WebFlux nas APIs. Para persistência, usar Spring Data JPA com Hibernate e o driver JDBC do PostgreSQL. Cada serviço acessa somente a própria instância PostgreSQL. Instrumentar os cinco com Actuator e Micrometer.

**Persistência com JPA.** Como JDBC é bloqueante, executar cada operação de banco iniciada pelo WebFlux em um executor dedicado com concorrência e fila limitadas. Dimensionar esse limite conforme o pool de conexões de cada serviço. Manter as threads de eventos livres de chamadas JPA.

- **Transações locais.** Executar o método síncrono `@Transactional` completo na mesma thread de trabalho. Carregar os dados necessários e convertê-los em DTOs antes de sair da transação. Evitar acesso tardio a relações lazy.
- **Saga e Kafka.** Gravar alteração de domínio e outbox na mesma transação JPA. Nos consumidores, persistir o efeito e o identificador processado juntos antes de confirmar o offset. Evitar chamadas HTTP dentro da transação.
- **Validação.** Testar rollback da troca e da outbox, concorrência entre aceites e reentrega de eventos com PostgreSQL via Testcontainers. Sob carga, acompanhar espera por conexão e verificar que as consultas não executam nas threads de eventos do WebFlux.

### 6.1 Visão geral dos cinco serviços

![Comunicação entre frontend, microsserviços, Kafka e PostgreSQL](arquitetura-kafka.png)

[Ampliar o mapa em SVG](arquitetura-kafka.svg) · [PNG em alta resolução](arquitetura-kafka.png) · [Diagrama por camadas](arquitetura-comunicacao.svg)

No diagrama acima, as setas verdes indicam chamadas HTTP, as azuis tracejadas representam o sentido das mensagens Kafka e as roxas mostram leitura e escrita no banco de cada serviço.

As setas contínuas representam chamadas HTTP ou acesso ao banco do próprio serviço. As tracejadas representam mensagens Kafka. O navegador acessa as APIs com o perfil do usuário ou o token da oferta. O simulador fornece apenas dados fictícios.

```mermaid
flowchart TB
    UI["Paciente e equipe da unidade"]
    F["Filas"]
    A["Agendamentos"]
    O["Ofertas"]
    N["Notificações"]
    S["Simulador SUS"]
    K[["Apache Kafka"]]
    UI -->|Inscrição e preferências| F
    UI -->|Agenda e cancelamento| A
    UI -->|Resposta e acompanhamento| O
    F -->|Encaminhamentos| S
    A -->|Agenda inicial| S
    O -->|Selecionar e bloquear| F
    O -->|Validar horário e preparo| A
    N -->|Verificar oferta ativa| O
    N -->|Consultar canais| F
    A -.->|Vagas e resultados| K
    K -.->|Comandos de reserva| A
    O -.->|Ofertas e comandos| K
    K -.->|Vagas, falhas e resultados| O
    K -.->|Resultado da reserva| F
    K -.->|Oferta criada| N
    N -.->|Falha de entrega| K
```

A tabela acima identifica o PostgreSQL exclusivo de cada serviço. As chamadas internas representam responsabilidades de integração. Os nomes dos endpoints internos ainda precisam ser definidos nos contratos.

### 6.2 Importação e inscrição na fila

**Telas 26, 02 a 05 e 21 · B0, B1, B8, B14 e B15.** Cada importador valida seu lote antes de disponibilizá-lo. A reimportação preserva reservas já alteradas no Vaga de Volta.

```mermaid
sequenceDiagram
    participant S as Simulador SUS
    participant A as Agendamentos
    participant F as Filas
    participant P as Paciente
    participant U as Unidade
    par Carga de agendas
        A->>S: Consultar unidades, profissionais e agendas
        S-->>A: Horários e reservas iniciais
        A->>A: Validar lote e importar sem duplicar
    and Carga de referências
        F->>S: Consultar pacientes, unidades e encaminhamentos
        S-->>F: Dados fictícios e prioridade regulada
        F->>F: Validar lote e atualizar referências
    end
    alt Dados necessários disponíveis
        P->>F: POST /inscricoes com unidades e canais
        F->>F: Validar pedido, procedimento e preferências
        F-->>P: Inscrição ou erros de validação
        U->>F: GET /filas/{id}/inscricoes
        F-->>U: Elegíveis da unidade por prioridade e ordem de entrada
    else Carga incompleta e nenhum lote válido
        Note over A,F: Bloquear o cenário e sinalizar falha de importação
    end
```

### 6.3 Do cancelamento à próxima oferta

**Telas 17, 18, 20 a 22, 28 e 30 · B2 a B4, B11 a B13.** Cada liberação inicia uma busca. A seleção exclui quem já recusou, perdeu o prazo ou teve falha definitiva para aquela vaga.

```mermaid
flowchart TD
    C["Paciente ou unidade confirma o cancelamento"] --> A["Agendamentos cancela a reserva e grava a saída na mesma transação"]
    A --> V["Kafka entrega VagaLiberada a Ofertas"]
    V --> D{"Ainda há tempo para resposta e preparo?"}
    D -->|Não| L["Manter vaga livre e sinalizar a unidade"]
    D -->|Sim| F["Filas verifica unidade, procedimento e inscrições disponíveis"]
    F --> E{"Há candidato elegível?"}
    E -->|Não| L
    E -->|Sim| B["Selecionar por prioridade e FIFO e bloquear a inscrição"]
    B --> O["Ofertas grava prazo, oferta e evento na outbox"]
    O --> K["Kafka distribui OfertaCriada"]
    K --> N["Notificações tenta os canais autorizados"]
    O --> R{"Como a oferta terminou?"}
    R -->|Aceite válido| S["Iniciar a Saga de reserva"]
    R -->|Recusa, expiração ou falha definitiva| X["Liberar bloqueio, manter posição e excluir apenas desta vaga"]
    X --> D
```

O envio é assíncrono. A oferta pode vencer enquanto o aviso está em processamento. Somente a primeira transição válida de uma oferta aberta pode iniciar a reserva ou avançar a fila.

### 6.4 Notificações e canais alternativos

**Telas 04, 23 e 24 · B7 a B9.** Uma falha de envio permite tentar outro canal autorizado. A ausência de resposta do paciente segue o prazo da oferta.

```mermaid
flowchart TD
    E["Receber OfertaCriada"] --> C["Consultar preferências em Filas"]
    C --> V{"Oferta aberta, no prazo e sem envio bem-sucedido?"}
    V -->|Não| X["Encerrar sem novo envio"]
    V -->|Sim| T["Tentar canal preferencial ou próxima alternativa autorizada"]
    T --> R{"Resultado do envio simulado"}
    R -->|Sucesso| S["Registrar entrega e interromper tentativas"]
    R -->|Falha transitória| P{"Restam tentativas neste canal?"}
    P -->|Sim| V
    P -->|Não| A{"Há outro canal autorizado?"}
    R -->|Falha definitiva no canal| A
    A -->|Sim| M["Selecionar próximo canal"]
    M --> V
    A -->|Não| K["Publicar NotificacaoFalhou"]
    K --> U["Ofertas registra ocorrência para a unidade"]
    U --> D{"Conseguiu encerrar a oferta ainda aberta e válida?"}
    D -->|Sim| F["Liberar inscrição e buscar próximo elegível"]
    D -->|Não| X
```

### 6.5 Aceite por link ou pela unidade e Saga de reserva

**Telas 07 a 15, 27, 33 e 36 · B5, B10, B13 e B16.** O retorno HTTP 202 indica processamento pendente. A confirmação exibida ao paciente depende do resultado de Agendamentos.

```mermaid
sequenceDiagram
    participant U as Paciente ou atendente
    participant O as Ofertas
    participant K as Kafka
    participant A as Agendamentos
    participant F as Filas
    U->>O: Aceitar por link ou sessão autorizada
    O->>A: Conferir horário e requisitos de preparo
    A-->>O: Limite e requisitos aplicáveis
    O->>O: Validar autorização, prazo, estado e confirmação de preparo
    alt Resposta inválida ou oferta encerrada
        O-->>U: Informar impedimento sem solicitar reserva
    else Primeiro aceite válido
        O->>O: Invalidar token, marcar pendência e gravar comando na outbox
        O-->>U: 202 com ID da operação
        O->>K: SolicitarReserva
        K->>A: Entregar comando por vaga
        A->>A: Validar versão, disponibilidade e procedimento
        alt Reserva possível
            A->>A: Efetivar reserva e eventual troca em transação local
            A->>K: ReservaConfirmada
            opt Existia reserva posterior para o mesmo procedimento
                A->>K: VagaLiberada para o horário anterior
            end
        else Conflito na reserva
            A->>K: ReservaRejeitada sem alterar a reserva original
        end
        par Grupo ofertas
            K-->>O: Resultado da reserva
            O->>O: Concluir operação ou reavaliar disponibilidade
        and Grupo filas
            K-->>F: Resultado da reserva
            F->>F: Encerrar inscrição atendida ou retirar bloqueio na rejeição
        end
        U->>O: GET /operacoes/{id}
        O-->>U: Pendente, confirmada ou rejeitada
    end
```

### 6.6 Reaproveitamento em cascata

**Telas 25 e 31 · B6 e B11.** Cada seta entre horários depende de uma troca confirmada. A mesma correlação conecta as liberações sem exigir uma transação distribuída.

```mermaid
flowchart LR
    A["Desistência libera dia 10"] --> B["Ana troca dia 15 pelo dia 10"]
    B --> C["Dia 15 disponível"]
    C --> D["Bruno troca dia 22 pelo dia 15"]
    D --> E["Dia 22 disponível"]
    E --> F["Carla estava sem reserva e aceita dia 22"]
```

A projeção registra **uma desistência, duas antecipações e uma nova pessoa agendada**. Se uma troca for rejeitada, o horário original permanece reservado e não gera nova liberação.

### 6.7 Recuperação de falhas e reprocessamento

**Telas 11, 15, 34 e 35 · B16, I3 e I4.** Uma interrupção após o aceite mantém a operação pendente até a reconciliação. O resultado já gravado em Agendamentos prevalece sobre o tempo de espera do cliente.

```mermaid
flowchart TD
    A["Consumidor recebe mensagem Kafka"] --> B{"ID já processado pelo consumidor?"}
    B -->|Sim| C["Confirmar offset sem repetir o efeito"]
    B -->|Não| D["Gravar efeito e ID na mesma transação local"]
    D --> E{"Transação concluída?"}
    E -->|Sim| C
    E -->|Não| R{"Restam tentativas técnicas?"}
    R -->|Sim| A
    R -->|Não| T["Encaminhar para DLT do tópico e grupo"]
    T --> M["Corrigir causa e reprocessar no grupo afetado com ID e chave originais"]
    M --> A
    P["Operação pendente após timeout"] --> Q{"Agendamentos tem resultado definitivo?"}
    Q -->|Sim| U["Reconciliar pelo ID da operação sem nova reserva"]
    Q -->|Não| W["Manter bloqueio e repetir consulta posteriormente"]
    W --> Q
```

### 6.8 CQRS, histórico e indicadores

**Telas 19, 25 e 31 · B6.** Ofertas combina as próprias transições com os eventos de Agendamentos. A projeção pode estar atrasada em relação à confirmação da reserva.

```mermaid
flowchart LR
    A["Agendamentos"] -->|VagaLiberada e resultados| K[["Kafka"]]
    K --> O["Consumidor de Ofertas"]
    L["Transições locais da oferta"] --> P["Projeções no banco de Ofertas"]
    O -->|Aplicar sem duplicar| P
    U["Equipe autorizada"] -->|GET histórico ou indicadores| Q["API de leitura de Ofertas"]
    Q -->|Filtrar por unidade e período| P
    P -->|Totais e última atualização| Q
    Q --> U
```


### Contratos Kafka

| Tópico | Mensagem | Produtor | Grupos consumidores | Chave |
|---|---|---|---|---|
| vagas.liberadas.v1 | VagaLiberada | Agendamentos | ofertas | vagaId |
| ofertas.criadas.v1 | OfertaCriada | Ofertas | notificacoes | ofertaId |
| notificacoes.falhas.v1 | NotificacaoFalhou | Notificações | ofertas | ofertaId |
| reservas.comandos.v1 | SolicitarReserva | Ofertas | agendamentos | vagaId |
| reservas.resultados.v1 | ReservaConfirmada ou ReservaRejeitada | Agendamentos | ofertas e filas, em grupos separados | vagaId |

- Usar Spring Cloud Stream com Kafka. Réplicas do mesmo consumidor compartilham o grupo. Filas e Ofertas precisam receber cada resultado de reserva de forma independente.
- Incluir ID da mensagem, versão, tipo, instante, ID de correlação da cascata e IDs de negócio necessários. Manter contatos, tokens e orientações clínicas fora dos eventos. A ordem vale por partição de cada tópico. Validar o estado atual antes de aplicar eventos atrasados.
- Publicar pela outbox. No consumidor, persistir o ID processado e o efeito local na mesma transação antes de confirmar o offset. Em reentregas, ignorar efeitos já aplicados. Não depender de entrega única do Kafka.
- Após tentativas técnicas limitadas, encaminhar a mensagem a um tópico de erro por tópico e grupo (DLT). Reprocessar apenas no consumidor afetado, preservando ID e chave. Recusa, expiração e esgotamento dos canais são resultados de negócio e seguem o fluxo normal.
- Para a demonstração local, propor um broker no Compose. Isso permite testar reinício e recuperação dos consumidores, mas não demonstra alta disponibilidade do cluster.

**Saga coordenada por Ofertas**

1. Filas seleciona e bloqueia o inscrito por ID da oferta. Repetir a seleção com o mesmo ID devolve o mesmo resultado. Recusa, expiração e falha definitiva liberam o bloqueio sem alterar a posição.
2. No aceite válido, Ofertas consome o token, muda o estado para PENDENTE e grava SolicitarReserva na mesma transação local. A expiração só pode atuar sobre ofertas ainda abertas. Durante a pendência, não oferecer a vaga a outra pessoa.
3. Agendamentos valida a disponibilidade, o procedimento e a versão da reserva original. Na antecipação, confirma a nova reserva, cancela a anterior e grava ReservaConfirmada e VagaLiberada na mesma transação local. Se rejeitar a troca, mantém a reserva original e publica ReservaRejeitada.
4. Na confirmação, Filas encerra apenas a inscrição atendida e Ofertas conclui o aceite. Na rejeição, Filas remove o bloqueio e Ofertas reavalia a disponibilidade antes de continuar. Em timeout, consultar o resultado pelo ID da operação antes de liberar a vaga. Não presumir rejeição.
5. Usar outbox local, consumidores idempotentes por ID do evento e resultado único por operação. Correlacionar a cascata à desistência inicial. Reconciliação periódica deve resolver seleções interrompidas e operações pendentes após reinício.

- **Integração.** O simulador expõe GET /pacientes, /unidades, /profissionais, /agendas e /encaminhamentos, com consulta individual por ID. Cada serviço importador lê os dados por WebClient com timeout, retentativas limitadas em falhas transitórias de leitura e circuit breaker via Spring Cloud. Não repetir erros 404. Correlacionar as chamadas por ID de rastreamento. Durante uma indisponibilidade, manter o último lote completo e informar a falha da atualização. Sem carga válida, bloquear o início da demonstração.
- **Event Storming.** Mapear com a equipe o fluxo ReservaCancelada → VagaLiberada → OfertaCriada → OfertaRecusada, OfertaExpirada ou OfertaEncerradaPorFalhaDeEntrega → próxima OfertaCriada → OfertaAceita → ReservaConfirmada. Registrar também a saída sem candidato. O relógio dispara expirações.
- **CQRS.** Separar escrita e leitura em cada serviço. Atualizar o histórico e os indicadores por eventos, sem consultas entre bancos. Indicar a última atualização da projeção. Event Sourcing completo fica fora do MVP.

- **Microsserviços e Spring Cloud.** Proposta técnica para o MVP — publicar OfertaCriada via outbox transacional e Spring Cloud Stream. Incluir ID do evento, versão, instante, ID da oferta e vencimento. Antes de cada envio, consultar o estado da oferta na API por acesso interno autenticado. Consultar as preferências, serializar o processamento por oferta e registrar cada tentativa por canal. Garantir um único sucesso simulado por oferta. Limitar retentativas transitórias antes de avançar ao próximo canal autorizado. Ao esgotar os canais, publicar NotificacaoFalhou. Ofertas registra a ocorrência uma única vez por oferta e só avança a fila se conseguir encerrar a oferta ainda ativa e dentro do prazo. Reservar o tópico de erros para falhas técnicas de processamento.
- **Escalabilidade e disponibilidade.** Usar atualização condicional por estado e versão, índice único parcial por vaga para reserva ativa e outro para oferta ativa. Impedir ofertas simultâneas ao mesmo inscrito. Gravar evento e alteração juntos. Testar duas instâncias disputando uma expiração e reinício após falha. Cada instância local permanece um ponto de falha para seu serviço. Testar a indisponibilidade isolada da base de Notificações e a retomada do consumo sem duplicações. O Compose local não comprova alta disponibilidade.
- **Segurança.** Spring Security com identidades sintéticas, escopo por unidade e verificação do titular. Testar ausência de autenticação (401), perfil indevido (403) e conflito de estado (409). Manter credenciais fora do repositório.
- **Resposta por link.** Proposta para o MVP sem frontend — demonstrar no Postman o token da mensagem simulada. Vincular o token à oferta, armazenar apenas seu hash na API e limitar a validade ao vencimento da oferta. Exigir POST explícito para responder. Invalidar o token na mesma transação que encerra a oferta por qualquer caminho. Não registrar o link nem o token em logs ou na auditoria.

### Contrato inicial para a demonstração

| Operação proposta | Resultado |
|---|---|
| GET /operacoes/{id} | Ofertas retorna pendente, confirmada ou rejeitada ao solicitante autorizado. O aceite assíncrono retorna 202 e a referência da operação |
| POST /inscricoes | Registrar tipo e código do procedimento, encaminhamento ou pedido, unidades autorizadas, canal preferencial e alternativas autorizadas pelo paciente no cadastro |
| GET /filas/{id}/inscricoes | Prioridade clínica decrescente e ordem de entrada dentro de cada nível, com acesso restrito à unidade |
| POST /reservas/{id}/cancelamento | Liberação identificada e rastreável |
| GET /me/ofertas | Somente ofertas do titular |
| GET /ofertas/{id}/preparo | Exibir orientações da unidade e prazo efetivo mediante token da oferta ou autenticação do atendente autorizado |
| POST /ofertas/{id}/recusa ou /aceite | Atendente autenticado da unidade registra a resposta. No aceite com preparo, registrar a confirmação do paciente |
| POST /respostas | Paciente envia token, decisão e confirmação de preparo quando exigida no corpo. A API identifica a oferta pelo token |
| GET /vagas/{id}/historico | Linha do tempo para a unidade |
| GET /unidades/{id}/falhas-de-entrega | Ocorrências da própria unidade com referência da oferta, horário e canais tentados, sem dados de contato |
| GET /indicadores?unidadeId=… | Vagas liberadas, recuperadas, antecipações, pacientes antes sem reserva atendidos pelo agendamento e tempo até nova reserva |

Nos comandos, registrar a chave de idempotência por ator e operação. Repetição idêntica devolve o resultado anterior. Com outra chave, o estado atual governa a resposta. Para atendentes, obter a identidade da sessão autenticada. Na resposta por link, validar o token antes de consultar resultados e impedir qualquer reutilização.

## 7. Avaliação e entrega

| Peso | Evidência a preparar |
|---|---|
| Funcionalidade · 30% | Coleção executável, cenário feliz, recusa, expiração, fila vazia, acesso indevido e corrida de aceites |
| Problema e impacto · 20% | Fonte municipal, jornada da UBS e indicadores da simulação. Medir vagas distintas novamente reservadas antes do início sobre vagas distintas liberadas antecipadamente no mesmo conjunto de horários já encerrados. Separar reserva de comparecimento efetivo |
| Inovação · 20% | Demonstrar a sequência da decisão 9 e distinguir as duas antecipações da única inclusão de paciente sem reserva anterior |
| Apresentação · 20% | Dois vídeos independentes, áudio conferido e duração cronometrada |
| Documentação · 10% | Relatório com sete itens, diagrama, repositório acessível e instruções reproduzíveis |

**Pitch, meta de 7min30s.** 0–1 equipe, funções e problema. 1–3min45s solução e diferencial. 3min45s–5min30s impacto esperado e limites da simulação. 5min30s–7min30s validação com uma unidade e próximos passos.

**Vídeo do MVP, meta de 7min30s.** 0–1 mostrar a importação do simulador e as filas fictícias de consultas e exames. 1–3 cancelar e consultar oferta. 3–5 avançar o relógio de teste, confirmar o segundo candidato via atendente e testar o link vencido do anterior. 5–6min30s mostrar concorrência e histórico. 6min30s–7min30s indicadores, limitações e como concluir partes pendentes.

**Relatório obrigatório.** 1. Resumo executivo. 2. Problema e justificativa. 3. Descrição da solução. 4. Processo de desenvolvimento efetivamente realizado. 5. Tecnologias, APIs e arquitetura com diagrama sugerido. 6. Links do repositório e documentos adicionais. 7. Aprendizados e próximos passos.

**Conferência final.** Cada vídeo deve durar no máximo oito minutos. Colocar ambos e o relatório em drive com acesso público de leitura. Abrir os links em janela anônima, verificar reprodução e acesso ao código, retirar segredos e dados reais. Enviar pela plataforma FIAP um arquivo .txt ou .doc com o link público do drive.
