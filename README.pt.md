# Order Status Resilience API

[![.NET Build](https://github.com/louresb/order-status-resilience-api/actions/workflows/dotnet-build.yml/badge.svg)](https://github.com/louresb/order-status-resilience-api/actions/workflows/dotnet-build.yml)

Prova de conceito de uma integração HTTP resiliente desenvolvida com ASP.NET Core e .NET 10. A API consulta o status de um pedido em uma dependência simulada e expõe cenários de falha determinísticos para que cada estratégia de resiliência possa ser observada e testada.

## Estratégias de resiliência

O `HttpClient` tipado usa o handler de resiliência padrão de `Microsoft.Extensions.Http.Resilience`:

- Novas tentativas com espera exponencial para falhas HTTP transitórias
- Timeout por tentativa e timeout total da requisição
- Circuit breaker para interromper chamadas durante falhas repetidas
- Respostas consistentes de `503 Service Unavailable` e `504 Gateway Timeout`

O simulador é executado no próprio processo por trás de um `HttpMessageHandler`. Isso mantém o exemplo independente de portas locais, preservando o mesmo pipeline de requisição HTTP, resposta e resiliência usado para uma dependência real.

## Fluxo da requisição

```text
GET /order/status/{orderId}
        |
OrderStatusService
        |
ExternalOrderStatusClient
        |
Pipeline de resiliência padrão
        |
Serviço externo de pedidos simulado
```

## Cenários

Use o parâmetro de consulta `scenario` para reproduzir um comportamento específico:

| Cenário | Comportamento simulado | Resultado esperado |
| --- | --- | --- |
| `success` | Tem sucesso imediatamente | `200`, uma tentativa |
| `transientFailure` | Falha duas vezes e depois tem sucesso | `200`, três tentativas |
| `persistentFailure` | Sempre retorna `503` | `503` após novas tentativas |
| `timeout` | Excede o timeout em todas as tentativas | `504` após um número limitado de tentativas |

Exemplo:

```http
GET /order/status/123?scenario=transientFailure
```

```json
{
  "orderId": "123",
  "status": "shipped",
  "attempts": 3,
  "scenario": "transientFailure"
}
```

Falhas persistentes repetidas abrem o circuito. Enquanto ele permanece aberto, as requisições falham rapidamente sem chamar a dependência.

## Endpoints

- `GET /order/status/{orderId}` — consulta resiliente de status de pedidos
- `GET /external/status/{orderId}` — simulador determinístico da dependência
- `GET /health` — health check do ASP.NET Core para a dependência simulada

## Executar localmente

Requisitos: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

```bash
dotnet restore
dotnet run --project src/OrderStatusResilience.Api
```

Abra a interface do Swagger usando a URL exibida no terminal ou execute as requisições em `OrderStatusResilienceApi.http`.

## Testes

A suíte de integração verifica sucesso, recuperação por novas tentativas, esgotamento de tentativas, timeout, circuit breaker e comportamento do health check.

```bash
dotnet test --configuration Release
```

## Licença

Este projeto é licenciado sob a [Licença MIT](LICENSE).
