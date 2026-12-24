# Vaga de Volta — Contratos HTTP e Kafka v1

[Ordem de desenvolvimento](../planejamento/ordem-de-desenvolvimento.md) · [Arquitetura e decisões](../planejamento/hackathon-fase-5.md) · [Dependências do frontend](../planejamento/frontend.md)

**Especificação proposta em 23/12/2026.** Os cinco tópicos e as operações do plano são a base. Os campos, códigos de erro, rotas internas e complementos B17–B22 são propostas para implementação e revisão. Os exemplos usam dados sintéticos. Ainda não há servidores publicados.

## Responsabilidade dos contratos

Em HTTP, o **serviço responsável** recebe a requisição e devolve a resposta. O **chamador previsto** inicia a chamada. Em Kafka, o **produtor** publica a mensagem e cada **consumidor** processa sua própria cópia por grupo.

As consultas individuais do simulador pertencem ao mesmo serviço das coleções. As importações são locais a Filas e Agendamentos. Consulte o andamento na mesma API que iniciou a carga. A escolha do provedor das duas rotas de sessão continua pendente em B17.

## Como reproduzir a antecipação

1. A inscrição i1 de p1 está associada à reserva r15. O cancelamento de r10 libera v10 e inicia a correlação c1.
2. Ofertas recebe VagaLiberada, bloqueia i1 para o1 e publica OfertaCriada. Notificações consulta os canais autorizados.
3. O paciente aceita pelo link **ou** o atendente registra o aceite. HTTP 202 devolve op1. Acompanhar a operação, sem reenviar o aceite.
4. Agendamentos consome SolicitarReserva. Se confirmar r11, libera v15 na mesma transação e mantém c1 na cascata. Se rejeitar, r15 permanece ativa. Sucesso, rejeição, recusa e falha de envio são caminhos alternativos.

## Convenções HTTP

- Caminhos relativos à API de cada serviço. Usar JSON UTF-8, datas ISO 8601 com fuso, IDs opacos em string e versão inteira para concorrência. Campos presentes são obrigatórios salvo indicação expressa. Exemplos de listas mostram a primeira página, com cursor nulo no fim. Usar query opcional `cursor` e `limite` após a primeira página.
- A sessão autenticada determina titular, perfil e unidade. Bearer de serviço nas rotas internas. Token de oferta no corpo de POST /respostas e POST /links/consulta ou em `X-Oferta-Token` para ler o preparo. Não enviar token na URL, logs ou Kafka. O link não consome o token ao abrir.
- Em comandos HTTP de negócio exigir `Idempotency-Key` distinta por intenção. Vincular à identidade, rota e hash do corpo. Repetição idêntica recupera o resultado autorizado. Mesma chave com dados diferentes retorna 409. Um token já consumido não autoriza novo acesso. Consultar a operação com a sessão do titular, do atendente autorizado ou credencial de acompanhamento restrita emitida no aceite por link.
- Propagar `X-Correlation-Id` entre serviços e na resposta. Gerar se ausente. O identificador da cascata acompanha os eventos. A credencial de acompanhamento e o mecanismo de sessão dependem da definição de identidade B17.
- As rotas com parâmetros mostram valores concretos na query e nomes entre chaves no caminho. A linha de entrada descreve os parâmetros. GET não possui corpo. Os erros comuns estão no final.

Exemplo de chamada do frontend para `appointment-service` para cancelar a reserva, com host e credencial ilustrativos.

```http
POST /reservas/r10/cancelamento HTTP/1.1
Host: agendamentos.example.org
Content-Type: application/json
Authorization: Bearer <sessao-da-unidade>
Idempotency-Key: cancelar-r10-01
X-Correlation-Id: c1

{"motivo":"DESISTENCIA","versao":1}
```

## 1. Simulador SUS · sus-simulator-service

Somente importadores autorizados. Para cada coleção, o GET individual pelo ID devolve o objeto dentro de `itens` sem o envelope, ou 404 se ausente. Não sobrescrever alterações locais na reimportação.

### `GET /pacientes`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `waiting-list-service`

Consulta individual de exemplo — `GET /pacientes/p1`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "pacienteId": "p1",
      "nome": "Ana Souza"
    }
  ],
  "proximoCursor": null
}
```

### `GET /unidades`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `waiting-list-service` e `appointment-service`

Consulta individual de exemplo — `GET /unidades/u1`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "unidadeId": "u1",
      "nome": "UBS Norte"
    }
  ],
  "proximoCursor": null
}
```

### `GET /profissionais`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `appointment-service`

Consulta individual de exemplo — `GET /profissionais/m1`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "profissionalId": "m1",
      "unidadeId": "u1",
      "especialidadeId": "cardio"
    }
  ],
  "proximoCursor": null
}
```

### `GET /especialidades`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `waiting-list-service` e `appointment-service`

Consulta individual de exemplo — `GET /especialidades/cardio`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "especialidadeId": "cardio",
      "nome": "Cardiologia"
    }
  ],
  "proximoCursor": null
}
```

### `GET /agendas`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `appointment-service`

Consulta individual de exemplo — `GET /agendas/a1`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "agendaId": "a1",
      "profissionalId": "m1",
      "vagaId": "v10",
      "unidadeId": "u1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "inicio": "2027-01-10T14:30:00-03:00",
      "reservaId": "r10",
      "pacienteId": "p2",
      "versao": 1
    }
  ],
  "proximoCursor": null
}
```

### `GET /encaminhamentos`

**Serviço responsável** · `sus-simulator-service`  
**Chamador previsto** · `waiting-list-service`

Consulta individual de exemplo — `GET /encaminhamentos/e1`.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "encaminhamentoId": "e1",
      "pacienteId": "p1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "prioridade": "ALTA"
    }
  ],
  "proximoCursor": null
}
```

## 2. Filas · waiting-list-service

### `POST /inscricoes`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · Frontend web

Paciente autenticado. A prioridade vem da regulação.

**Corpo da requisição**

```json
{
  "encaminhamentoId": "e1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "unidadesAutorizadas": [
    "u1",
    "u2"
  ],
  "canalPreferencial": "WHATSAPP",
  "alternativas": [
    "SMS"
  ],
  "reservaOriginalId": "r15"
}
```

**Retorno HTTP 201**

```json
{
  "inscricaoId": "i1",
  "filaId": "f1",
  "encaminhamentoId": "e1",
  "pacienteId": "p1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "prioridade": "ALTA",
  "unidadesAutorizadas": [
    "u1",
    "u2"
  ],
  "canalPreferencial": "WHATSAPP",
  "alternativas": [
    "SMS"
  ],
  "entradaEm": "2026-12-03T08:00:00-03:00",
  "estado": "ATIVA",
  "reservaOriginalId": "r15"
}
```

Sem reserva anterior, enviar reservaOriginalId nulo. Exigir ao menos uma unidade e um canal preferencial. Alternativas são ordenadas e não podem repetir o preferencial. Inscrição ativa duplicada gera 409.

### `GET /filas/{id}/inscricoes?unidadeId=u1`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · Frontend web

Atendente da unidade. id = f1. Ordenar por prioridade clínica e entrada.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "inscricaoId": "i1",
      "pacienteId": "p1",
      "prioridade": "ALTA",
      "entradaEm": "2026-12-03T08:00:00-03:00",
      "estado": "ATIVA"
    }
  ],
  "proximoCursor": null
}
```

### `GET /me/inscricoes`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · Frontend web

Titular · B19.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "inscricaoId": "i1",
      "filaId": "f1",
      "encaminhamentoId": "e1",
      "pacienteId": "p1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "prioridade": "ALTA",
      "unidadesAutorizadas": [
        "u1",
        "u2"
      ],
      "canalPreferencial": "WHATSAPP",
      "alternativas": [
        "SMS"
      ],
      "entradaEm": "2026-12-03T08:00:00-03:00",
      "estado": "ATIVA",
      "reservaOriginalId": "r15"
    }
  ],
  "proximoCursor": null
}
```

### `PUT /inscricoes/{id}/preferencias`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · Frontend web

Titular de i1 · B19.

**Corpo da requisição**

```json
{
  "unidadesAutorizadas": [
    "u1",
    "u2"
  ],
  "canalPreferencial": "WHATSAPP",
  "alternativas": [
    "SMS"
  ]
}
```

**Retorno HTTP 200**

```json
{
  "unidadesAutorizadas": [
    "u1",
    "u2"
  ],
  "canalPreferencial": "WHATSAPP",
  "alternativas": [
    "SMS"
  ]
}
```

### `POST /interno/selecoes`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · `offer-service`

Ofertas solicita bloqueio para o1.

**Corpo da requisição**

```json
{
  "vagaId": "v10",
  "unidadeId": "u1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "inicio": "2027-01-10T14:30:00-03:00",
  "ofertaId": "o1",
  "liberacaoId": "l1"
}
```

**Retorno HTTP 200**

```json
{
  "inscricaoId": "i1",
  "pacienteId": "p1",
  "ofertaId": "o1",
  "reservaOriginalId": "r15",
  "estado": "BLOQUEADA"
}
```

Sem elegíveis, retornar 204 sem corpo. Repetir a mesma seleção devolve o mesmo resultado. Impedir duas ofertas simultâneas ao inscrito.

### `POST /interno/selecoes/{ofertaId}/liberacao`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · `offer-service`

Ofertas libera o bloqueio de o1.

**Corpo da requisição**

```json
{
  "motivo": "RECUSA",
  "liberacaoId": "l1"
}
```

**Retorno HTTP 200**

```json
{
  "inscricaoId": "i1",
  "estado": "ATIVA",
  "excluidaDaLiberacao": "l1"
}
```

RECUSA, EXPIRACAO e FALHA_ENTREGA excluem apenas desta rodada. Preservar data de entrada. Na rejeição da reserva, Filas desbloqueia pelo evento de resultado.

### `GET /interno/inscricoes/{id}/canais`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · `notification-service`

Notificações consulta i1. Apenas canais de simulação.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "preferencial": "WHATSAPP",
  "alternativas": [
    "SMS"
  ]
}
```

## 3. Agendamentos · appointment-service

### `GET /agenda?unidadeId=u1&data=2027-01-10&procedimentoId=cardio`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · Frontend web

Atendente · B18. Data local da unidade.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "vagaId": "v10",
      "unidadeId": "u1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "inicio": "2027-01-10T14:30:00-03:00",
      "reservaId": "r10",
      "pacienteId": "p2",
      "estado": "CONFIRMADA",
      "versao": 1
    }
  ],
  "proximoCursor": null
}
```

### `GET /reservas/{id}`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · Frontend web

Titular ou atendente autorizado. id = r10.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "vagaId": "v10",
  "unidadeId": "u1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "inicio": "2027-01-10T14:30:00-03:00",
  "reservaId": "r10",
  "pacienteId": "p2",
  "estado": "CONFIRMADA",
  "versao": 1
}
```

### `GET /me/reservas`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · Frontend web

Titular p1 · B18.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "vagaId": "v15",
      "unidadeId": "u1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "inicio": "2027-01-15T09:00:00-03:00",
      "reservaId": "r15",
      "pacienteId": "p1",
      "estado": "CONFIRMADA",
      "versao": 3
    }
  ],
  "proximoCursor": null
}
```

### `POST /reservas/{id}/cancelamento`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · Frontend web

Titular ou unidade de r10.

**Corpo da requisição**

```json
{
  "motivo": "DESISTENCIA",
  "versao": 1
}
```

**Retorno HTTP 200**

```json
{
  "reservaId": "r10",
  "estado": "CANCELADA",
  "liberacaoId": "l1",
  "vagaId": "v10",
  "correlacaoId": "c1"
}
```

Gravar VagaLiberada na outbox junto ao cancelamento. Horário passado ou versão divergente gera 409.

### `GET /interno/vagas/{id}?reservaOriginalId=r15`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · `offer-service`

Ofertas consulta v10. Parâmetro opcional quando não há reserva prévia.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "vagaId": "v10",
  "unidadeId": "u1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "inicio": "2027-01-10T14:30:00-03:00",
  "disponivel": true,
  "versaoVaga": 2,
  "versaoOriginal": 3,
  "exigePreparo": false
}
```

### `PUT /unidades/{unidadeId}/procedimentos/{id}/preparo`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · Frontend web

Gestor autorizado · B20. u1 e exame-x. Dados de teste.

**Corpo da requisição**

```json
{
  "procedimentoId": "exame-x",
  "unidadeId": "u1",
  "exigePreparo": true,
  "antecedenciaMinutos": 120,
  "orientacao": "Consulte a ficha fictícia da unidade."
}
```

**Retorno HTTP 200**

```json
{
  "procedimentoId": "exame-x",
  "unidadeId": "u1",
  "exigePreparo": true,
  "antecedenciaMinutos": 120,
  "orientacao": "Consulte a ficha fictícia da unidade.",
  "versao": 2
}
```

### `GET /interno/operacoes/{id}`

**Serviço responsável** · `appointment-service`  
**Chamador previsto** · `offer-service`

Ofertas reconcilia op1 após timeout.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "operacaoId": "op1",
  "estado": "CONFIRMADA",
  "reservaId": "r11"
}
```

Usar os estados da operação pública. Se o comando ainda não chegou, 404 não equivale a rejeição. Manter a pendência e reconciliar.

## 4. Ofertas · offer-service

### `GET /me/ofertas`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Somente o titular.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "ofertaId": "o1",
      "vagaId": "v10",
      "unidadeId": "u1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "inicio": "2027-01-10T14:30:00-03:00",
      "estado": "ABERTA",
      "venceEm": "2027-01-10T12:10:00-03:00",
      "inicioOriginal": "2027-01-15T09:00:00-03:00",
      "exigePreparo": false
    }
  ],
  "proximoCursor": null
}
```

### `GET /ofertas?unidadeId=u1&estado=ABERTA`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Atendente · B18. Aceitar filtro adicional por procedimentoId.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "ofertaId": "o1",
      "vagaId": "v10",
      "unidadeId": "u1",
      "tipo": "CONSULTA",
      "procedimentoId": "cardio",
      "inicio": "2027-01-10T14:30:00-03:00",
      "estado": "ABERTA",
      "venceEm": "2027-01-10T12:10:00-03:00",
      "inicioOriginal": "2027-01-15T09:00:00-03:00",
      "exigePreparo": false
    }
  ],
  "proximoCursor": null
}
```

### `POST /links/consulta`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Portador do link · B22. Consulta sem consumir o token.

**Corpo da requisição**

```json
{
  "token": "<token-ficticio>"
}
```

**Retorno HTTP 200**

```json
{
  "ofertaId": "o1",
  "vagaId": "v10",
  "unidadeId": "u1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "inicio": "2027-01-10T14:30:00-03:00",
  "estado": "ABERTA",
  "venceEm": "2027-01-10T12:10:00-03:00",
  "inicioOriginal": "2027-01-15T09:00:00-03:00",
  "exigePreparo": false
}
```

Link inválido ou usado retorna 401 e vencido retorna 410. Não expor contatos ou dados do titular.

### `GET /ofertas/{id}/preparo`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Token válido ou atendente autorizado. Exemplo independente de exame o2.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "procedimentoId": "exame-x",
  "unidadeId": "u1",
  "exigePreparo": true,
  "antecedenciaMinutos": 120,
  "orientacao": "Consulte a ficha fictícia da unidade.",
  "ofertaId": "o2",
  "inicio": "2027-01-10T14:00:00-03:00",
  "venceEm": "2027-01-10T12:00:00-03:00"
}
```

Usar o menor limite entre prazo normal e início menos preparo. No exemplo, a oferta emitida às 11h55 encerra às 12h. Não aceitar exatamente no vencimento.

### `POST /respostas`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Paciente pelo link. Para exame com preparo exigir preparoConfirmado verdadeiro.

**Corpo da requisição**

```json
{
  "token": "<token-ficticio>",
  "decisao": "ACEITAR",
  "preparoConfirmado": false
}
```

**Retorno HTTP 202**

```json
{
  "operacaoId": "op1",
  "estado": "PENDENTE",
  "consulta": "/operacoes/op1",
  "credencialAcompanhamento": "<somente-leitura-op1>"
}
```

Responder com Location: /operacoes/op1. A credencial restrita é uma proposta para consultar o resultado sem reutilizar o token. Na recusa, não exigir confirmação de preparo.

### `POST /respostas`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Caminho alternativo pelo link.

**Corpo da requisição**

```json
{
  "token": "<token-ficticio>",
  "decisao": "RECUSAR"
}
```

**Retorno HTTP 200**

```json
{
  "ofertaId": "o1",
  "estado": "RECUSADA",
  "posicaoPreservada": true
}
```

### `POST /ofertas/{id}/aceite`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Atendente da unidade de o1. Obter operador da sessão.

**Corpo da requisição**

```json
{
  "preparoConfirmado": false
}
```

**Retorno HTTP 202**

```json
{
  "operacaoId": "op1",
  "estado": "PENDENTE",
  "consulta": "/operacoes/op1"
}
```

Para exame que exige preparo, enviar true somente após confirmação do paciente. Falta de confirmação gera 422.

### `POST /ofertas/{id}/recusa`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Atendente da unidade de o1.

**Corpo da requisição**

```json
{}
```

**Retorno HTTP 200**

```json
{
  "ofertaId": "o1",
  "estado": "RECUSADA",
  "posicaoPreservada": true
}
```

### `GET /operacoes/{id}`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Titular, atendente autorizado ou credencial de acompanhamento de op1.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "operacaoId": "op1",
  "estado": "CONFIRMADA",
  "reservaId": "r11",
  "inicio": "2027-01-10T14:30:00-03:00"
}
```

Enquanto aguarda, retornar o objeto PENDENTE acima. Rejeição também retorna HTTP 200 com o estado final abaixo. Não repetir o aceite.


```json
{
  "operacaoId": "op1",
  "estado": "REJEITADA",
  "motivo": "VAGA_INDISPONIVEL",
  "reservaOriginalId": "r15"
}
```

### `GET /interno/ofertas/{id}`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · `notification-service`

Notificações consulta o1 antes de cada tentativa.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "ofertaId": "o1",
  "vagaId": "v10",
  "unidadeId": "u1",
  "tipo": "CONSULTA",
  "procedimentoId": "cardio",
  "inicio": "2027-01-10T14:30:00-03:00",
  "estado": "ABERTA",
  "venceEm": "2027-01-10T12:10:00-03:00",
  "inicioOriginal": "2027-01-15T09:00:00-03:00",
  "exigePreparo": false,
  "inscricaoId": "i1"
}
```

Se encerrada ou vencida, não enviar. Entrega segura do link ao canal simulado ainda depende do mecanismo de identidade. Nunca enviar o token via Kafka.

### `GET /vagas/{id}/historico`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Equipe da unidade de v10.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "vagaId": "v10",
  "correlacaoId": "c1",
  "eventos": [
    {
      "tipo": "VagaLiberada",
      "em": "2027-01-10T12:00:00-03:00"
    },
    {
      "tipo": "OfertaCriada",
      "em": "2027-01-10T12:00:00-03:00"
    },
    {
      "tipo": "ReservaConfirmada",
      "em": "2027-01-10T12:02:01-03:00"
    }
  ]
}
```

### `GET /unidades/{id}/falhas-de-entrega`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Atendente de u1. Cenário alternativo sem entrega.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "ofertaId": "o1",
      "canais": [
        "WHATSAPP",
        "SMS"
      ],
      "ocorreuEm": "2027-01-10T12:01:00-03:00",
      "estado": "FALHA_ENTREGA"
    }
  ],
  "proximoCursor": null
}
```

### `GET /indicadores?unidadeId=u1&de=2027-01-01&ate=2027-01-31`

**Serviço responsável** · `offer-service`  
**Chamador previsto** · Frontend web

Gestor da unidade. Datas locais inclusivas, horários encerrados.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "liberadas": 3,
  "recuperadas": 3,
  "percentualRecuperado": 100,
  "antecipacoes": 2,
  "novosAgendamentos": 1,
  "tempoMedioSegundos": 180,
  "atualizadoEm": "2027-02-01T10:00:00-03:00"
}
```

Contar vagas distintas na janela. Sem denominador, retornar percentualRecuperado nulo. Sem recuperações, tempoMedioSegundos nulo.

## 5. Notificações · notification-service

### `GET /interno/ofertas/{id}/tentativas`

**Serviço responsável** · `notification-service`  
**Chamador previsto** · `offer-service`

Consulta interna autorizada de o1 · B20. A API de Ofertas pode intermediar a leitura para a unidade.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "canal": "WHATSAPP",
      "tentativa": 1,
      "resultado": "FALHA_TRANSITORIA",
      "em": "2027-01-10T12:00:10-03:00"
    }
  ],
  "proximoCursor": null
}
```

Alternativas de resultado — SUCESSO, FALHA_TRANSITORIA e FALHA_DEFINITIVA. Encerrar após o primeiro sucesso. Ausência de resposta não significa falha.

## 6. Sessão, catálogos e importação · complementos do frontend

Interfaces lógicas propostas. Definir o provedor de sessão B17 e a integração dos controles de demonstração B21 sem criar outro microsserviço obrigatório.

### `POST /sessoes`

**Serviço responsável** · A definir em B17 — provedor de identidade e sessão  
**Chamador previsto** · Frontend web

B17. Apenas credenciais fictícias.

**Corpo da requisição**

```json
{
  "email": "equipe@example.org",
  "senha": "<senha-de-teste>"
}
```

**Retorno HTTP 201**

```json
{
  "perfil": "ATENDENTE",
  "unidadeId": "u1",
  "accessToken": "<token-de-sessao>",
  "expiraEm": "2027-01-10T12:30:00-03:00"
}
```

### `DELETE /sessoes/atual`

**Serviço responsável** · A definir em B17 — provedor de identidade e sessão  
**Chamador previsto** · Frontend web

Usuário autenticado.

Sem corpo de requisição.

**Retorno HTTP 204**

Sem corpo.

### `GET /catalogos/unidades?procedimentoId=cardio`

**Serviço responsável** · `waiting-list-service`  
**Chamador previsto** · Frontend web

Filas · B19. Unidades autorizáveis para o procedimento.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "itens": [
    {
      "unidadeId": "u1",
      "nome": "UBS Norte"
    }
  ],
  "proximoCursor": null
}
```

### `POST /importacoes`

**Serviço responsável** · `waiting-list-service` e `appointment-service` (cada serviço expõe sua própria rota)  
**Chamador previsto** · Frontend de demonstração

B21. Acionar em Filas e Agendamentos somente no ambiente de demonstração.

**Corpo da requisição**

```json
{
  "cenario": "cascata",
  "loteId": "lote1"
}
```

**Retorno HTTP 202**

```json
{
  "importacaoId": "imp1",
  "estado": "PENDENTE"
}
```

### `GET /importacoes/{id}`

**Serviço responsável** · `waiting-list-service` e `appointment-service` (cada serviço expõe sua própria rota)  
**Chamador previsto** · Frontend de demonstração

Consultar imp1 no mesmo serviço importador.

Sem corpo de requisição.

**Retorno HTTP 200**

```json
{
  "importacaoId": "imp1",
  "estado": "CONCLUIDA",
  "inseridos": 3,
  "duplicados": 0
}
```

Em falha, informar FALHOU e preservar o último lote completo. Não expor endpoints de carga fora da demonstração.

## 7. Erros HTTP

Mesmo formato em todas as APIs. O cliente decide pelo código estável. Não retornar exceções, credenciais ou informações clínicas.


```json
{
  "status": 422,
  "codigo": "PREPARO_NAO_CONFIRMADO",
  "mensagem": "Confirme o preparo para aceitar o exame.",
  "correlacaoId": "c2",
  "campos": [
    {
      "campo": "preparoConfirmado",
      "motivo": "OBRIGATORIO"
    }
  ]
}
```

| HTTP | Código de exemplo | Tratamento |
|---|---|---|
| 400 | REQUISICAO_INVALIDA | Corrigir JSON ou parâmetros. |
| 401 | CREDENCIAL_INVALIDA | Solicitar acesso válido sem expor o titular. |
| 403 | UNIDADE_NAO_AUTORIZADA | Impedir acesso fora do escopo. |
| 404 | RECURSO_NAO_ENCONTRADO | Conferir referência. Ausência de operação interna não confirma rejeição. |
| 409 | OFERTA_ENCERRADA ou CHAVE_REUTILIZADA | Atualizar estado e evitar comando duplicado. |
| 410 | OFERTA_EXPIRADA | Encerrar interação e preservar inscrição. |
| 422 | PREPARO_NAO_CONFIRMADO | Corrigir a regra de negócio antes de nova tentativa. |
| 503 | SERVICO_INDISPONIVEL | Manter estado conhecido e reconciliar pedidos de resultado incerto. |

## 8. Mensagens Kafka

O valor de cada registro é o JSON completo abaixo. A chave Kafka fica fora do JSON. O retorno de um comando assíncrono chega em outro registro. A confirmação de publicação do broker não confirma uma reserva.

| Tópico | Chave | Serviço produtor | Serviços consumidores | Grupos | Mensagem |
|---|---|---|---|---|---|
| `vagas.liberadas.v1` | `vagaId` | `appointment-service` | `offer-service` | ofertas | VagaLiberada |
| `ofertas.criadas.v1` | `ofertaId` | `offer-service` | `notification-service` | notificacoes | OfertaCriada |
| `notificacoes.falhas.v1` | `ofertaId` | `notification-service` | `offer-service` | ofertas | NotificacaoFalhou |
| `reservas.comandos.v1` | `vagaId` | `offer-service` | `appointment-service` | agendamentos | SolicitarReserva |
| `reservas.resultados.v1` | `vagaId` | `appointment-service` | `offer-service` e `waiting-list-service` | ofertas / filas | ReservaConfirmada ou ReservaRejeitada |

**Envelope comum.** mensagemId identifica a entrega lógica e permanece estável em reprocessamentos. tipo discrimina o payload. versao é a versão inteira do contrato. ocorridoEm registra o instante. correlacaoId rastreia a cascata. causaId referencia o comando HTTP ou a mensagem que originou o registro. Uma alteração incompatível exige nova versão do tópico. Omitir contatos, tokens, nomes e instruções clínicas.

### VagaLiberada

**Serviço produtor** · `appointment-service`  
**Serviço consumidor** · `offer-service`  
**Grupo consumidor** · `ofertas`

`vagas.liberadas.v1` · chave `v10`


```json
{
  "mensagemId": "m1",
  "tipo": "VagaLiberada",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:00:00-03:00",
  "correlacaoId": "c1",
  "causaId": "cancelar-r10-01",
  "payload": {
    "vagaId": "v10",
    "unidadeId": "u1",
    "tipo": "CONSULTA",
    "procedimentoId": "cardio",
    "inicio": "2027-01-10T14:30:00-03:00",
    "liberacaoId": "l1",
    "versaoVaga": 2,
    "motivo": "CANCELAMENTO"
  }
}
```

**Efeito esperado.** Ofertas seleciona o próximo elegível. Se a fila acabar, manter vaga livre e sinalizar a unidade sem criar oferta.

### OfertaCriada

**Serviço produtor** · `offer-service`  
**Serviço consumidor** · `notification-service`  
**Grupo consumidor** · `notificacoes`

`ofertas.criadas.v1` · chave `o1`


```json
{
  "mensagemId": "m2",
  "tipo": "OfertaCriada",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:00:00-03:00",
  "correlacaoId": "c1",
  "causaId": "m1",
  "payload": {
    "ofertaId": "o1",
    "inscricaoId": "i1",
    "vagaId": "v10",
    "liberacaoId": "l1",
    "venceEm": "2027-01-10T12:10:00-03:00"
  }
}
```

**Efeito esperado.** Notificações consulta o estado e os canais. Sucesso é registrado localmente. Não há evento de sucesso previsto no MVP.

### NotificacaoFalhou

**Serviço produtor** · `notification-service`  
**Serviço consumidor** · `offer-service`  
**Grupo consumidor** · `ofertas`

`notificacoes.falhas.v1` · chave `o1`


```json
{
  "mensagemId": "m3",
  "tipo": "NotificacaoFalhou",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:01:00-03:00",
  "correlacaoId": "c1",
  "causaId": "m2",
  "payload": {
    "ofertaId": "o1",
    "inscricaoId": "i1",
    "vagaId": "v10",
    "canaisTentados": [
      "WHATSAPP",
      "SMS"
    ],
    "motivo": "CANAIS_ESGOTADOS"
  }
}
```

**Efeito esperado.** Ramo alternativo ao aceite. Registrar ocorrência. Somente se o1 ainda estiver aberta e no prazo, encerrar, desbloquear i1 e buscar outro candidato para l1.

### SolicitarReserva

**Serviço produtor** · `offer-service`  
**Serviço consumidor** · `appointment-service`  
**Grupo consumidor** · `agendamentos`

`reservas.comandos.v1` · chave `v10`


```json
{
  "mensagemId": "m4",
  "tipo": "SolicitarReserva",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:02:00-03:00",
  "correlacaoId": "c1",
  "causaId": "op1",
  "payload": {
    "ofertaId": "o1",
    "inscricaoId": "i1",
    "vagaId": "v10",
    "operacaoId": "op1",
    "pacienteId": "p1",
    "versaoVaga": 2,
    "procedimentoId": "cardio",
    "reservaOriginalId": "r15",
    "versaoOriginal": 3,
    "aceitoEm": "2027-01-10T12:02:00-03:00",
    "preparoConfirmado": false
  }
}
```

**Efeito esperado.** Agendamentos responde com exatamente um resultado lógico por operacaoId. Sem antecipação, reservaOriginalId e versaoOriginal são nulos. Resultado atrasado mantém o estado pendente até reconciliação.

### ReservaConfirmada

**Serviço produtor** · `appointment-service`  
**Serviços consumidores** · `offer-service` e `waiting-list-service`  
**Grupos independentes** · `ofertas` e `filas`, respectivamente

`reservas.resultados.v1` · chave `v10`


```json
{
  "mensagemId": "m5",
  "tipo": "ReservaConfirmada",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:02:01-03:00",
  "correlacaoId": "c1",
  "causaId": "m4",
  "payload": {
    "ofertaId": "o1",
    "inscricaoId": "i1",
    "vagaId": "v10",
    "operacaoId": "op1",
    "reservaOriginalId": "r15",
    "reservaId": "r11",
    "vagaAnteriorId": "v15"
  }
}
```

**Efeito esperado.** Ofertas conclui op1 e Filas encerra i1. Na troca, a mesma transação grava a liberação do horário anterior na outbox. Sem reserva anterior, vagaAnteriorId é nulo.

### ReservaRejeitada

**Serviço produtor** · `appointment-service`  
**Serviços consumidores** · `offer-service` e `waiting-list-service`  
**Grupos independentes** · `ofertas` e `filas`, respectivamente

`reservas.resultados.v1` · chave `v10`


```json
{
  "mensagemId": "m6",
  "tipo": "ReservaRejeitada",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:02:01-03:00",
  "correlacaoId": "c1",
  "causaId": "m4",
  "payload": {
    "ofertaId": "o1",
    "inscricaoId": "i1",
    "vagaId": "v10",
    "operacaoId": "op1",
    "reservaOriginalId": "r15",
    "motivo": "VAGA_INDISPONIVEL"
  }
}
```

**Efeito esperado.** Caminho alternativo ao sucesso. Ofertas rejeita op1 e reavalia v10. Filas desbloqueia i1. Preservar r15 e não publicar nova liberação.

### VagaLiberada · continuação da cascata

**Serviço produtor** · `appointment-service`  
**Serviço consumidor** · `offer-service`  
**Grupo consumidor** · `ofertas`

`vagas.liberadas.v1` · chave `v15`


```json
{
  "mensagemId": "m7",
  "tipo": "VagaLiberada",
  "versao": 1,
  "ocorridoEm": "2027-01-10T12:02:01-03:00",
  "correlacaoId": "c1",
  "causaId": "m5",
  "payload": {
    "vagaId": "v15",
    "unidadeId": "u1",
    "tipo": "CONSULTA",
    "procedimentoId": "cardio",
    "inicio": "2027-01-15T09:00:00-03:00",
    "liberacaoId": "l2",
    "versaoVaga": 4,
    "motivo": "ANTECIPACAO"
  }
}
```

**Efeito esperado.** Abrir outra seleção com nova chave de vaga e a correlação c1. A ordem entre tópicos não é garantida.

## 9. Garantias e testes de contrato

- Persistir a alteração e a outbox na mesma transação JPA local. Deduplicar por grupo e mensagemId com o efeito local antes de confirmar o offset. Impor unicidade de operacaoId no resultado. O transporte pode reenviar mensagens.
- Após retentativas técnicas limitadas, enviar para `<topico>.<grupo>.dlt` com chave e valor originais. Cabeçalhos propostos — `original-topic`, `original-partition`, `original-offset`, `consumer-group` e `error-code`. Reprocessar somente no grupo afetado. Rejeição, recusa e expiração são resultados de negócio.
- Testar m1 → m2 → m4 → m5 e m7. Repetir m4 e m5 sem duplicar reserva ou liberação. No ramo m6, testar que r15 continua válida. No ramo m3, garantir avanço único. Se m3 chegar depois de um aceite, não cancelar a reserva.
- Em dois aceites concorrentes por link e operador, permitir somente uma transição. Com 202 e perda de conexão, consultar op1. Em falha de Filas após m5, garantir que Ofertas conclua independentemente e Filas possa retomar.
- Validar nos dois lados o isolamento de unidade, resposta vazia, expiração no instante limite, preparo obrigatório, token consumido e ausência de dados sensíveis nos registros.

