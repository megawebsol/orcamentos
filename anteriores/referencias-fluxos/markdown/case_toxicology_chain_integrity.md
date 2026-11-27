# Lumen360 Use Case — Toxicologia Forense (Cadeia de Custódia)

Referência original: `docs/case_lab_toxicologia_forense.md`.  
Objetivo: encapsular o cenário do laboratório toxicológico grande dentro do dialeto Lumen360 sem poluir o core universal.

## 1. Primitivas Entity360 (nível 0)

| Primitiva | Papel no caso | Exemplos de codes (`system= com.lab360.toxicology`) |
| --- | --- | --- |
| `ORGANIZATION` | Holding, laboratório matriz, clientes corporativos, órgãos públicos, transportadoras, fornecedores | `organization.lab.matriz@v1`, `organization.transportadora.delta@v1`, `organization.gov.detran_sp@v1` |
| `OPERATING_UNIT` | Unidades laboratoriais (matriz, regionais, satélites), PCL próprios, PCL credenciados, unidades móveis | `unit.lab.matriz_sp@v1`, `unit.pcl.credenciado_ribeirao@v1`, `unit.mobile.van_03@v1` |
| `PERSON` | Motoristas/donores, coletores, conferentes FCC, biomédicos, médicos responsáveis, gestores de contrato | `person.role.coletor@v1`, `person.role.medico_rt@v1`, `person.role.gestor_cliente@v1` |
| `CONTRACTUAL_RELATION` | Contratos Lab↔Cliente, Lab↔PCL, Lab↔Transportadora, convênios públicos | `contract.labs_cliente.frota@v1`, `contract.labs_pcl.credenciado@v1` |
| `ANALYTICAL_CASE` | FCC/cadeia de custódia, solicitações de exame, laudos, incidentes críticos | `case.tox.exam_cnh@v1`, `case.tox.incidente_lacre@v1` |
| `SYSTEM_ENDPOINT` | LIS toxicológico, ERP do cliente, middleware logístico, portal DETRAN/SENATRAN, app de coleta | `system.lis.tox360@v1`, `system.api.detran_senatran@v1` |

Todas as outras entidades do documento original são especializações ou estados dessas seis primitivas.

## 2. Entidades Derivadas / Relações canonizadas

| Derivada (concept) | Base | Descrição | Relacionamentos |
| --- | --- | --- | --- |
| `unit.pcl.credenciado` | `OPERATING_UNIT` | PCL terceiro com contrato ativo | `OPERATING_UNIT` ↔ `ORGANIZATION` (laboratório) via `CONTRACTUAL_RELATION` |
| `unit.pcl.proprio` | `OPERATING_UNIT` | PCL próprio do laboratório | Herda organização controladora |
| `contract.labs_cliente.frota` | `CONTRACTUAL_RELATION` | SLA comercial com empresa de transporte | Links `ORGANIZATION (lab)` ↔ `ORGANIZATION (cliente)`; manifesta prazos TAT, contraprova |
| `contract.labs_transportadora` | `CONTRACTUAL_RELATION` | Logística de amostras | Liga lab ↔ transportadora ↔ rotas |
| `case.tox.exam_cnh` | `ANALYTICAL_CASE` | Pedido CNH toxicológico | Atributos: tipo de painel, base legal (Portaria MTE 612) |
| `case.tox.exam_judicial` | `ANALYTICAL_CASE` | Requisição judicial / contraprova | Requer rastreio completo da cadeia |
| `case.tox.incidente_chainbreak` | `ANALYTICAL_CASE` | Incidente (lacre rompido, temperatura) | Aponta para caso original e gera guardrail |
| `integration.lis_detran` | `SYSTEM_ENDPOINT` | Integração LIS ↔ DETRAN/SENATRAN | Link `SYSTEM_ENDPOINT` ↔ `SYSTEM_ENDPOINT` ↔ `CONTRACTUAL_RELATION` (interoperabilidade) |
| `integration.lis_cliente_erp` | `SYSTEM_ENDPOINT` | Integração LIS ↔ ERP do cliente | Usa mapper de terminologia próprio |

## 3. Atributos / Estados (não viram novas entidades)

- **Qualidade/Acreditação**: `OPERATING_UNIT.meta.accreditations = ['ISO 17025', 'INMETRO']`.
- **SLA & TAT**: armazenado em `CONTRACTUAL_RELATION.meta.sla` + `ANALYTICAL_CASE.state.tat_hours`.
- **Cadeia de custódia**: `ANALYTICAL_CASE.state.chain_points = [{pcl_id, coletor_id, timestamp, lacre}]`.
- **Logística / Rastreamento**: `ANALYTICAL_CASE.condition.logistics_tracking = {status, last_event_at, events[]}` captura a visibilidade dos malotes entre PCL → courier → laboratório (capilar não exige controle térmico).
- **Incidentes**: `ANALYTICAL_CASE.condition = condition.chain_issue` com detalhes (quebra de lacre, atraso).
- **Pessoas**: competências, certificações, reciclagens ficam em `PERSON.state.certifications`.
- **Risco/Compliance**: `ORGANIZATION.state.risk_score`, `PERSON.state.risk_flag`.
- **Financeiro**: faturamento e notas ficam fora do núcleo (camada financeira consome concept IDs).

## 4. Lens proposta — `lens.toxicology_chain_integrity`

| Elemento | Descrição |
| --- | --- |
| **Goal** | Garantir que cada caso capilar possua documentação válida, rastreamento logístico atualizado, NF aceita pelo DETRAN e repasses das PCLs em dia antes de liberar o laudo. |
| **Inputs** | `ANALYTICAL_CASE` (`case.exam_cnh`, `case.exam_judicial`) + condições `condition.doc_status`, `condition.logistics_tracking`, `condition.nf_status`, `condition.chain_integrity` e status de repasse do PCL (`condition.remittance_status`). |
| **Θ (concept set)** | `com.lab360.toxicology.case.*`, `condition.doc_status`, `condition.logistics_tracking`, `condition.nf_status`, `condition.chain_integrity`, `condition.remittance_status`, `model.chain_guard`. |
| **Γ_hard** | `guardrail.tox.documentation_complete`, `guardrail.tox.logistics_visibility`, `guardrail.tox.nf_linked`, `guardrail.tox.remittance`, `guardrail.ai.confidence`. |
| **Γ_soft** | `guardrail.tox.chain_signal` alerta incidentes de lacre/ruptura que ainda não bloquearam o processo. |
| **Σ (simulação)** | Estima impacto de reanálises e risco de rerun (probabilidade de repetir coleta/laudo) usando `vision_simulation_runs`. |
| **ℰ** | Só aceita Δ quando todos os guardrails HARD passam; caso contrário retorna VIOLATION com `guardrail_refs`. |
| **Δ** | ACCEPT → `RELEASE_LAUDOS` para DETRAN; REJECT → mantém casos bloqueados e registra motivos (doc/logística/NF/crédito/IA). |

## 5. Fluxo diário operacional (resumo do `fluxo_diario_lab_toxicologia.md`)

1. **Documentação/FCC** — os PCLs frequentemente deixam campos críticos em branco; o evento “coleta OK” só vale se `condition.doc_status` estiver completo.
2. **Rastreamento logístico** — o maior risco está na visibilidade do malote (não em temperatura); o sistema precisa saber o último evento (`condition.logistics_tracking.last_event_at`) e alertar se passar do limite do manifesto.
3. **Área técnica / laudos** — cada reanálise ou correção deve aparecer como novo estado (`state.case_stage = REANALYSIS/READY`), preservando a narrativa do caso.
4. **Integração NF ↔ DETRAN** — laudos só podem ser liberados quando `condition.nf_status.status = ACCEPTED`; NF pendente ou rejeitada bloqueia automaticamente o caso.
5. **Financeiro/Comercial** — PCLs recebem do doador, repassam ao laboratório e podem ficar inadimplentes; `condition.remittance_status` registra `open_amount`, `last_remittance_at` e `status` para bloquear atrasados.

Esse fluxo é exatamente o que o dataset `tox_chain_integrity.sql` representa e o que a lente valida.

## 6. Execução do MVP toxicológico

1. **Carregar cenário**: `python3 scripts/load_tox_chain_dataset.py` aplica `docs/lumen360/mock_data/tox_chain_integrity.sql`, reescrevendo conceitos, entidades (lab, unidades, PCLs, gerente regional) e casos com documentação/logística/NF/repasse.
2. **Rodar a lente**: `python3 scripts/lens_toxicology_chain.py` processa os casos, grava telemetria (`vision_model_runs`/`vision_model_metrics`) do modelo `model.chain_guard` e avalia os guardrails HARD (`documentation_complete`, `logistics_visibility`, `nf_linked`, `remittance`, `ai.confidence`) + SOFT (`chain_signal`).
3. **Validar resultados**: use as consultas do README para inspecionar `vision_guardrail_results`, `vision_findings`, `vision_model_runs` e `vision_model_metrics`. Ajuste o dataset (ex.: completar FCC, atualizar último evento logístico, alterar status da NF ou repasse do PCL) e reexecute para observar variações.
4. **Telemetria IA/SIM**: cada execução guarda `model_run_id`, hashes e métricas de confiança/risk; guardrails Γ_ai_confidence bloqueiam qualquer decisão com confiança < 0.8, mantendo a trilha necessária para auditoria/IA governance.
5. **Camada LIS**: o mesmo script preenche `lis_sample_collect` (detalhes de coleta) e `lis_reports` (laudos e destinatários). Esses dados permitem simular relatórios operacionais ou comparar divergências entre o LIS tradicional e os guardrails do Lúmen.
6. **Ocorrências triagem/conferência**: importe o catálogo de problemas com `python3 scripts/import_occurrence_catalog.py` e execute `python3 scripts/occurrence_sla_monitor.py` para gerar tickets (`lis_case`) com SLA automático (por ocorrência). O monitor também lista pendências vencidas, simulando o alerta que antes era feito via cron.
7. **Cenários rápidos**: use `python3 scripts/tox_scenario_toggle.py <scenario>` para alternar entre `baseline`, `doc_issue`, `logistics_delay`, `nf_reject` e `remittance_overdue`. Cada execução atualiza as condições correspondentes e grava eventos em `lumen_history`.

Este documento fica como referência para modelar e testar o caso específico sem comprometer a universalidade do Lumen360.
