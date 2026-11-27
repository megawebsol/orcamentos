# Proposta Comercial

## Plataforma de Expansão Comercial Distribuída para a Ecolyzer

**Proponente:** Megaweb Solutions  
**Proposta para:** Ecolyzer – Laboratório de Toxicologia  
**Modelo:** SaaS Multitenant

---

## 1. Sumário Executivo

A Megaweb propõe à Ecolyzer a implantação de uma **Plataforma de Expansão Comercial Distribuída e Rastreável**, concebida para estruturar, governar e escalar um ecossistema de indicações de exames toxicológicos, com total aderência aos requisitos operacionais, regulatórios e financeiros do setor.

A solução permitirá que qualquer entidade (PF ou PJ), incluindo clientes, parceiros comerciais, PCLs, profissionais de saúde e canais institucionais, atue como **originador de demanda**, com rastreabilidade integral da indicação até a conversão em exame pago.

O objetivo é criar um novo canal estruturado de crescimento de receita para a Ecolyzer, com:

- Redução do custo de aquisição de clientes (CAC)
- Expansão orgânica da base de exames
- Lock-in de parceiros e clientes
- Governança financeira e fiscal
- Inteligência de negócio (BI) em tempo real

---

## 2. Posicionamento da Solução

A plataforma não se caracteriza como um simples sistema de indicação, mas como um **subsistema operacional de originação de demanda**, integrado ao core laboratorial.

Seu escopo funcional foi desenhado para:

- Operar em modelo **multitenant**, suportando múltiplas marcas, filiais e unidades
- Manter regras de remuneração flexíveis e auditáveis
- Integrar-se nativamente ao LIS da Ecolyzer via API
- Assegurar que comissões só sejam geradas a partir de eventos válidos (laudo liberado e pagamento liquidado)

---

## 3. Escopo Funcional

### 3.1. Módulo de Cadastro de Originadores

Cada originador (PF ou PJ) terá:

- Conta própria com autenticação segura
- Perfil categorizado (PF, Cliente, Parceiro, PCL, Institucional, Equipe Interna)
- Dados cadastrais e fiscais
- Status operacional (ativo, suspenso, sob auditoria)
- Vínculo com regras de remuneração

---

### 3.2. Módulo de Captação e Pré-cadastro

A plataforma fornecerá a cada originador:

- Link personalizado de indicação
- Código HTML de inclusão (iframe/snippet)
- QR Code dinâmico
- Landing page individual por originador

Esses recursos permitirão uso em:

- Redes sociais
- Sites próprios
- Campanhas digitais
- Material físico impresso

O pré-cadastro poderá ser realizado para:

- Motoristas/doador (PF)
- Empresas (PJ)

---

### 3.3. Integração com LIS da Ecolyzer

A solução incluirá integração via API com o LIS da Ecolyzer para:

- Envio automático de pré-cadastros
- Geração de solicitações de exame
- Vinculação rastreável do CASO_ANALÍTICO ao originador
- Recebimento de eventos de status (laudo liberado, cancelamento, contraprova)

Essa integração garantirá que o motor de comissões esteja acoplado ao fluxo real do exame.

---

### 3.4. Módulo de Gestão da Base de Indicações

Cada originador terá acesso a um painel com:

- Lista de indicações realizadas
- Status de cada indicação (pendente, convertida, inválida, fraudada)
- Exames associados
- Receita gerada
- Comissões provisionadas, liberadas e pagas
- Histórico completo por período

---

### 3.5. Motor de Regras de Remuneração

A plataforma suportará múltiplos modelos de remuneração:

- Valor fixo por exame
- Percentual sobre faturamento
- Escalonado por volume
- Híbrido (fixo + percentual)
- Condicional por evento (ex: só após laudo + pagamento)

Cada regra será versionada, com:

- Vigência
- Limites
- Exceções
- Critérios objetivos de apuração

---

### 3.6. Módulo Financeiro e BI

Relatórios operacionais e executivos:

- Volume de exames por originador
- Taxa de conversão
- Ticket médio
- Receita gerada por canal
- Comissões provisionadas x pagas
- ROI por parceiro
- Ranking de originadores
- Crescimento mensal
- Inadimplência por canal

Os dados poderão ser exportados e integrados a ferramentas de BI.

---

## 4. Governança, Compliance e Risco

A solução foi desenhada para:

- Não interferir em:
  - cadeia de custódia
  - coleta
  - análise
  - priorização de laudos

- Assegurar que:
  - nenhuma comissão seja liberada sem laudo emitido e pagamento liquidado
  - todas as transações sejam auditáveis
  - exista trilha completa de eventos

A plataforma atende aos princípios de:

- LGPD (dados pessoais e sensíveis)
- Portaria MTE nº 612
- Boas práticas de rastreabilidade laboratorial

---

## 5. Modelo de Implantação

### 5.1. Fase 1 – Setup Inicial

- Parametrização do tenant da Ecolyzer
- Configuração de perfis de originadores
- Definição de regras de remuneração
- Criação de templates de captação
- Integração com LIS via API
- Homologação funcional

---

### 5.2. Fase 2 – Treinamento

- Treinamento da equipe comercial
- Treinamento da equipe financeira
- Treinamento da equipe de TI
- Onboarding de parceiros estratégicos iniciais

---

## 6. Modelo Financeiro

### 6.1. Setup Inicial (valor único)

Inclui:

- Implantação da plataforma
- Parametrização inicial
- Integração com LIS
- Homologação

---

### 6.2. Treinamento (valor único)

Inclui:

- Capacitação das equipes internas
- Material de apoio
- Sessões de onboarding

---

### 6.3. Mensalidade SaaS

Inclui:

- Acesso à plataforma
- Infraestrutura cloud
- BI e relatórios
- Suporte técnico
- Atualizações e evoluções

A mensalidade será escalonada por **faixa de volume mensal de exames**.

---

### 6.4. Variável por Indicação Efetiva

Cobrança unitária aplicada exclusivamente a:

> Indicações que gerarem exame com laudo liberado e pagamento confirmado.

Não haverá cobrança por:

- pré-cadastro
- leads não convertidos
- agendamentos cancelados

---

### 6.5. Serviços Avulsos (opcional)

- Customizações específicas
- Novos relatórios
- Integrações adicionais
- White-label

---

## 7. Diferenciais da Megaweb

- Especialização em sistemas críticos e integrações complexas
- Arquitetura multitenant escalável
- Motor de regras flexível
- Integração nativa com LIS
- BI embarcado
- Governança e rastreabilidade legal
- Modelo financeiro alinhado a crescimento

---

## 8. Roadmap Evolutivo

### Versão 1 (MVP)

- Cadastro de originadores
- Captação via link, QR e HTML
- Pré-cadastro
- Integração com LIS
- Motor de regras básico
- Relatórios operacionais

---

### Versão 2

- Marketplace interno de parceiros
- BI avançado
- Score de risco por originador
- Auditoria automática de fraudes
- White-label

---

## 9. Considerações Finais

A Megaweb coloca-se como parceira estratégica da Ecolyzer na criação de um novo canal estruturado de crescimento de receita, com governança, compliance e inteligência de negócio.

A proposta visa não apenas atender a uma demanda operacional imediata, mas estabelecer uma base tecnológica escalável, capaz de sustentar a expansão futura da Ecolyzer em múltiplos mercados.

---

**Megaweb Solutions**  
Plataforma de Expansão Comercial Distribuída

