# Roadmap: Web2API Universal

## Escopo atual

O produto será um Web2API agnóstico. O primeiro sistema observado é o CLaB, mas nenhum fornecedor aparecerá no contrato público da API.

Nesta fase, somente métodos de leitura serão mapeados e expostos. Métodos de escrita, criação, alteração, envio, cancelamento, pagamento e exclusão ficam explicitamente fora do escopo.

## Fase 1: inventário de leitura

- Iniciar sessão OIDC pelo próprio sistema observado.
- Mapear páginas, XHR, fetch, endpoints e métodos HTTP.
- Identificar operações de listagem, busca, detalhe, histórico e documento.
- Registrar parâmetros, filtros, operadores e paginação.
- Identificar dependências de sessão, cookies, CSRF, SignalR e tokens.
- Separar chamadas de leitura de chamadas com possível efeito colateral.

**Saída:** catálogo bruto de métodos somente leitura.

### Métodos observados no CLaB

Durante a exploração inicial foram observadas, sem execução de escrita:

```text
Search/Json: Exames
Search/Json: Laudos
Search/Json: Ocorrencia
CadeiaCustodia/{id}
CadeiaCustodia/Question/{id}
CadeiaCustodia/_ReportServer/{id}
Search/Json: ColetaDocumento
Search/Json: CadeiaCustodiaHistorico
Coleta/GetVendaDireta
Coleta/GetValeExame
```

Também foram observadas chamadas auxiliares de combos e SignalR. Elas só entrarão no catálogo público depois de classificadas como leitura e validadas individualmente.

## Fase 2: validação do CLaB

- Validar listagem completa de coletas.
- Validar filtros por identificador, CPF, nome, protocolo e laudo.
- Validar filtros de texto, igualdade, booleano e intervalo de datas.
- Validar paginação em múltiplas páginas.
- Validar detalhe de coleta.
- Validar documentos da coleta.
- Validar histórico da cadeia de custódia.
- Validar consulta de laudos.
- Validar ocorrências.
- Validar download/visualização de documentos quando for leitura.
- Capturar schema de sucesso, vazio e erro para cada método.

**Saída:** catálogo validado com evidência de cada operação.

### Schemas já observados

Além da listagem de `Exames`, o detalhe de uma coleta expôs respostas paginadas para:

```text
ColetaEtapaServico:
id, controleColetaId, protocoloId, fontePagadoraId, fontePagadora,
convenioId, servicoId, etiqueta, etiquetaId, quantidade, price, priceReal,
isPrincipalService, tipoParticipante, numeroProcesso, solicitante,
tipoSolicitanteId, tipoSolicitante, varaJudiciaria, acessoRestrito,
comarca, concurso, servicoVariacao, guiaServicoToxicologico, numeroCei

ColetaEtapaPagamento:
id, datacomprovante, formapagamentoid, valorpago, complemento,
numerocomprovante, createdby
```

`ColetaDocumento`, `CadeiaCustodiaHistorico`, `Laudos` e `Ocorrencia` responderam HTTP 200 no PCL de teste, porém sem linhas naquele conjunto. Seus schemas de linha ainda precisam ser validados com registros que contenham dados.

## Fase 3: modelo universal

Cada método validado recebe:

- `operation_id` agnóstico;
- método HTTP;
- caminho lógico;
- parâmetros tipados;
- paginação;
- resposta de sucesso;
- resposta vazia;
- erros conhecidos;
- evidência e origem;
- escopo de consumo.

Exemplos de nomes lógicos:

```text
list_records
get_record
list_record_documents
get_record_history
list_reports
get_report
list_events
get_artifact
```

Esses nomes não representam um fornecedor específico.

## Fase 4: catálogo de capabilities

Antes da API pública, o gateway deverá fornecer um catálogo validado:

```http
GET /v1/capabilities
```

O retorno conterá todos os métodos de leitura disponíveis para a conexão autorizada, com schemas e parâmetros. O catálogo será a fonte de geração do OpenAPI.

## Fase 5: OpenAPI e SDK

- Gerar OpenAPI somente a partir do catálogo validado.
- Gerar SDK TypeScript, Python, Kotlin e JavaScript.
- Validar o SDK contra respostas reais de leitura.
- Não publicar operações que ainda estejam somente observadas.
- Não publicar operações sem schema de erro definido.

## Fase 6: gateway local

- Executar o método escolhido pelo `operation_id`.
- Manter autenticação da aplicação web internamente.
- Não expor credenciais, cookies ou tokens upstream.
- Retornar o payload normalizado sem alterar seu conteúdo original.
- Preservar hash, timestamp e evidência técnica.
- Usar fila interna apenas como detalhe de execução; ela não será parte do contrato público do consumidor.

## Fase 7: homologação

- Testar o gateway localmente.
- Testar login administrativo.
- Cadastrar conexão de teste.
- Executar cada capability de leitura.
- Comparar resposta Web2API com resposta original do sistema observado.
- Publicar na Azure Free somente depois dos testes locais.
- Testar SDK gerado contra a homologação.

## Fora do escopo atual

Não implementar agora:

- criação de coleta;
- alteração de dados;
- envio de amostras;
- envio de laudos;
- cancelamento;
- pagamentos;
- exclusão;
- qualquer método HTTP de escrita;
- automação de CAPTCHA ou bypass de MFA.

Métodos de escrita somente poderão ser considerados em uma fase futura, com autorização explícita, escopos independentes e revisão de segurança.

## Critério para liberar consumo

A API pública só será liberada quando:

1. todos os métodos de leitura necessários estiverem inventariados;
2. filtros e paginação estiverem validados;
3. schemas de sucesso, vazio e erro estiverem documentados;
4. capabilities e OpenAPI forem gerados do catálogo real;
5. o SDK passar nos testes de homologação;
6. nenhum método de escrita estiver exposto acidentalmente.
