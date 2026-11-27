# Web2API Universal Gateway

## Princípio

O produto transforma aplicações web autenticadas em uma API estável. O consumidor não conhece o fornecedor, o LIS, o portal, o navegador ou o mecanismo de login.

```text
Admin configura aplicação web
        ↓
Gateway mantém sessão autenticada
        ↓
Worker executa fluxo web/API
        ↓
Gateway normaliza o resultado
        ↓
Consumidor recebe API REST/OpenAPI
```

O contrato público não contém nomes de fornecedores. `connection_id` é apenas um identificador opaco, controlado pelo administrador.

## Planes

### Plano administrativo

O protótipo disponibiliza uma tela mínima em `/admin/login`. Após autenticação, o administrador informa endpoint, usuário, senha e seleciona o driver. Os drivers exibidos são `cyberlims`, `clab` e `toplab`; somente `clab` está habilitado na primeira versão.

Na tela `/admin/tokens`, o administrador cadastra aplicativos consumidores e gera tokens. O token completo é mostrado uma única vez; o banco guarda somente seu hash. Esses tokens são usados no header `Authorization: Bearer` pelos SDKs e aplicativos externos.

Usado pelo painel administrativo para configurar uma aplicação web:

```http
POST   /admin/v1/connections
GET    /admin/v1/connections
GET    /admin/v1/connections/{connection_id}
PATCH  /admin/v1/connections/{connection_id}
DELETE /admin/v1/connections/{connection_id}
POST   /admin/v1/connections/{connection_id}/test
```

O cadastro contém endpoint inicial, método de autenticação, perfil e definição das operações. Usuário, senha, client secret, cookies e tokens nunca são retornados pela API.

As conexões CLaB possuem um tenant/realm explícito:

```text
Credenciado  fluxo PCL/coleta
Apoio        Trace administrativo
```

O tenant define o caminho da aplicação e do refresh OIDC. A operação `get_admin_sample_trace` usa o tenant configurado e não altera o fluxo `Credenciado`.

### Plano de consumo

Aplicativos Android, web, desktop ou backend usam um token de consumo. O cliente mantém sua própria fila, retry e monitoramento.

Consultas ao endpoint RENACH read-only do Auditor são manuais e unitárias. O Web2API não deve executá-las durante sincronização automática, polling ou processamento em lote. Cada chamada deve resultar de uma ação explícita do usuário para um único número de laudo.

```http
GET  /v1/capabilities
POST /v1/invoke/{operation_id}
GET  /v1/artifacts/{artifact_id}
```

O token determina quais conexões e operações o consumidor pode usar. O cliente não informa credenciais da aplicação web.

## Driver CLaB sem navegador

O driver CLaB opera por HTTP. A conexão administrativa pode receber, de forma opcional, um cookie de sessão e um refresh token OIDC. Esses valores são armazenados cifrados e nunca são retornados.

Cada conexão define `auth_mode`:

```text
manual     HTTP direto com cookie/refresh token; não requer Playwright
playwright navegador/CDP; requer que o runtime tenha o adaptador instalado
```

O modo manual é o padrão e permite executar o serviço em ambientes sem navegador. A seleção Playwright não instala nem torna o pacote obrigatório; se o runtime não possuir o recurso, a execução falha com `AUTH_MODE_PLAYWRIGHT_REQUIRES_PLAYWRIGHT_RUNTIME`.

Quando o access token não for mais aceito, o driver usa:

```http
POST /Credenciado/Token
Content-Type: application/json
```

```json
{"rt":"<refresh-token>"}
```

O novo `access_token`, `refresh_token` e `user_context` substituem os valores da sessão em memória. Relatórios RENACH também são obtidos por HTTP direto no Telerik Report Server, sem Playwright ou navegador.

## Capabilities e invocation

`GET /v1/capabilities` retorna todos os métodos de leitura mapeados para a conexão autorizada. O SDK usa esse catálogo para descobrir parâmetros, filtros, paginação e schemas.

```http
POST /v1/invoke/{operation_id}
Authorization: Bearer <consumer-token>
Content-Type: application/json
```

```json
{
  "connection_id": "conn_01J...",
  "parameters": {
    "cpf": "...",
    "limit": 50,
    "offset": 0
  }
}
```

O Web2API executa o método e devolve a resposta. A fila, retry e monitoramento pertencem ao aplicativo consumidor e não fazem parte do contrato público.

## Operações genéricas

As operações são declaradas na configuração administrativa, não codificadas com nomes de fornecedores:

```text
list_records
get_record
get_document
get_status
list_events
download_artifact
get_custody_history
get_sample_trace
get_admin_sample_trace
list_admin_control_collections
list_admin_released_reports
list_admin_reports
list_admin_transport
list_admin_production
list_admin_occurrences
get_renach_status
get_renach_receipt
```

Cada operação possui:

- parâmetros de entrada;
- tipo de cada parâmetro;
- filtros permitidos;
- paginação;
- fluxo de autenticação;
- passos de navegador ou chamadas HTTP;
- mapeamento do resultado;
- evidências exigidas.

`list_records` preserva os campos observados do LIS e acrescenta `collection_site` normalizado para consumo do monitor SLA:

```json
{
  "collection_site": {
    "id": "7",
    "name": "GRALAB",
    "code": "7",
    "laboratory_id": "7",
    "laboratory_name": "GRALAB"
  }
}
```

O mapeamento usa os campos observados na listagem `Exames`:

```text
collection_site.id             <- postocoletaid
collection_site.name           <- empresafilial1_title || empresa1_titlesmall || entidade1_displayname
collection_site.code           <- postocoletaid
collection_site.laboratory_id   <- empresafilialid
collection_site.laboratory_name <- empresafilial1_title || empresa1_titlesmall || entidade1_displayname
```

## Autenticação da aplicação web

O gateway suporta adaptadores internos:

```text
oidc_authorization_code
oidc_refresh_token
form_login
session_cookie
client_certificate
manual_intervention
```

Playwright/CDP é usado somente quando o fluxo web exigir navegador, MFA ou sessão. Quando o token/cookie puder ser renovado, o worker usa HTTP direto.

## Tokens de consumo

```http
POST /admin/v1/tokens
GET  /admin/v1/tokens
DELETE /admin/v1/tokens/{token_id}
```

Scopes:

```text
operations:discover
operations:execute
results:read
artifacts:read
```

`jobs` é uma implementação interna da fila e não faz parte das permissões públicas do consumidor.

O banco armazena somente o hash do token. O valor completo é exibido uma única vez.

## Regras obrigatórias

- Toda chamada é assíncrona quando houver navegador ou autenticação externa.
- Toda operação possui `idempotency_key`.
- Toda resposta original recebe hash e timestamp.
- Dados pessoais não aparecem em logs de aplicação.
- Cookies e tokens ficam criptografados.
- CAPTCHA/MFA não são contornados.
- O conector não executa ações de escrita sem operação explicitamente autorizada.
- O SDK é gerado a partir do OpenAPI, nunca mantido manualmente por plataforma.
