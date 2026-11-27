# Fluxo operacional da amostra no CyberLIMS

## 1. Objetivo e escopo

Este documento descreve o ciclo operacional da amostra no CyberLIMS, desde a abertura da coleta ate a liberacao do laudo, disponibilizacao do resultado, integracoes externas e faturamento.

O levantamento foi realizado por analise estatica do codigo Laravel existente. As evidencias indicadas como `arquivo:linha` apontam para controllers, rotas, models, views, migrations e comandos do proprio sistema.

O fluxo nao esta concentrado em um unico modulo. Os principais componentes sao:

| Modulo | Responsabilidade observada |
|---|---|
| `Lab` | Operacao do posto, cadastro/confirmacao da coleta e consulta de resultados |
| `Labadmin` | Administracao de coletas, check-in, laboratorio, laudos e faturamento legado |
| `Labadminx` | Conferencia, triagem, ocorrencias e controle operacional detalhado |
| `Parceiros/Precoleta` | Importacao e promocao de pre-coletas |
| `Pcl` | Expedicao, lote logistico e checkout no posto |
| `Autobot` / `Detran` | Envio da coleta e do resultado ao DETRAN/RENACH |
| `Finance` / `Faturamento` | Consolidacao financeira, fatura, boleto, NFS-e e conciliacao |
| `NFv2` / `NFClient` | NFS-e individual vinculada a coleta/requisicao |
| `Raudit` | Consulta de logs e rastreabilidade parcial |

Os modulos citados aparecem habilitados em `modules_statuses.json:5-53`.

## 2. Resumo executivo

O registro da amostra e dividido principalmente entre tres tabelas:

1. `fx__Coleta`: identidade da coleta, doador, posto, amostra, finalidade e informacoes comerciais.
2. `fx_requisicao`: ordem operacional e estados de checkout, check-in, conferencia, triagem, ocorrencia, mapa, laudo, DETRAN e nota fiscal.
3. `fx__Laudo`: resultados analiticos, resultado geral, liberacao e conteudo do laudo.

O diagrama abaixo representa o fluxo nominal das telas. Os endpoints nao impoem toda essa sequencia como uma maquina de estados unica: a expedicao PCL e opcional para o check-in, o mapa nao valida a conclusao da triagem e existem caminhos alternativos de atualizacao.

```mermaid
flowchart TD
    A[Pre-coleta opcional ou cadastro direto] --> B[Coleta criada em fx__Coleta]
    B --> C[Requisicao operacional em fx_requisicao]
    C --> D[Expedicao do posto e lote PCL opcional]
    D --> E[Check-in no laboratorio]
    C --> E
    E --> F[Conferencia cadastral e fisica]
    F -->|Conforme| G[Triagem tecnica]
    F -->|Nao conforme| O[Ocorrencia pendente]
    O --> R1[Ocorrencia resolvida; reentrada automatica nao comprovada]
    G -->|Conforme| H[Lote de triagem e mapa]
    G -->|Nao conforme| O2[Ocorrencia de triagem]
    O2 --> R2[Ocorrencia resolvida; reentrada automatica nao comprovada]
    H --> I[Analise externa ao Laravel e digitacao do resultado]
    C -. endpoints alternativos .-> H
    I --> J[Laudo em fx__Laudo]
    J --> K{Liberado?}
    K -->|Nao| J
    K -->|Sim| L[PDF e consulta publica]
    L --> M[Envio DETRAN/RENACH quando aplicavel]
    M --> N[Fatura, NFS-e, boleto e conciliacao]
```

Nao foi encontrado um estado terminal unico como `amostra_encerrada`. O encerramento operacional e inferido pela combinacao de:

- `_Laudo.liberado = 1`;
- `requisicao.laudo_status = L`;
- `requisicao.dt_status = E` ou `ws_renach_status = E`, quando aplicavel;
- `requisicao.nf_status = E` ou registros financeiros, quando aplicavel.

## 3. Convencao de banco e nomes fisicos

A conexao MySQL padrao aplica o prefixo `fx_`: `config/database.php:38-49`.

Consequentemente:

| Nome no model/query | Nome fisico esperado |
|---|---|
| `_Coleta` | `fx__Coleta` |
| `_Cliente` | `fx__Cliente` |
| `_PostoColeta` | `fx__PostoColeta` |
| `_Laudo` | `fx__Laudo` |
| `_LaudoMedico` | `fx__LaudoMedico` |
| `_Lotepcl` | `fx__Lotepcl` |
| `requisicao` | `fx_requisicao` |
| `ocorrencia` | `fx_ocorrencia` |
| `activity_log` | `fx_activity_log` |

A conexao `ecolyzer_lims` nao aplica prefixo e e utilizada quando o codigo informa diretamente nomes fisicos como `fx__Coleta`: `config/database.php:56-67`.

O sistema mistura Eloquent, Query Builder e SQL cru. Nem todas as relacoes possuem foreign key no banco. Nos casos sem constraint, este documento utiliza o termo **vinculo logico**.

## 4. Visao geral dos checkpoints

| Etapa | Acao humana | Acao do sistema | Evidencia persistida |
|---|---|---|---|
| 1. Pre-coleta | Importar e confirmar dados | Promove registro para producao | pre-coleta confirmada, `fx__Coleta`, `fx_requisicao` |
| 2. Cadastro | Preencher coleta e salvar | Cria coleta e requisicao | `_Coleta.id`, `ordemServico`, `requisicao.coleta_id` |
| 3. Coleta fisica | Coletar, lacrar e assinar protocolo | Gera protocolo/PDF | dados de amostra e responsaveis na coleta |
| 4. Expedicao | Selecionar amostras e criar lote | Cria lote PCL e checkout | `lotepcl_id`, `checkout_status=S` |
| 5. Recebimento | Informar/ler OS | Marca check-in | `checkin_status=S`, usuario e data |
| 6. Conferencia | Gerar lote, conferir e liberar | Registra situacao ou ocorrencia | `conferencia_status`, `conferencia_sit` |
| 7. Triagem | Conferir caracteristicas fisicas | Atualiza coleta e estado operacional | `triagem_status`, `triagem_sit` |
| 8. Preparacao | Gerar mapa/lote | Reserva sequencia do mapa | `mapa_status=C`, serie e data |
| 9. Resultado | Digitar analitos | Calcula positivo/negativo | `fx__Laudo`, `laudo_resultado` |
| 10. Liberacao | Liberar individualmente ou em lote | Marca laudo liberado | `_Laudo.liberado=1`, `laudo_status=L` |
| 11. Revisao medica | Revisar positivo justificado | Cria/libera laudo medico | `laudo_medico_status=L` |
| 12. Entrega | Consultar CPF + OS/senha | Gera PDF sob demanda | nao ha evento persistido de download |
| 13. Integracao | Enfileirar coleta/laudo | Envia ao DETRAN | estados `ws_*`, `dt_*`, usuarios e datas |
| 14. Financeiro | Faturar, emitir NF/boleto | Cria documentos financeiros | invoice, NFS-e, boleto e pagamentos |

## 5. Fluxo detalhado

### 5.1 Entrada A: cadastro direto da coleta

O cadastro administrativo utiliza as rotas do grupo protegido por autenticacao e permissao `menu_labadmin`:

- rotas de coleta: `Modules/Labadmin/Routes/web.php:53-65`;
- middleware do grupo: `Modules/Labadmin/Routes/web.php:26`.

O formulario exige, entre outros dados:

- posto e cliente;
- OS numerica, com 5 ou 6 digitos e sem duplicidade;
- tipo, local, cor e grupo de drogas da amostra;
- coletor e testemunha distintos;
- tratamento quimico e medicamento interferente;
- valor e ao menos uma finalidade.

Evidencias de validacao: `Modules/Labadmin/Http/Requests/ColetasRequest.php:26-58` e `Modules/Labadmin/Http/Requests/ColetasRequest.php:87-128`.

Ao salvar, o controller:

1. normaliza finalidades;
2. associa o usuario autenticado;
3. normaliza `dataColeta` ou utiliza a data atual;
4. insere a coleta;
5. chama `MigracaoController::insertApi()` para criar a requisicao operacional.

Evidencias: `Modules/Labadmin/Http/Controllers/ColetasController.php:100-124` e `Modules/Labadmin/Http/Controllers/ColetasController.php:151-162`.

**Checkpoint 1:** coleta cadastrada e identificada pela OS.

Essa afirmacao se aplica ao endpoint `POST /labadmin/coleta/save`. Existe tambem `coleta/save2`, que cria ou atualiza `_Coleta` sem chamar `insertApi()`: `Modules/Labadmin/Routes/web.php:58-60` e `Modules/Labadmin/Http/Controllers/ColetasController.php:256-327`. Esse caminho pode produzir coleta sem requisicao operacional.

**Persistencia principal:**

- `fx__Coleta.id`;
- `fx__Coleta.ordemServico`;
- `fx__Coleta.dataColeta`;
- `fx__Coleta.clienteId`;
- `fx__Coleta.postoId`;
- `fx__Coleta.coletorId`;
- `fx__Coleta.testemunhaId`;
- `fx__Coleta.operacao_id`;
- `fx__Coleta.convenio_id`.

### 5.2 Entrada B: pre-coleta de parceiro

A pre-coleta pode ser importada por CSV/XLS/XLSX e confirmada posteriormente. O grupo exige autenticacao, verificacao e `menu_labadmin`: `Modules/Parceiros/Precoleta/Routes/web.php:3-16`.

Na confirmacao:

- `confirmado = S`;
- `confirmado_em` recebe a data;
- `confirmado_por` recebe o usuario;
- `PromoverPrecoletaService::promover()` e executado.

Evidencia: `Modules/Parceiros/Precoleta/Http/Controllers/IntegraLotesController.php:226-246`.

O servico valida idempotencia, OS duplicada, CPF, posto, coletor, testemunha, convenio, finalidade e data. Depois cria/atualiza o cliente, cria a coleta, chama `insertApi()` e marca `producao_status = promovida`.

Evidencias: `Modules/Parceiros/Precoleta/Services/PromoverPrecoletaService.php:20-81` e `Modules/Parceiros/Precoleta/Services/PromoverPrecoletaService.php:84-138`.

Estados observados da promocao:

| Estado | Significado |
|---|---|
| `promovida` | coleta e requisicao criadas |
| `bloqueada` | OS ja existente/conflitante |
| `erro` | falha durante a promocao |

**Risco:** a promocao nao apresenta uma transacao unica envolvendo todas as insercoes. Pode existir coleta sem requisicao se a segunda etapa falhar.

### 5.3 Entrada C: confirmacao de coleta provisoria no posto

O modulo `Lab` lista coletas provisoriais do posto, identificadas por `convenio_id = 999`, e permite completar os dados: `Modules/Lab/Http/Controllers/ConfirmacaoController.php:21-46`.

Ao confirmar, atualiza coletor, testemunha, material, finalidade, OS, convenio e dados fiscais, limitando a alteracao ao posto da sessao: `Modules/Lab/Http/Controllers/ConfirmacaoController.php:78-115`.

**Divergencia:** esse controller nao chama `insertApi()`. Portanto, a confirmacao isolada nao comprova a criacao de `fx_requisicao`.

### 5.4 Criacao da requisicao operacional

`fx_requisicao` funciona como maquina de estados da amostra.

Quando nao existe laudo, `insertApi()` inicializa:

- `laudo_status = NT`;
- `mapa_status = NT`;
- `laudo_id = null`;
- resultado e datas de liberacao nulos.

Evidencia: `Modules/Labadminx/Http/Controllers/MigracaoController.php:453-469`.

Quando ja existe laudo, o codigo inicializa `laudo_status = R`, `mapa_status = D` e calcula `laudo_resultado = N|P`: `Modules/Labadminx/Http/Controllers/MigracaoController.php:471-485`.

Os principais campos copiados sao:

- `cliente_id`, `posto_id`, `convenio_id`;
- `coleta_id`, `coleta_data`, `os`;
- IDs e estados dos laudos;
- resultado;
- dados fiscais;
- numero externo do laudo.

Evidencia: `Modules/Labadminx/Http/Controllers/MigracaoController.php:508-549`.

Ao final, `_Coleta.sincronizado = 1`: `Modules/Labadminx/Http/Controllers/MigracaoController.php:529-559`.

### 5.5 Coleta fisica e protocolo

O sistema registra material, caracteristicas da amostra, responsaveis, data/hora e gera protocolo/PDF. A execucao fisica da coleta, lacre e assinatura ocorre fora do software.

O protocolo possui declaracoes de consentimento e disponibilizacao do resultado: `Modules/Lab/Resources/views/coletas/coleta_pdf.blade.php:257-292`.

Campos relevantes em `fx__Coleta`:

- `amostraColetada`;
- `amostraTamanhoPelo`;
- `amostraTamanhoCabelo`;
- `amostraTamanhoTotalCabelo`;
- `amostraLocal`;
- `amostraCor`;
- `grupoDrogas`;
- `tratamentoQuimico`, `tratamentoEspecifique`;
- `medicamentoInterferente`, `medicamentoEspecifique`;
- `relatoSubstancias`;
- `peso`, `balanca`, `dias`.

Evidencias dos campos e formulario: `Modules/Faturamento/Entities/Coleta.php:14-22`, `Modules/Lab/Resources/views/coletas/coletas.blade.php:247-375` e `Modules/Lab/Http/Requests/ColetasRequest.php:90-108`.

### 5.6 Expedicao pelo posto e lote PCL

O posto seleciona requisicoes ainda sem lote e sem check-in:

- `lotepcl_id IS NULL`;
- `checkin_status != S`.

Evidencia: `Modules/Pcl/Http/Controllers/LogisticaController.php:64-87`.

Ao criar o lote, o sistema:

1. cria `fx__Lotepcl` com UUID em `tracking_code`;
2. define transporte e estado inicial `preparing`;
3. armazena as OS em JSON no campo `samples`;
4. atualiza cada requisicao com o lote;
5. registra o checkout.

Campos alterados em `fx_requisicao`:

- `lotepcl_id`;
- `lotepcl_uid`;
- `lotepcl_date`;
- `checkout`;
- `checkout_uid`;
- `checkout_status = S`.

Evidencia: `Modules/Pcl/Http/Controllers/LogisticaController.php:193-270`.

Campos logisticos do lote incluem transportadora, rastreio, envio, recebimento e status: `Modules/Pcl/Http/Controllers/LogisticaController.php:23-61`.

**Checkpoint 2:** amostra expedida pelo posto e associada a um lote logistico.

### 5.7 Recebimento no laboratorio: check-in

O evento persistente de recebimento e o check-in, nao a simples abertura da tela de recepcao.

Rotas detalhadas: `Modules/Labadminx/Routes/web.php:125-130`.

Regras:

- OS deve existir em `fx_requisicao`;
- a OS deve ser numerica;
- `checkin_status` nao pode ja ser `S`.

Ao concluir:

- `checkin = now()`;
- `checkin_uid = usuario`;
- `checkin_status = S`.

Evidencia: `Modules/Labadminx/Http/Controllers/CheckinController.php:43-81`.

Existe tambem um check-in legado mais permissivo em `Labadmin`, que nao bloqueia repeticao: `Modules/Labadmin/Http/Controllers/CheckinController.php:35-50`.

**Checkpoint 3:** custodia recebida no laboratorio, com usuario e horario.

### 5.8 Conferencia

#### 5.8.1 Geracao do lote de conferencia

Somente itens com check-in realizado e sem lote de conferencia podem entrar no lote. O sistema cria `lote_conferencia` e grava na requisicao:

- `conferencia_lote`;
- `conferencia_lote_ordem`;
- `conferencia_lote_uid`;
- `conferencia_lote_data`;
- identificador agregado em `lotes`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_conferenciaController.php:425-478`.

#### 5.8.2 Marcar conferido

Condicoes:

- `checkin_status = S`;
- lote de conferencia existente;
- `conferencia_status != S`.

Alteracoes:

- `conferencia_status = S`;
- `conferencia_uid`;
- `conferencia = now()`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_conferenciaController.php:272-313`.

#### 5.8.3 Liberar conferencia

Condicoes:

- conferencia realizada;
- ausencia de ocorrencia ativa;
- situacao ainda nao liberada.

Alteracoes:

- `conferencia_sit = L`;
- `conferencia_sit_uid`;
- `conferencia_sit_data`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_conferenciaController.php:319-363`.

#### 5.8.4 Desvio por nao conformidade

Quando ha problema, a amostra segue para ocorrencia:

- `conferencia_sit = O`;
- `ocorrencia_status = S`;
- `ocorrencia_sit = P`;
- `ocorrencia_setor = conferencia`;
- codigo, usuario e datas da ocorrencia.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_conferenciaController.php:369-419`.

#### 5.8.5 Registro e resolucao da ocorrencia

A nao conformidade tambem pode gerar uma ou mais linhas em `fx_ocorrencia`, vinculadas por `requisicao_id`, com codigo, usuario, status e prazo. O fluxo pode criar ou atualizar ticket associado: `Modules/Labadminx/Http/Controllers/OcorrenciasController.php:95-203`.

Na resolucao, o sistema registra os campos `resolvido`, `resolvido_uid` e `resolvido_id`, atualiza `ocorrencia_sit = L` e pode fechar o ticket: `Modules/Labadminx/Http/Controllers/Control_ocorrenciasController.php:271-327`.

Entretanto, a resolucao preserva `ocorrencia_status = S`, enquanto os filtros de conferencia e triagem controladas esperam estados `NT|N`. A reentrada automatica no fluxo normal nao esta demonstrada pelo codigo.

**Checkpoint 4:** conferencia liberada ou bloqueada por ocorrencia.

### 5.9 Triagem tecnica

A triagem registra ou corrige:

- tipo e tamanho da amostra;
- cor e local;
- janela em dias;
- peso e balanca;
- envelope lacrado;
- suspeita de adulteracao e justificativa.

Validacoes incluem janela minima de 15 dias, tamanho minimo e justificativa obrigatoria para adulteracao: `Modules/Labadminx/Http/Controllers/TriagemController.php:44-97`.

Pre-condicoes do fluxo controlado:

- check-in realizado;
- conferencia realizada e liberada;
- ausencia de ocorrencia ativa.

Ao marcar a triagem:

- `triagem_status = S`;
- `triagem_uid`;
- `triagem = now()`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_triagemController.php:272-317`.

Ao liberar:

- `triagem_sit = L`;
- `triagem_sit_uid`;
- `triagem_sit_data`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_triagemController.php:323-369`.

Em nao conformidade:

- `triagem_sit = O`;
- `ocorrencia_status = S`;
- `ocorrencia_sit = P`;
- `ocorrencia_setor = triagem`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_triagemController.php:375-425`.

Depois da liberacao, e criado o lote de triagem e gravados ID, ordem, usuario e data: `Modules/Labadminx/Http/Controllers/Control_triagemController.php:431-492`.

**Checkpoint 5:** amostra fisicamente aceita para processamento laboratorial.

### 5.10 Preparacao laboratorial e mapa

A acao **Gerar Mapa** reserva uma sequencia e grava:

- `mapa_uid`;
- `mapa_serie`;
- `mapa_data = now()`;
- `mapa_status = C`.

Evidencia: `Modules/Labadminx/Http/Controllers/Control_laboratorioController.php:196-230`.

O endpoint de geracao do mapa valida essencialmente `mapa_status = NT`; ele nao exige tecnicamente que todos os checkpoints anteriores estejam concluidos.

Nao foi encontrada integracao ativa com cromatografos, importacao de cromatogramas ou persistencia estruturada de corrida analitica, calibracao, LOD/LOQ e controle de qualidade. O processamento instrumental aparenta ocorrer fora deste Laravel.

**Checkpoint 6:** amostra incluida em mapa/lote de processamento.

### 5.11 Digitacao e classificacao dos resultados

O resultado e gravado em `fx__Laudo`, vinculado por `_Laudo.coletaId -> _Coleta.id`.

O formulario inclui datas, janela de deteccao, tipo, observacoes e resultados de analitos: `Modules/Labadmin/Resources/views/laudos/laudos.blade.php:142-428`.

Analitos observados:

- anfetamina e metanfetamina;
- anfepramona, femproporex e mazindol;
- MDMA/ecstasy e MDA;
- cocaina, crack, benzoilecgonina, cocaetileno, norcocaina e ecgonina;
- heroina, codeina e morfina;
- THC e carboxy;
- oxicodona e fenciclidina.

O controller inicia o resultado como `N` e altera para `P` quando algum analito possui valor diferente de `---`: `Modules/Labadmin/Http/Controllers/LaudosController.php:269-339`.

Persistencia:

- `_Laudo.resultado = N|P`;
- `requisicao.laudo_id`;
- `requisicao.laudo_resultado = N|P`;
- `requisicao.laudo_resultado_data`.

Tambem existem atalhos para gerar laudo negativo, gerar negativo liberado e forcar negativo: `Modules/Labadminx/Http/Controllers/Control_laboratorioController.php:420-550`.

**Inconsistencia:** o atalho `gerar_laudos_negativos_liberados` grava um datetime em `requisicao.laudo_resultado`, em vez de `N`, e nao preenche `laudo_liberado_data`: `Modules/Labadminx/Http/Controllers/Control_laboratorioController.php:504-516`. Esse caminho nao deve ser usado isoladamente como evidencia confiavel do resultado ou do conjunto completo de campos de liberacao.

**Checkpoint 7:** resultado analitico registrado.

### 5.12 Revisao e liberacao tecnica

Ha dois caminhos:

1. marcar `liberado = 1` no formulario do laudo;
2. liberar itens em lote no painel do laboratorio.

Na liberacao individual:

- `_Laudo.liberado = 1`;
- `_Laudo.dataLiberacao` e preenchida;
- `requisicao.laudo_status = L`;
- `requisicao.laudo_resultado = N|P`;
- `requisicao.laudo_liberado_data = now()`;
- `requisicao.laudo_resultado_data = now()`.

Evidencia: `Modules/Labadmin/Http/Controllers/LaudosController.php:293-380`.

Na liberacao em lote, o sistema calcula o resultado e atualiza laudo, matriz e requisicao: `Modules/Labadminx/Http/Controllers/Control_laboratorioController.php:266-344`. Esse caminho atualiza `_Laudo.liberado`, `_Laudo.dataLiberacao`, `laudo_status`, `laudo_resultado` e `laudo_resultado_data`, mas nao preenche `requisicao.laudo_liberado_data`.

**Checkpoint 8:** laudo tecnicamente liberado.

**Lacuna de controle:** nao existe workflow separado de digitacao, revisao por segundo usuario e aprovacao. O mesmo perfil pode gerar e liberar um laudo, inclusive por acao em lote.

### 5.13 Laudo medico

O laudo medico e opcional e relevante especialmente para resultado positivo justificado.

Campos observados:

- `coletaId`;
- `laudoId`;
- `liberado`;
- `cpf`;
- `confidencial1`, `confidencial2`;
- `justificativa`;
- `descricao_justificativa`;
- `observacoes`.

Ao salvar, cria/atualiza `_LaudoMedico`, vincula a requisicao e chama `updateApi()`: `Modules/Labadminx/Http/Controllers/LaudosmedicosController.php:122-155`.

Quando liberado:

- `requisicao.laudo_medico_status = L`;
- `requisicao.laudo_medico_liberado_data` recebe a data.

Para envio de `POSITIVO_JUSTIFICADO`, o Autobot exige laudo medico liberado e os campos confidenciais: `Modules/Autobot/Http/Controllers/AutobotLaudosController.php:143-189`.

### 5.14 Emissao do PDF e assinatura

O PDF carrega laudo, coleta, requisicao, cliente, posto, coletor, testemunha e usuario responsavel: `Modules/Labadmin/Http/Controllers/LaudosController.php:507-686`.

Comportamento:

- laudo nao liberado recebe marca d'agua;
- laudo liberado inclui assinatura visual;
- o documento e gerado sob demanda por DomPDF;
- o conteudo nao e armazenado como PDF imutavel.

Evidencias: `Modules/Labadmin/Resources/views/laudos/v4/laudo_pdf.blade.php:109-142` e `Modules/Labadmin/Resources/views/laudos/v4/laudo_pdf.blade.php:460-505`.

A assinatura usa nome, CPF, cargo, texto/imagem do usuario. Nao foi encontrada assinatura digital PAdES/CMS, hash do documento ou timestamp criptografico.

**Checkpoint 9:** documento disponivel para emissao, mas regenerado a partir do estado atual do banco.

### 5.15 Disponibilizacao ao cliente

A rota publica `GET|POST /resultados` recebe CPF e credencial: `Modules/Lab/Routes/web.php:177`.

Regras:

1. a OS deve existir;
2. quando ha senha complementar, a credencial e `OS.senha`;
3. o CPF deve pertencer ao cliente da coleta;
4. o laudo deve existir e estar liberado.

Evidencia: `Modules/Lab/Http/Controllers/LaudosclientesController.php:89-140`.

Quando valido, o PDF e transmitido ao usuario: `Modules/Lab/Http/Controllers/LaudosclientesController.php:161-173`.

A senha complementar de seis digitos pode ser gerada e armazenada em `_Coleta.senha`: `Modules/Labadmin/Http/Controllers/ColetasController.php:557-584`.

**Lacuna:** nao foi localizado campo/evento de `entregue`, `visualizado`, `baixado_em`, destinatario ou tentativa de envio. A entrega e comprovada apenas como disponibilidade do PDF.

### 5.16 Envio da coleta ao DETRAN

O Autobot cria tarefa em fila com tipo `coleta_detran`: `Modules/Autobot/Http/Controllers/AutobotColetasController.php:13-46`.

So processa requisicoes com `coleta_status` inicial (`NT`, `AT`, vazio ou nulo): `Modules/Autobot/Http/Controllers/AutobotColetasController.php:50-65`.

Em sucesso HTTP 200/201, grava:

- `ws_coleta_status = E`;
- `ws_coleta = now()`;
- `ws_coleta_uid`;
- `coleta_status = E`;
- `coleta_em = now()`;
- `coleta_uid`.

Evidencia: `Modules/Autobot/Http/Controllers/AutobotColetasController.php:67-153`.

### 5.17 Envio do laudo ao DETRAN/RENACH

Pre-condicoes:

- `dt_status` em estado inicial;
- `_Laudo.liberado = 1`.

Evidencia: `Modules/Autobot/Http/Controllers/AutobotLaudosController.php:59-90`.

O resultado externo pode ser:

- `NEGATIVO`;
- `POSITIVO`;
- `POSITIVO_JUSTIFICADO`.

Em sucesso, grava:

- `ws_renach = now()`;
- `ws_renach_status = E`;
- `ws_renach_uid`;
- `dt_status = E`;
- `dt_data = now()`;
- `dt_uid`.

Evidencia: `Modules/Autobot/Http/Controllers/AutobotLaudosController.php:250-334`.

`dt_numero_laudo` nao e gravado pelo retorno desse endpoint. Ele e derivado localmente da OS durante `insertApi()`/`updateApi()`: `Modules/Labadminx/Http/Controllers/MigracaoController.php:545` e `Modules/Labadminx/Http/Controllers/MigracaoController.php:718`.

**Checkpoint 10:** resultado aceito pela integracao externa.

### 5.18 Faturamento, NFS-e e boleto

O estado financeiro da coleta usa `_Coleta.faturamento`:

| Codigo | Descricao no model |
|---|---|
| `FAT` | Faturamento periodico |
| `COB` | Em cobranca vencida |
| `CAN` | Cancelado |
| `EST` | Estornado |
| `PEN` | Pendencia tecnica/administrativa |
| `REC` | Cobranca encerrada/recebida |
| `COR` | Cortesia |

Evidencia: `Modules/Labadmin/Entities/Coleta.php:21-29`.

A fatura consolidada seleciona coletas por posto e periodo, exclui `CAN`, `EST` e `COR`, calcula valores e cria `fx_invoices`: `Modules/Finance/Http/Controllers/FinanceReportController.php:1303-1419` e `Modules/Finance/Http/Controllers/FinanceReportController.php:1617-1723`.

A NFS-e individual moderna pode ser vinculada diretamente por:

- `nfse_notas.coleta_id`;
- `nfse_notas.requisicao_id`;
- `nfse_notas.ordem_servico`.

Evidencia: `Modules/NFv2/Database/Migrations/2026_01_19_100003_create_nfse_notas_table.php:11-128`.

Ao emitir, o fluxo pode replicar numero, URL, data, valor e status para `fx_requisicao`, `fx__Coleta` e `fx__Laudo`: `Modules/NFClient/App/Services/NFClientService.php:549-605`.

O boleto consolidado referencia a invoice e o posto, nao cada coleta individual: `Modules/Finance/Database/Migrations/2026_05_19_000001_create_finance_boletos_registro_table.php:10-98`.

Existe `fx__Coleta.invoice_id` com foreign key para `fx_invoices.id`: `Modules/NFClient/Database/Migrations/2026_01_30_000001_add_invoice_id_to_coleta.php:14-17`. Entretanto, o fluxo consolidado de `FinanceReportController` nao atribui esse campo ao criar a invoice. Portanto, a composicao relacional da invoice nao e persistida por esse fluxo.

### 5.19 Conciliacao e recebimento

O Finance compara receitas de coletas e vendas da maquininha por posto/periodo. O pagamento por maquininha pode gerar `partial_payments`, `payments` e credito: `Modules/Finance/Http/Controllers/FinanceReportController.php:1743-1815`.

O retorno CNAB atualiza boleto e cria pagamento para a invoice: `Modules/Finance/Http/Controllers/FinanceRetornoController.php:239-300` e `Modules/Finance/Http/Controllers/FinanceRetornoController.php:344-379`.

**Lacuna:** pagamento da invoice, status do boleto e `_Coleta.faturamento` sao fontes de estado independentes; nao ha transicao unica que marque automaticamente todas as coletas como `REC`.

### 5.20 Cancelamento e exclusao

Existem operacoes independentes:

- `_Coleta.faturamento = CAN|EST`;
- exclusao fisica de coleta/requisicao/laudo;
- cancelamento da NFS-e;
- baixa/cancelamento do boleto;
- cancelamento da invoice;
- estorno de pagamento;
- estado externo no DETRAN.

O endpoint de exclusao da coleta remove coleta, requisicao e o primeiro laudo encontrado sem orquestrar documentos externos: `Modules/Labadmin/Http/Controllers/ColetasController.php:331-355`.

Nao existe saga ou rotina unica de cancelamento da amostra. Portanto:

```text
coleta cancelada
!= laudo cancelado
!= envio DETRAN revertido
!= NFS-e cancelada
!= boleto baixado
!= invoice cancelada
!= pagamento estornado
```

## 6. Modelo de dados envolvido

### 6.1 Relacionamentos principais

```mermaid
erDiagram
    CLIENTE ||--o{ COLETA : clienteId
    POSTO ||--o{ COLETA : postoId
    COLETOR ||--o{ COLETA : coletorId
    TESTEMUNHA ||--o{ COLETA : testemunhaId
    COLETA ||--o| REQUISICAO : coleta_id
    COLETA ||--o{ LAUDO : coletaId
    REQUISICAO }o--o| LAUDO : laudo_id
    REQUISICAO }o--o| LAUDO_MEDICO : laudo_medico_id
    REQUISICAO }o--o| LOTE_PCL : lotepcl_id
    REQUISICAO ||--o{ OCORRENCIA : requisicao_id
    COLETA }o--o| INVOICE : invoice_id_disponivel_no_schema
    COLETA ||--o{ NFSE_NOTA : coleta_id
    REQUISICAO ||--o{ NFSE_NOTA : requisicao_id
    INVOICE ||--o{ BOLETO : invoice_id
    INVOICE ||--o{ PAGAMENTO : invoice_id
```

### 6.2 Tabelas e campos essenciais

#### `fx__Coleta`

Papel: registro mestre da coleta e da amostra.

| Grupo | Campos principais |
|---|---|
| Identificacao | `id`, `ordemServico`, `numeroRegistro`, `dataColeta`, `senha` |
| Pessoa/posto | `clienteId`, `postoId`, `coletorId`, `testemunhaId`, `userId` |
| Comercial | `operacao_id`, `convenio_id`, `valorNF`, `faturamento`, `invoice_id` |
| Amostra | `amostraColetada`, tamanhos, `amostraLocal`, `amostraCor`, `grupoDrogas`, `dias`, `peso`, `balanca` |
| Declaracoes | tratamento, medicamento, substancias relatadas, finalidades |
| Fiscal | `nf_numero`, `nf_data`, `nf_valor`, `nf_url` |
| Controle | `confirmado`, `confirmado_por`, `confirmado_em`, `sincronizado`, `revisao`, `versao` |

Model e relacoes: `Modules/Labadmin/Entities/Coleta.php:10-49`.

Nao foi encontrada migration de criacao completa. Existem migrations incrementais, como `invoice_id`: `Modules/NFClient/Database/Migrations/2026_01_30_000001_add_invoice_id_to_coleta.php:14-17`.

#### `fx_requisicao`

Papel: agregador de workflow.

| Grupo | Campos principais |
|---|---|
| Chaves | `id`, `uid`, `os`, `coleta_id`, `cliente_id`, `posto_id`, `convenio_id` |
| Logistica | `lotepcl_id`, `checkout*`, `checkin*` |
| Conferencia | `conferencia*`, `conferencia_sit*`, `conferencia_lote*` |
| Triagem | `triagem*`, `triagem_sit*`, `triagem_lote*` |
| Nao conformidade | `ocorrencia*`, `resolvido*` |
| Laboratorio | `mapa_uid`, `mapa_serie`, `mapa_data`, `mapa_status` |
| Laudo | `laudo_id`, `laudo_status`, `laudo_resultado`, datas de resultado/liberacao |
| Laudo medico | `laudo_medico_id`, `laudo_medico_status`, datas |
| DETRAN | `ws_coleta*`, `coleta_status`, `ws_renach*`, `dt_*` |
| Fiscal | `fat_*`, `ws_nfse*`, `nf_*` |
| Dashboard | `progress_status` |

Catalogo programatico dos campos: `Modules/Pcl/Entities/Requisicaostatus.php:11-112`.

A migration inicial e incompleta em relacao ao schema atual: `database/migrations/2021_03_11_102204_create_requisicao.php:16-40`.

#### `fx__Laudo`

Papel: resultado analitico e conteudo do laudo.

Campos principais:

- `id`, `coletaId`, `userId`;
- `dataRecebimento`, `dataLiberacao`;
- `liberado`, `resultado`, `tipo`, `versao_laudo`;
- `janela_deteccao`, `tamanhoAmostra`;
- colunas de cada analito;
- `observacoes`, `dadosExame`, `infoPositivo`, `infoNegativo`;
- dados fiscais legados.

Evidencias: `Modules/Faturamento/Entities/Laudo.php:9-22` e `Modules/Labadmin/Http/Controllers/LaudosController.php:269-339`.

#### `fx__LaudoMedico`

Papel: revisao/justificativa medica.

Vinculos logicos:

- `coletaId -> fx__Coleta.id`;
- `laudoId -> fx__Laudo.id`;
- `requisicao.laudo_medico_id -> fx__LaudoMedico.id`.

Evidencias: `Modules/Labadmin/Http/Controllers/LaudosmedicosController.php:145-206`.

#### `fx_ocorrencia`

Papel: registrar nao conformidade da requisicao.

Campos: `id`, `ocorrencia_id`, `requisicao_id`, `user_id`, `status`, `codigo`, timestamps.

Evidencias: `database/migrations/2022_09_05_180044_create_ocorrencia_table.php:16-22` e `database/migrations/2022_09_05_182538_modify_ocorrencia_table.php:16-22`.

#### `fx__Lotepcl`

Papel: lote logistico de expedicao.

Campos: `tracking_code`, `samples`, transporte, envio, recebimento, `status`, `uid`, posto e total.

Evidencias: `Modules/Pcl/Entities/Lotepcl.php:14-21` e `Modules/Pcl/Http/Controllers/LogisticaController.php:229-260`.

#### `fx_nfse_notas`

Papel: NFS-e individual com rastreabilidade direta da coleta.

Campos-chave: `coleta_id`, `requisicao_id`, `ordem_servico`, tomador, doador, DPS, chave, numero, status, valores, XML, erro, cancelamento e substituicao.

Evidencia: `Modules/NFv2/Database/Migrations/2026_01_19_100003_create_nfse_notas_table.php:11-128`.

#### `fx_invoices`, `fx_finance_nfse_registros`, `fx_finance_boletos_registro`, `fx_payments`

Papel: faturamento consolidado por posto/periodo.

Vinculos principais:

- `invoice.client_id = posto_id` no fluxo Finance;
- `finance_nfse_registros.invoice_id`;
- `finance_boletos_registro.invoice_id`;
- `payments.invoice_id`.

O schema oferece `fx__Coleta.invoice_id`, mas o fluxo consolidado analisado nao o popula. Assim, esse fluxo nao persiste a composicao da invoice por IDs de coleta.

## 7. Dicionario de estados

Os codigos devem ser interpretados junto ao campo. O mesmo codigo possui significados diferentes em dominios diferentes.

| Codigo | Uso comprovado |
|---|---|
| `NT` | estado inicial/nao tratado |
| `S` | etapa realizada ou sim |
| `L` | liberado |
| `O` | desviado para ocorrencia |
| `P` | resultado positivo ou ocorrencia pendente |
| `N` | resultado negativo ou nao, conforme campo |
| `C` | mapa criado; em outros contextos pode significar concluido |
| `D` | mapa dispensado/concluido por laudo preexistente |
| `R` | laudo encontrado/resultado registrado na sincronizacao |
| `NL` | laudo existente nao liberado |
| `E` | enviado ou emitido |
| `F` | falha ou faturado, conforme o campo |
| `AT` | estado de nova tentativa/atendimento nas integracoes |

O helper considera enums `L`, `S`, `SIM` e `1` como concluidos: `Modules/Pcl/Entities/Requisicaostatus.php:147-164`.

## 8. Progresso exibido no dashboard

O comando `progress:update` calcula:

| `progress_status` | Etapa |
|---:|---|
| 1 | Recebimento de amostra |
| 2 | Coleta realizada |
| 3 | Check-in realizado |
| 4 | Lote criado |
| 5 | Triagem realizada |
| 6 | Conferencia realizada |
| 7 | Laudo gerado |
| 8 | Laudo liberado |
| 9 | Laudo enviado ao DETRAN |
| 10 | Nota fiscal emitida |

Evidencia: `app/Console/Commands/UpdateProgressStatus.php:18-84`.

### Divergencia importante

O dashboard legado apresenta triagem antes de conferencia. O fluxo detalhado de `Labadminx` exige conferencia liberada antes da triagem. Portanto, `progress_status` nao deve ser tratado como maquina de estados autoritativa do processo atual.

## 9. Auditoria e rastreabilidade

Os models de coleta, laudo e requisicao usam activity log com atributos alterados: `Modules/Labadmin/Entities/Coleta.php:7-19`, `Modules/Labadmin/Entities/Laudo.php:7-27` e `Modules/Labadmin/Entities/Requisicao.php:7-24`.

`activity_log` registra subject, causer, propriedades e timestamps: `database/migrations/2021_04_25_164048_create_activity_log_table.php:14-23`.

O `Raudit` cruza logs de alteracoes da requisicao com coleta, data de liberacao do laudo, datas `dt_data`/`ws_nfse` e login/IP aproximado do usuario: `Modules/Raudit/Http/Controllers/EmpresaLogController.php:13-141`.

Limitacoes:

- atualizacoes via SQL/PDO direto nao disparam observers/activity log;
- liberacoes em lote podem ficar fora da trilha Eloquent;
- alteracoes financeiras nao usam uma auditoria uniforme;
- nao existe motivo obrigatorio para alterar resultado, liberar ou cancelar;
- exclusao fisica pode remover o objeto auditado.

## 10. Lacunas e riscos identificados

### Criticos

1. Nao ha separacao obrigatoria entre digitacao, revisao e liberacao tecnica.
2. O laudo liberado nao e preservado como PDF imutavel e assinado digitalmente.
3. Nao existe cancelamento orquestrado entre coleta, laudo, DETRAN, NFS-e, boleto, invoice e pagamento.
4. Ha endpoints de exclusao fisica de objetos laboratoriais.
5. Atualizacoes SQL diretas contornam parte da auditoria.
6. O schema possui `fx__Coleta.invoice_id`, mas o fluxo consolidado nao o preenche e nao persiste sua composicao por coleta.

### Altos

1. O schema de `fx_requisicao` usado em producao e maior que a migration local.
2. O salvamento e a liberacao em lote usam criterios potencialmente diferentes para positivo.
3. O usuario cuja assinatura aparece pode nao ser o usuario que fez a liberacao em lote.
4. Nao ha captura estruturada do processamento instrumental no Laravel.
5. Nao ha evento persistido de entrega/download do laudo.
6. Check-in legado permite repeticao; o fluxo `Labadminx` e mais restritivo.
7. Portal de resultados utiliza CPF + OS/senha e nao evidencia expiracao ou token de uso unico.

### Medios

1. Existem fluxos duplicados entre `Labadmin` e `Labadminx`.
2. Existem fluxos fiscais paralelos, individual e consolidado.
3. Estados financeiros da coleta, invoice, boleto e pagamento podem divergir.
4. O dashboard usa uma sequencia diferente do fluxo detalhado.
5. Nao existe agendamento de coleta integrado a OS; apenas calendario generico.

## 11. Definicao operacional de inicio e fim

### Inicio da amostra

O inicio rastreavel ocorre quando:

- existe `fx__Coleta.id` e `ordemServico`;
- existe `fx_requisicao.coleta_id` apontando para a coleta;
- os dados de cliente, posto, responsaveis e amostra foram persistidos.

### Fim tecnico

O fim tecnico ocorre quando:

- `_Laudo.liberado = 1`;
- `_Laudo.dataLiberacao` esta preenchida;
- `requisicao.laudo_status = L`, como espelho operacional.

No fluxo individual, `requisicao.laudo_liberado_data` tambem e preenchido. A liberacao em lote nao atualiza esse campo, portanto ele nao e criterio universal de conclusao.

### Fim regulatorio

Quando a amostra pertence ao fluxo DETRAN/RENACH:

- `requisicao.dt_status = E`;
- `requisicao.ws_renach_status = E`;
- `requisicao.dt_data` ou `ws_renach` esta preenchido.

### Fim financeiro

Pode ser representado por combinacoes distintas:

- NFS-e emitida (`nf_status = E` ou nota autorizada);
- invoice paga;
- boleto pago/baixado;
- pagamento registrado;
- `_Coleta.faturamento = REC`.

O codigo nao garante sincronizacao automatica entre todos esses estados.

### Entrega ao cliente

O sistema garante disponibilidade do PDF liberado em `/resultados`, mas nao persiste comprovante de entrega. Portanto, nao e possivel afirmar apenas pelo banco que o cliente recebeu ou baixou o documento.

## 12. Matriz final de evidencias

| Processo | Evidencia principal |
|---|---|
| Cadastro da coleta | `Modules/Labadmin/Http/Controllers/ColetasController.php:100-162` |
| Validacao da coleta | `Modules/Labadmin/Http/Requests/ColetasRequest.php:26-128` |
| Promocao da pre-coleta | `Modules/Parceiros/Precoleta/Services/PromoverPrecoletaService.php:20-138` |
| Criacao da requisicao | `Modules/Labadminx/Http/Controllers/MigracaoController.php:453-559` |
| Lote PCL/checkout | `Modules/Pcl/Http/Controllers/LogisticaController.php:193-270` |
| Check-in | `Modules/Labadminx/Http/Controllers/CheckinController.php:43-81` |
| Conferencia | `Modules/Labadminx/Http/Controllers/Control_conferenciaController.php:272-478` |
| Triagem | `Modules/Labadminx/Http/Controllers/Control_triagemController.php:272-492` |
| Mapa | `Modules/Labadminx/Http/Controllers/Control_laboratorioController.php:196-230` |
| Digitacao do laudo | `Modules/Labadmin/Http/Controllers/LaudosController.php:269-339` |
| Liberacao | `Modules/Labadmin/Http/Controllers/LaudosController.php:366-380` |
| Laudo medico | `Modules/Labadminx/Http/Controllers/LaudosmedicosController.php:122-155` |
| PDF | `Modules/Labadmin/Http/Controllers/LaudosController.php:507-686` |
| Consulta publica | `Modules/Lab/Http/Controllers/LaudosclientesController.php:89-173` |
| Envio da coleta | `Modules/Autobot/Http/Controllers/AutobotColetasController.php:50-153` |
| Envio do laudo | `Modules/Autobot/Http/Controllers/AutobotLaudosController.php:59-334` |
| NFS-e individual | `Modules/NFClient/App/Services/NFClientService.php:549-605` |
| Invoice consolidada | `Modules/Finance/Http/Controllers/FinanceReportController.php:1303-1723` |
| Progresso | `app/Console/Commands/UpdateProgressStatus.php:18-84` |
| Catalogo de estados | `Modules/Pcl/Entities/Requisicaostatus.php:11-112` |

## 13. Conclusao

O CyberLIMS possui rastreabilidade operacional relevante por OS, coleta e requisicao, com usuario e data em varios checkpoints. O fluxo nominal mais completo representado pelos modulos e:

```text
cadastro/promocao
-> coleta
-> requisicao
-> lote/checkout
-> check-in
-> conferencia
-> triagem
-> mapa
-> resultado
-> liberacao
-> laudo medico opcional
-> PDF/consulta
-> DETRAN quando aplicavel
-> fiscal/financeiro
```

Essa sequencia nao e imposta integralmente pelos endpoints e possui caminhos alternativos descritos neste documento.

Entretanto, nao existe uma unica maquina de estados transacional que governe o ciclo inteiro. O estado final deve ser interpretado pela combinacao de `fx__Coleta`, `fx_requisicao`, `fx__Laudo`, integracoes e documentos financeiros. As principais oportunidades de melhoria sao consolidar o workflow, impedir exclusoes destrutivas, separar digitacao de aprovacao, preservar o laudo assinado de forma imutavel e criar vinculos/auditoria ponta a ponta.
