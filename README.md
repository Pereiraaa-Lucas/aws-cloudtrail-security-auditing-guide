# 🔍 AWS Security — Auditoria e Governança com AWS CloudTrail

Guia de revisão técnica e gabarito comentado do **Teste de Conhecimento para AWS CloudTrail** (*AWS Training and Certification*), reunindo conceitos fundamentais de auditoria de chamadas de API, rastreabilidade de identidade e origem, boas práticas de armazenamento e integridade de logs, além de monitoramento proativo.

---

## 📋 Visão Geral dos Tópicos Abordados

* **Arquitetura e Propósito do AWS CloudTrail:** Gravação contínua de chamadas de API e eventos da conta AWS em arquivos de log.
* **Benefícios de Governança e Conformidade:** Visibilidade operacional sobre ações de usuários/recursos e suporte a auditorias regulatórias.
* **Metadados Capturados em Eventos:** Rastreamento de identidade (`userIdentity`), endereço IP de origem (`sourceIPAddress`), data/hora e parâmetros.
* **Boas Práticas de Segurança:** Centralização de logs em um único bucket do **Amazon S3** e ativação da **validação de integridade de arquivo** (SHA-256).
* **Monitoramento e Resposta em Tempo Real:** Integração nativa com o **Amazon CloudWatch Logs** para métricas, alarmes e automação.

---

## ✅ Gabarito Comentado (5/5 Acertos)

### Questão 1 — O que é o AWS CloudTrail? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Um serviço da web que controla outros serviços da Amazon Web Services (AWS) por meio de chamadas de interface de programação de aplicativo (API). | ❌ Incorreta |
| **Um serviço da web que usa arquivos de log para gravar eventos da Amazon Web Services (AWS).** | ✅ **Correta** |
| Um serviço da web que gerencia usuários e permissões. | ❌ Incorreta |
| Um serviço da web que avalia as vulnerabilidades da aplicação. | ❌ Incorreta |

> **Justificativa Técnica:** O **AWS CloudTrail** permite a governança, conformidade, auditoria operacional e auditoria de riscos da conta AWS, registrando continuamente chamadas de API e eventos realizados por usuários, funções (*roles*) ou serviços da AWS em arquivos de log.

---

### Questão 2 — Quais são os principais benefícios do AWS CloudTrail? *(Múltipla escolha — DUAS OPÇÕES)*

| Alternativa | Classificação |
| :--- | :---: |
| Simplifica a detecção de ameaças identificando atividades maliciosas. | ❌ Incorreta |
| **Fornece visibilidade gravando atividades de usuários e recursos.** | ✅ **Correta** |
| **Simplifica as auditorias de conformidade registrando atividades e eventos em arquivos de log.** | ✅ **Correta** |
| Melhora a segurança da aplicação filtrando os dados de entrada e saída. | ❌ Incorreta |
| Permite que os clientes façam a migração de aplicações on-premises para a nuvem da Amazon Web Services (AWS). | ❌ Incorreta |

> **Justificativa Técnica:** O **AWS CloudTrail** amplia a visibilidade operacional e de segurança ao registrar quem executou cada ação, quando e de onde, fornecendo trilhas de auditoria imutáveis que simplificam processos de conformidade (*compliance*).

---

### Questão 3 — Quais tipos de informações são capturadas pelos eventos do AWS CloudTrail quando um usuário executa uma solicitação de serviço? *(Múltipla escolha — DUAS OPÇÕES)*

| Alternativa | Classificação |
| :--- | :---: |
| O custo da chamada para o serviço. | ❌ Incorreta |
| **O endereço IP de onde a solicitação se originou.** | ✅ **Correta** |
| O tamanho da solicitação em kilobytes (KB). | ❌ Incorreta |
| **O usuário que executou a solicitação.** | ✅ **Correta** |
| Os eventos da Amazon Web Services (AWS) que a solicitação do usuário invoca. | ❌ Incorreta |

> **Justificativa Técnica:** Cada evento registrado pelo **AWS CloudTrail** armazena metadados essenciais para investigação forense e auditoria, incluindo a identidade do solicitante (`userIdentity`), o endereço IP de origem (`sourceIPAddress`), o carimbo de data/hora (`eventTime`) e o serviço/ação invocados.

---

### Questão 4 — Quais declarações são práticas recomendadas para trabalhar com o AWS CloudTrail? *(Múltipla escolha — DUAS OPÇÕES)*

| Alternativa | Classificação |
| :--- | :---: |
| Integrar o CloudTrail ao AWS Lambda. | ❌ Incorreta |
| **Agregar arquivos de log em um único bucket do Amazon Simple Storage Service (Amazon S3).** | ✅ **Correta** |
| Garantir que o CloudTrail esteja disponível em apenas uma Região da Amazon Web Services (AWS). | ❌ Incorreta |
| Integrar o CloudTrail ao Amazon Elastic Compute Cloud (Amazon EC2). | ❌ Incorreta |
| **Ativar a validação da integridade de arquivo do CloudTrail.** | ✅ **Correta** |

> **Justificativa Técnica:** Centralizar os logs de múltiplas regiões e contas em um único bucket do **Amazon S3** com políticas restritas simplifica a governança, enquanto a **validação de integridade de arquivo** aplica hashes SHA-256 e assinaturas digitais para comprovar que nenhum arquivo de log foi alterado ou excluído após a entrega.

---

### Questão 5 — Por que a integração do AWS CloudTrail ao Amazon CloudWatch é considerada uma boa prática? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| **O CloudWatch monitora e reage a eventos gravados em arquivos de log do CloudTrail.** | ✅ **Correta** |
| O CloudWatch protege o acesso aos arquivos de log do CloudTrail. | ❌ Incorreta |
| O CloudWatch transforma os arquivos de log do CloudTrail em um formato de arquivo definido pelo usuário. | ❌ Incorreta |
| Os usuários podem usar o CloudWatch para armazenar arquivos de log do CloudTrail. | ❌ Incorreta |

> **Justificativa Técnica:** Ao enviar eventos do **AWS CloudTrail** para o **Amazon CloudWatch Logs**, é possível criar filtros de métricas e alarmes em tempo real para detectar alterações críticas (como modificações em políticas IAM ou grupos de segurança) e acionar notificações (Amazon SNS) ou remediações automatizadas (AWS Lambda).

---

## 🔗 Portfólio de Estudos em Segurança AWS

* **Ciclo de Vida de Segurança — Detecção:** [aws-security-detection-lifecycle-guide](../aws-security-detection-lifecycle-guide)
* **Auditoria e Governança com AWS CloudTrail:** `aws-cloudtrail-security-auditing-guide` *(este repositório)*
