# Frontend do Vaga de Volta

[Plano geral](hackathon-fase-5.md) · [Mapa de telas e protótipos](../../ui-ux/mapa-de-telas.md)

**Escopo planejado em 20/12/2026.** Transformar 21 referências do paciente e 15 da unidade em uma aplicação web responsiva. Os PNGs representam telas e estados de um mesmo fluxo. Implementar componentes reutilizáveis, sem sobrepor botões às imagens como no protótipo. O código da aplicação ainda não foi iniciado.

## Distribuição por sprint

![Telas de paciente e unidade por sprint](telas-por-sprint.png)

| Sprint | Paciente | Unidade | Total | Demonstração de saída |
|---|---:|---:|---:|---|
| 1 | 5 | 3 | 8 | Inscrever e conferir posição na fila com dados simulados. |
| 2 | 8 | 5 | 13 | Cancelar na unidade, responder como paciente e verificar a reserva. |
| 3 | 8 | 5 | 13 | Ensaiar preparo, expiração, indisponibilidade e canais esgotados. |
| 4 | 0 | 2 | 2 | Validar a cascata, revisar as 36 telas e gravar a demonstração. |

A janela de 20 dias úteis do plano geral pressupõe trabalho paralelo. As telas da sprint 2 usam dados simulados para avisos, autenticação e totais ainda indisponíveis. Integrar B10 e B16 na sprint 3 e B6 na sprint 4. Se a capacidade for menor, priorizar inscrição, cancelamento, aceite, recusa e confirmação. Reservar os dois últimos dias para os entregáveis da FIAP.

## Épico de Frontend — Da inscrição à comprovação da reserva

Todas as histórias abaixo pertencem ao Frontend e estão planejadas. Os códigos B e I remetem ao plano geral. Os testes de integração dependem dos contratos da seção seguinte.

| US | Sprint | História | Telas | Dependências | Aceite |
|---|---|---|---|---|---|
| F01 | 1 | Como paciente, quero entrar na fila nas unidades que escolhi para receber ofertas compatíveis. | 1, 2, 3, 4, 5 | B0, B1, B8, B15 | Bloquear avanço sem unidade ou canal. Revisar escolhas sem perder dados e confirmar uma única inscrição. |
| F02 | 1 | Como atendente, quero acessar a fila da minha unidade para consultar a ordem definida pela regulação. | 32, 21, 26 | B1, B14, B15, I1 | Negar acesso de outra unidade. Ordenar por prioridade e entrada. Limitar a importação ao ambiente de demonstração. |
| F03 | 2 | Como paciente, quero aceitar ou recusar uma antecipação para escolher o melhor horário. | 6, 7, 8, 9, 11, 12 | B3, B4, B5, B10, B16 | Recusar preserva a posição. Após 202, exibir pendência até obter o resultado. Duplo clique gera uma única resposta. |
| F04 | 2 | Como atendente, quero gerenciar reservas e respostas assistidas para oferecer a vaga liberada ao próximo elegível. | 19, 20, 22, 27, 28 | B2, B3, B5, B10, B16 | Cancelar apenas após confirmação. Exibir a nova oferta e o operador responsável. Em conflito, atualizar a situação sem repetir o comando. |
| F05 | 2 | Como paciente, quero cancelar uma reserva para liberar o horário para outra pessoa. | 17, 18 | B2 | Voltar mantém o horário. Só mostrar cancelamento após confirmação do servidor. |
| F06 | 3 | Como paciente, quero entender falhas e indisponibilidade para retomar o atendimento sem perder minha reserva. | 13, 14, 15, 16, 34, 35 | B3, B4, B10, B16 | Diferenciar expiração, link inválido e fila vazia. Após erro de rede, consultar a operação antes de repetir o aceite. |
| F07 | 3 | Como paciente, quero conferir as orientações do exame para avaliar se posso cumprir o preparo. | 10, 33 | B12, B13 | Aceite desabilitado até a confirmação explícita. Recusa continua disponível. Respeitar o vencimento informado pelo servidor. |
| F08 | 3 | Como atendente, quero consultar o preparo e registrar a resposta para apoiar o paciente pelo telefone. | 29, 36 | B10, B13 | Restringir edição a perfil autorizado. Exigir confirmação do paciente para aceitar exame com preparo. |
| F09 | 3 | Como atendente, quero investigar entregas frustradas para acompanhar a convocação seguinte. | 23, 24, 30 | B7, B9, I3 | Mostrar canais e motivos sem contatos pessoais. Diferenciar fila avançada de ausência de candidatos. |
| F10 | 4 | Como gestor, quero acompanhar a cascata e os indicadores para medir o reaproveitamento da unidade. | 25, 31 | B6, B11, B16 | Uma desistência com duas trocas e uma inclusão deve exibir dois adiantamentos e uma nova reserva. Sem denominador, indicar ausência de dados. |

## Integração e dependências

**Proposta técnica.** Uma aplicação React com TypeScript e Vite, rotas separadas para paciente e unidade, componentes de formulário, tabela, alerta, prazo e confirmação. Usar clientes HTTP tipados e respostas simuladas a partir de exemplos OpenAPI. Manter o acesso ao Kafka e aos cinco bancos exclusivamente no backend.

| Dependente | Origem e tipo | Condição para desbloquear |
|---|---|---|
| F01, F03, F05–F07 | UX01 · interação | Validar navegação móvel, mensagens e ações disponíveis em cada estado antes da revisão visual. |
| F02, F04, F08–F10 | UX02 · interação | Validar perfis, filtros, tabelas e respostas assistidas antes da revisão visual. |
| F01–F02 | B0, B1, B8, B14, B15 · API | POST /inscricoes e GET /filas/{id}/inscricoes com exemplos de prioridade, preferências e lista vazia. |
| F03–F06 | B2–B5, B10, B16 · API | GET /me/ofertas, POST /respostas, POST /ofertas/{id}/aceite ou /recusa, POST /reservas/{id}/cancelamento e GET /operacoes/{id}. Validar 202, 401, 403 e 409 nas duas pontas. |
| F07–F08 | B12–B13 · dados | GET /ofertas/{id}/preparo retorna instruções e limite efetivo. Testar o limite com relógio controlado. |
| F09–F10 | B6, B9, B11 · leitura | Validar GET /unidades/{id}/falhas-de-entrega, GET /vagas/{id}/historico e GET /indicadores com dados completos e vazios. |
| Todos | I1, I2 · ambiente | Configurar URL das APIs, origens permitidas, identidades fictícias e CI com build, testes e navegação de ponta a ponta. |

### Contratos adicionais a definir antes da integração

Os itens abaixo são propostas complementares. O plano original não especifica todas as operações exibidas nas imagens. A implementação visual pode avançar com dados simulados.

| US de Backend | História e escopo | Desbloqueio e aceite |
|---|---|---|
| B17 | Como usuário, quero iniciar e encerrar uma sessão para consultar apenas dados autorizados. | F01–F10 · definir sessão, perfil e unidade. Validar isolamento entre pacientes e unidades e manter o link de uso único independente do login. |
| B18 | Como atendente, quero consultar a agenda e ofertas filtradas para encontrar uma reserva. | F03–F05 · definir listagens por data e procedimento, detalhes da reserva e consulta do titular. Conferir paginação, ausência de dados e conflitos. |
| B19 | Como paciente, quero consultar minhas inscrições e preferências para revisar unidades e canais. | F01 · definir catálogos, consulta e alteração com validação de canal preferencial autorizado. |
| B20 | Como operador, quero revisar tentativas e parâmetros do exame para atender a unidade. | F08–F09 · definir leitura de tentativas sem contatos e atualização do preparo por perfil autorizado. |
| B21 | Como operador de demonstração, quero iniciar e acompanhar a importação para reproduzir o cenário. | F02 · expor comando e resultado de B15 apenas no ambiente de simulação. Repetir sem duplicar. |
| B22 | Como paciente, quero conferir o horário oferecido antes de responder pelo link. | F03, F06, F07 · definir consulta segura que não consome o token, limita dados e diferencia oferta inválida de vencida. |

Antes da integração, Backend publica exemplos de sucesso e erro, Frontend valida os mesmos exemplos nos testes de contrato e ambos conferem o fluxo com dados sintéticos no Compose. Decidir o provedor de identidade e os perfis de edição antes de liberar os respectivos controles. Nenhum desses contratos adicionais foi implementado nesta etapa.

## Critérios de conclusão

- Validar 360, 768 e 1440 px, teclado, foco após navegação, contraste, textos ampliados e leitura dos erros. Testar filtros e navegação de retorno sem apagar escolhas.
- Tratar carregamento, lista vazia, indisponibilidade, permissão negada e ação já processada. Não exibir informações do titular em tela de link inválido.
- Usar prazo do servidor. Após 202 acompanhar a operação, encerrar consultas ao atingir estado final e permitir nova consulta após falha. Não reenviar comandos automaticamente com outra chave.
- Não registrar tokens ou dados pessoais em logs, URLs de telemetria ou armazenamento persistente do navegador. Usar dados sintéticos na gravação.
- Executar testes de componentes e fluxo completo nos dois perfis. Gravar evidências por história com captura, resultado e referência ao contrato. Distinguir cenários simulados dos integrados.
