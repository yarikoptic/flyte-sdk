# Connector gRPC → ConnectRPC Migration: Blast Radius Analysis

## Current gRPC Usage in Connectors

### Files (4 total, ~700 lines)

| File | Lines | gRPC Features Used |
|------|-------|-------------------|
| `src/flyte/connectors/_server.py` | ~195 | `grpc.StatusCode`, `grpc.ServicerContext`, `AsyncConnectorServiceServicer`, `ConnectorMetadataServiceServicer` |
| `src/flyte/connectors/utils.py` | ~160 | `grpc.aio.server()`, `grpc.Server`, `grpc_health.v1`, servicer registration |
| `tests/flyte/connector/test_connector_service.py` | ~200 | `MagicMock(spec=grpc.ServicerContext)` |

### gRPC Patterns to Replace

1. **Server creation**: `grpc.aio.server(ThreadPoolExecutor)` → ConnectRPC/ASGI server
2. **Servicer base classes**: `AsyncConnectorServiceServicer`, `ConnectorMetadataServiceServicer` → ConnectRPC handlers
3. **Error handling**: `context.set_code(grpc.StatusCode.X)` / `context.set_details(msg)` → raise `ConnectError(code=Code.X, message=msg)`
4. **Health checks**: `grpc_health.v1` module → HTTP health endpoint or ConnectRPC health service
5. **Service registration**: `add_*Servicer_to_server()` → ConnectRPC route registration
6. **Port binding**: `server.add_insecure_port()` → ASGI/HTTP server bind

### Upstream Dependency

The connector server runs as a **standalone process** (entrypoint `c0`). Flyte's propeller component communicates with it via gRPC. Migrating the connector server to ConnectRPC requires:
- propeller to support ConnectRPC for connector communication, OR
- a dual-protocol transition period

### Risk Assessment

- **Low risk** to the SDK itself — connectors are an isolated subsystem
- **Medium risk** for compatibility — propeller must also support ConnectRPC on the connector protocol
- **Scope**: 4 files, ~700 lines of code, well-contained changes

### Recommendation

The connector migration should be coordinated with the Flyte backend team to ensure propeller can communicate via ConnectRPC with connectors before the SDK-side migration. This is not a blocker for the current PR.
