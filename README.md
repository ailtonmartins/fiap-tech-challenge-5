# fiap-tech-challenge-5

## Vaga de Volta

Reaproveitamento de consultas e exames cancelados no SUS. A proposta conecta a fila de espera a ofertas temporárias e permite antecipações sucessivas sem perder a reserva anterior.

- [Ordem de desenvolvimento dos serviços](docs/planejamento/ordem-de-desenvolvimento.md)
- [Contratos HTTP e Kafka com exemplos JSON](docs/contratos/http-e-kafka.md)

- [Plano geral, decisões, arquitetura e entregas FIAP](docs/planejamento/hackathon-fase-5.md)
- [Plano de frontend, histórias, contratos e sprints](docs/planejamento/frontend.md)
- [Mapa das 36 telas e critérios de UX/UI](ui-ux/mapa-de-telas.md)
- [Roteiro da demonstração](ui-ux/README.md) · [Galeria](ui-ux/galeria.html) · [Protótipo offline](ui-ux/Vaga-de-Volta-Offline.html)

Para navegar, baixe o HTML offline e abra-o no navegador. Ele contém os recursos visuais e usa dados fictícios. O frontend integrado está em planejamento.

### Arquitetura do MVP

Os cinco microsserviços usam Spring Data JPA, Hibernate e JDBC, cada um com seu próprio PostgreSQL. O plano mantém WebFlux nas APIs e isola as operações bloqueantes de banco.

![Comunicação entre frontend, microsserviços, Kafka e PostgreSQL](docs/planejamento/arquitetura-kafka.png)

[Ampliar o mapa em SVG](docs/planejamento/arquitetura-kafka.svg) · [PNG em alta resolução](docs/planejamento/arquitetura-kafka.png) · [Diagrama por camadas](docs/planejamento/arquitetura-comunicacao.svg)

[Visão geral e contratos de mensagens](docs/planejamento/arquitetura-completa.svg)

![Distribuição planejada das telas por sprint](docs/planejamento/telas-por-sprint.png)
