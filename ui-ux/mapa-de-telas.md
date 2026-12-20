# Mapa de telas do Vaga de Volta

[Planejamento de frontend](../docs/planejamento/frontend.md) · [Galeria](galeria.html) · [Demonstração](README.md)

## Épico de UX/UI — Respostas e estados da reserva

- **UX01 · Paciente.** Como paciente, quero comparar o horário atual e o oferecido para decidir sem perder a reserva. Revisar as 21 referências no celular e no desktop. Confirmar que o prazo, a consequência da recusa e a ação de retorno ficam visíveis e que o preparo bloqueia apenas o aceite.
- **UX02 · Unidade.** Como atendente, quero localizar o procedimento e reconhecer o estado da oferta para registrar a resposta correta. Revisar as 15 referências com teclado e tela estreita. Manter a identificação da linha ao adaptar tabelas e devolver foco ao controle de origem ao fechar diálogos.

As imagens e o protótipo já existem. A revisão da interface implementada permanece planejada. Preservar tipografia Inter, contraste entre texto azul-escuro e superfícies claras e rótulos além das cores. A coluna de rota é uma sugestão de navegação. Rotas repetidas representam estados distintos da mesma página.

| Referência | Sprint | US | Rota sugerida | Verificação |
|---|---|---|---|---|
| [01 ola ana](telas/01-ola-ana.png) | 1 | F01 | `/paciente/inicio` | Abrir a oferta ou consultar as inscrições |
| [02 entrar na fila](telas/02-entrar-na-fila.png) | 1 | F01 | `/paciente/inscricoes/nova` | Conferir encaminhamento antes do cadastro |
| [03 unidades de atendimento](telas/03-unidades-de-atendimento.png) | 1 | F01 | `/paciente/inscricoes/unidades` | Selecionar unidades compatíveis e voltar sem perder dados |
| [04 como avisar voce](telas/04-como-avisar-voce.png) | 1 | F01 | `/paciente/inscricoes/canais` | Escolher canal principal e alternativas autorizadas |
| [05 inscricao confirmada](telas/05-inscricao-confirmada.png) | 1 | F01 | `/paciente/inscricoes/sucesso` | Revisar a inscrição e voltar ao início |
| [06 minhas consultas](telas/06-minhas-consultas.png) | 2 | F03 | `/paciente/reservas` | Consultar reserva e abrir oferta ou cancelamento |
| [07 antecipar consulta](telas/07-antecipar-consulta.png) | 2 | F03 | `/paciente/ofertas/detalhe` | Comparar horários e aceitar ou iniciar recusa |
| [08 recusar oferta](telas/08-recusar-oferta.png) | 2 | F03 | `/paciente/ofertas/recusa` | Voltar sem recusar ou confirmar a decisão |
| [09 oferta recusada](telas/09-oferta-recusada.png) | 2 | F03 | `/paciente/ofertas/recusada` | Mostrar que a posição foi preservada |
| [10 preparo do exame](telas/10-preparo-do-exame.png) | 3 | F07 | `/paciente/ofertas/preparo` | Manter aceite bloqueado até confirmar o preparo |
| [11 confirmando horario](telas/11-confirmando-horario.png) | 2 | F03 | `/paciente/operacoes/:id` | Consultar andamento sem repetir o aceite |
| [12 troca confirmada](telas/12-troca-confirmada.png) | 2 | F03 | `/paciente/operacoes/:id` | Mostrar nova reserva somente após confirmação |
| [13 oferta expirada](telas/13-oferta-expirada.png) | 3 | F06 | `/paciente/ofertas/expirada` | Bloquear resposta vencida e conservar a posição |
| [14 link indisponivel](telas/14-link-indisponivel.png) | 3 | F06 | `/paciente/link/invalido` | Orientar sobre o link sem expor dados pessoais |
| [15 troca nao concluida](telas/15-troca-nao-concluida.png) | 3 | F06 | `/paciente/operacoes/:id` | Manter a reserva original após rejeição |
| [16 sem novas ofertas](telas/16-sem-novas-ofertas.png) | 3 | F06 | `/paciente/ofertas` | Explicar ausência de novas ofertas |
| [17 cancelar consulta](telas/17-cancelar-consulta.png) | 2 | F05 | `/paciente/reservas/:id/cancelar` | Cancelar ou manter o agendamento |
| [18 consulta cancelada](telas/18-consulta-cancelada.png) | 2 | F05 | `/paciente/reservas/cancelada` | Exibir confirmação e voltar às consultas |
| [19 visao geral](telas/19-visao-geral.png) | 2 | F04 | `/unidade/painel` | Abrir agenda, atividades e ocorrências |
| [20 agenda da unidade](telas/20-agenda-da-unidade.png) | 2 | F04 | `/unidade/agenda` | Filtrar por data e selecionar reserva |
| [21 fila de espera](telas/21-fila-de-espera.png) | 1 | F02 | `/unidade/fila` | Conferir prioridade clínica e ordem de entrada |
| [22 ofertas de atendimento](telas/22-ofertas-de-atendimento.png) | 2 | F04 | `/unidade/ofertas` | Filtrar ofertas e abrir resposta assistida |
| [23 falhas de entrega](telas/23-falhas-de-entrega.png) | 3 | F09 | `/unidade/falhas` | Consultar falhas sem mostrar contatos |
| [24 tentativas de entrega](telas/24-tentativas-de-entrega.png) | 3 | F09 | `/unidade/falhas/:id` | Distinguir tentativas e convocação seguinte |
| [25 historico da vaga](telas/25-historico-da-vaga.png) | 4 | F10 | `/unidade/vagas/:id/historico` | Seguir uma desistência até a última reserva |
| [26 simulador do sus](telas/26-simulador-do-sus.png) | 1 | F02 | `/unidade/simulador` | Importar e conferir duplicações em ambiente de teste |
| [27 registrar resposta](telas/27-registrar-resposta.png) | 2 | F04 | `/unidade/ofertas/:id/resposta` | Registrar aceite ou recusa com identificação do operador |
| [28 cancelar agendamento](telas/28-cancelar-agendamento.png) | 2 | F04 | `/unidade/reservas/:id/cancelar` | Confirmar liberação e verificar nova oferta |
| [29 preparo de exames](telas/29-preparo-de-exames.png) | 3 | F08 | `/unidade/exames/:id/preparo` | Editar preparo apenas com autorização |
| [30 vaga sem candidatos](telas/30-vaga-sem-candidatos.png) | 3 | F09 | `/unidade/vagas/:id` | Indicar vaga livre após esgotar candidatos |
| [31 indicadores](telas/31-indicadores.png) | 4 | F10 | `/unidade/indicadores` | Filtrar período e distinguir antecipações de novas reservas |
| [32 acesso da equipe](telas/32-acesso-da-equipe.png) | 1 | F02 | `/unidade/acesso` | Entrar com perfil da unidade e tratar acesso negado |
| [33 confirmar preparo](telas/33-confirmar-preparo.png) | 3 | F07 | `/paciente/ofertas/preparo` | Habilitar aceite após confirmação e permitir desmarcar |
| [34 carregando ofertas](telas/34-carregando-ofertas.png) | 3 | F06 | `/paciente/ofertas` | Indicar carregamento e bloquear envio |
| [35 falha na conexao](telas/35-falha-na-conexao.png) | 3 | F06 | `/paciente/ofertas` | Tentar novamente sem duplicar comandos |
| [36 resposta para exame](telas/36-resposta-para-exame.png) | 3 | F08 | `/unidade/ofertas/:id/resposta` | Registrar confirmação verbal antes de aceitar o exame |
