## Padrão Arquitetural
Adotamos a arquitetura de microserviços distribuídos, estruturando o sistema em serviços independentes que se comunicam via APIs.

### Justificativas:
- Alta disponibilidade: componentes independentes podem ser reiniciados ou atualizados sem downtime global.
- Escalabilidade: serviços críticos (como chat ou notificação) podem escalar individualmente conforme a demanda.
- Facilidade de manutenção e implantação contínua: possibilita entregas mais rápidas, testes isolados e evolução modular do sistema.
- Desacoplamento tecnológico: cada microserviço pode usar a stack mais adequada (ex: Node.js para chat, Python para IA futura se necessário).

## Projeto de Arquitetura

### Componentes, Camadas e Relacionamentos

| **Camada**           | **Componente / Serviço**                          | **Responsabilidade Principal**                                      | **Comunicação**                   |
|----------------------|---------------------------------------------------|---------------------------------------------------------------------|-----------------------------------|
| **Frontend**         | Mobile App (Flutter/React Native)                | Interface para paciente e nutricionista                            | Consome APIs REST                 |
|                      | Web Dashboard (React)                            | Interface administrativa e de acompanhamento                       | Consome APIs REST                 |
| **Gateway API**      | API Gateway                                       | Roteamento, autenticação centralizada, rate limiting               | Encaminha para microserviços      |
| **Serviços de Domínio** | User Service                                  | Gestão de contas, login, perfis                                    | REST + JWT                        |
|                      | Tracking Service                                  | Gestão de planos alimentares e perfis nutricionais e registro de refeições e progresso dos pacientes                    | REST + RabbitMQ (eventos)         |
|                      | Payment Service                                   | Integração com meios de pagamento (Pix, Cartão)                    | REST + API Externa                |
| **Serviços de Apoio**| Notification Service                              | Envio de notificações push e e-mails automáticos                   | REST + Firebase/OneSignal         |
|                      | Auth Service                                      | Gestão de tokens, login social (OAuth2)                            | JWT/OAuth2                        |
| **Persistência**     | Banco de Dados por serviço (PostgreSQL/MongoDB)  | Cada serviço gerencia seu próprio banco                            | Comunicação interna isolada       |
|                      | Event Store / Broker (RabbitMQ, Kafka)           | Mensageria para comunicação entre serviços                         | Assíncrona                        |

### Relacionamentos (Fluxo de Dados Simplificado)

```text
[Frontend]
   ↓
[API Gateway]
   ↓
+--------------------------+
| Microserviços (REST/gRPC)|
+--------------------------+
   ↔ Banco Local
   ↔ Mensageria
   ↔ Notificações / Terceiros
```
## Requisitos Não Funcionais

| **Requisito**                   | **Como é atendido**                                                                 |
|--------------------------------|--------------------------------------------------------------------------------------|
| **Escalabilidade**             | Cada microserviço pode ser escalado horizontalmente de forma independente.          |
| **Alta disponibilidade**       | Serviços isolados podem ser reiniciados ou atualizados sem afetar o sistema inteiro.|
| **Resiliência**                | Uso de mensageria (RabbitMQ/Kafka) desacopla partes críticas do sistema.           |
| **Segurança**                  | JWT + OAuth2 para autenticação segura; criptografia de dados sensíveis.            |
| **Desempenho**                 | Serviços especializados evitam gargalos; uso de cache onde aplicável.              |
| **Manutenibilidade**           | Arquitetura modular permite atualizações isoladas e mais simples.                  |
| **Auditabilidade**             | Logs e eventos registrados permitem rastrear ações críticas e operações sensíveis. |
| **Interoperabilidade**         | APIs REST padronizadas; integração com plataformas externas (pagamentos, saúde).   |
| **Portabilidade**              | Uso de containers (Docker/Kubernetes) facilita o deploy em qualquer ambiente.      |
| **Privacidade e LGPD**         | Dados isolados por serviço, controle de acesso e opção de exclusão de dados.       |
