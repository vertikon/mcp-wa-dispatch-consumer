# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-wa-dispatch-consumer.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-wa-dispatch-consumer.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-wa-dispatch-consumer.state.mcp.create` - Criação de novo MCP
- `mcp-wa-dispatch-consumer.state.mcp.update` - Atualização de MCP existente
- `mcp-wa-dispatch-consumer.state.mcp.delete` - Exclusão de MCP
- `mcp-wa-dispatch-consumer.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-wa-dispatch-consumer.state.events.>` - Todos os eventos de estado
- `mcp-wa-dispatch-consumer.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-wa-dispatch-consumer.state.events.template` - Eventos relacionados a templates
- `mcp-wa-dispatch-consumer.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-wa-dispatch-consumer.state.cache.invalidate` - Invalidação de cache
- `mcp-wa-dispatch-consumer.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-wa-dispatch-consumer.mcp.generate` - Geração de projeto MCP
- `mcp-wa-dispatch-consumer.mcp.validate` - Validação de projeto MCP
- `mcp-wa-dispatch-consumer.mcp.deploy` - Deploy de projeto MCP
- `mcp-wa-dispatch-consumer.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-wa-dispatch-consumer.mcp.handlers.>` - Todos os handlers MCP
- `mcp-wa-dispatch-consumer.mcp.handlers.tools` - Handlers de tools
- `mcp-wa-dispatch-consumer.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-wa-dispatch-consumer.ai.chat` - Requisições de chat
- `mcp-wa-dispatch-consumer.ai.rag` - Operações de RAG
- `mcp-wa-dispatch-consumer.ai.memory` - Operações de memória
- `mcp-wa-dispatch-consumer.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-wa-dispatch-consumer.ai.models.>` - Operações com modelos
- `mcp-wa-dispatch-consumer.ai.models.load` - Carregamento de modelo
- `mcp-wa-dispatch-consumer.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-wa-dispatch-consumer.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-wa-dispatch-consumer.infrastructure.storage.>` - Operações de storage
- `mcp-wa-dispatch-consumer.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-wa-dispatch-consumer.services.orchestration.>` - Operações de orquestração
- `mcp-wa-dispatch-consumer.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-wa-dispatch-consumer.monitoring.metrics.>` - Publicação de métricas
- `mcp-wa-dispatch-consumer.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-wa-dispatch-consumer.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-wa-dispatch-consumer.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-wa-dispatch-consumer.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-wa-dispatch-consumer.<componente>.<evento>` ou `mcp-wa-dispatch-consumer.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-wa-dispatch-consumer-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-wa-dispatch-consumer.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-wa-dispatch-consumer.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-wa-dispatch-consumer.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-wa-dispatch-consumer.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

