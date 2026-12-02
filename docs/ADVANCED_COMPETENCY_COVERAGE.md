# Engenharia avançada — cobertura obrigatória nos três projetos

**Decisão de produto pedagógico — 02/12/2026.** O currículo de engenharia é único e será realizado **somente** em **Connect Lab (Node.js/TypeScript)**, **KM One (Node.js/Android; migração planejada)** e **Trevvos Commerce (NestJS)**. AcervoLab, Engenharia Avançada de 40 semanas e OrderOps são fontes históricas, não cursos paralelos. A trilha **Edge AI · Robotics · Physical AI** foi retirada do roadmap ativo e do site público.

## Regra sem exceção de currículo, mas sem desperdício na produção

1. **Todos os fundamentos avançados abaixo precisam aparecer e ser praticados** em pelo menos uma das três frentes, mesmo quando não forem exigência natural do produto. Não basta citar o termo em uma aula.
2. **Não transformar exercício em dívida técnica:** se uma tecnologia não servir ao produto, criar uma experiência **isolada, reversível e documentada dentro de uma das três frentes** (teste de integração, benchmark, prova de conceito em diretório de laboratório, carga simulada, ADR comparativa). Não mudar a arquitetura de produção para cumprir grade.
3. **Prática obrigatória ≠ deploy obrigatório.** Exemplo: estudar Kubernetes em um ambiente local/efêmero sem obrigar KM One ou Commerce a rodar em K8s; CQRS com read model experimental sem dividir serviços; MongoDB com benchmark/dados sintéticos sem forçar sua adoção.
4. **Um conceito, uma evidência transversal.** Antes de ensinar, consultar [LEARNING_PROFILE.md](LEARNING_PROFILE.md) e [cross-project-competencies.json](data/cross-project-competencies.json). Explicar do zero somente o que for novo; ao encontrar em outra stack, trabalhar a diferença específica.
5. **Evidência concreta:** registrar hipótese, decisão, implementação/experimento, teste negativo ou de falha, medição e conclusão. Codex executando algo não comprova domínio independente. Estado inicial dos itens abaixo é **planejado** salvo evidência já presente no ledger.
6. **Agendamento progressivo:** antecipar experimentos se houver uma necessidade real; caso contrário, alocar como checkpoints dentro das frentes existentes. Não abrir um quarto projeto nem bloquear funcionalidades do produto por uma tecnologia.
7. **Prioridade cloud:** Azure nos produtos reais. Ambientes de aprendizagem devem ter limite de custos e não acessar dados de motoristas/clientes reais.

## Matriz de cobertura — compromisso do currículo

| ID curricular | Competência avançada | Frente principal | Exercício/entrega exigida para cobertura |
| --- | --- | --- | --- |
| ADV-C01 | Complexidade, estruturas de dados, profiling e benchmark | Connect Lab | Comparar implementações sob cargas e analisar custo temporal/memória |
| ADV-C02 | Runtime profundo, GC, streams, concorrência e paralelismo | Connect Lab → KM One | Diagnosticar starvation/backpressure/CPU-bound e transferir para diagnóstico de I/O, workers e event loop do backend Node.js |
| ADV-C03 | SQL avançado, índices e EXPLAIN ANALYZE | KM One | Medir consulta de ofertas com dados sintéticos e justificar índice/plano |
| ADV-C04 | MVCC, níveis de isolamento, locks e deadlocks | Trevvos Commerce | Simular pedidos concorrentes e reproduzir/prevenir anomalia de transação |
| ADV-C05 | Transações, integridade, migrações seguras e restore | KM One → Commerce | Testar migração compatível e restaurar backup em instância isolada |
| ADV-C06 | DDD estratégico/tático, bounded contexts, agregados e eventos de domínio | Trevvos Commerce → KM One | Delimitar contextos de catálogo/pedidos/estoque e validar invariantes por testes |
| ADV-C07 | SOLID, padrões, Clean Architecture, monólito modular e ADR | KM One / Commerce | Refatoração justificada, teste de regressão e ADR com alternativas rejeitadas |
| ADV-C08 | CQRS e modelos de leitura/escrita | Trevvos Commerce | Implementar protótipo isolado de leitura de pedidos, medir trade-offs; não impor arquitetura |
| ADV-C09 | Mensageria, eventos, contratos, RabbitMQ e DLQ | Commerce | Publicação/consumo com reentrega, mensagens inválidas e recuperação |
| ADV-C10 | Transactional Outbox/Inbox, idempotência e retries | Commerce → KM One | Falha entre banco e publicação; provar entrega recuperável e deduplicação |
| ADV-C11 | Consistência eventual, sagas e compensações | Commerce | Fluxo pedido-pagamento-estoque com falhas parciais e compensação testada |
| ADV-C12 | Resiliência, circuit breaker, timeouts, retry budget e rate limit | KM One / Commerce | Falhas simuladas, contenção de cascata e teste de política |
| ADV-C13 | Microserviços: fronteiras, custos e estratégias de extração | Commerce | ADR e prova de conceito isolada de contrato/extração; não dividir produção por obrigação |
| ADV-C14 | MongoDB e Redis: modelo, índices, cache e consistência | Commerce / Connect Lab | Comparar com PostgreSQL em caso controlado e verificar invalidação do cache |
| ADV-C15 | Testes avançados: contrato, propriedade, mutação, concorrência e segurança | Connect Lab → produtos | Exercícios com falhas introduzidas e testes negativos verificáveis |
| ADV-C16 | Segurança: BOLA/BFLA, OWASP, threat modeling, secrets e DevSecOps | KM One → Commerce | Testes HTTP por identidade/tenant, análise de ameaça e pipeline com verificações |
| ADV-C17 | Docker, redes, CI/CD, IaC e supply chain | KM One / Commerce | Pipeline automatizado reproduzível com scan e estratégia de rollback |
| ADV-C18 | Kubernetes: deploy, serviços, probes, limites e falhas | Connect Lab → Commerce | Laboratório local/efêmero com carga sintética e recuperação de falha; produção só se justificar |
| ADV-C19 | Azure: deploy, identidade, observabilidade e custo | KM One / Commerce | Publicar serviço não sensível ou ambiente didático com custo limitado, logs e rollback |
| ADV-C20 | Observabilidade, OpenTelemetry, métricas, logs e tracing | KM One / Commerce | Rastrear requisição ponta a ponta e investigar latência/erro medido |
| ADV-C21 | SRE, SLO, incident response, backup/restore e disaster recovery | Commerce / KM One | Incidente simulado em ambiente isolado, runbook e restauração comprovada |
| ADV-C22 | MCP, ferramentas de agentes, autorização e segurança | KM One / Commerce | Servidor MCP com escopo mínimo, teste de autorização e auditoria |
| ADV-C23 | LLMOps, RAG, evals, grounding, guardrails e custo | KM One Copiloto / Connect Lab | Conjunto de avaliações de respostas, falhas e custo; RAG experimental mesmo sem adoção |
| ADV-C24 | Engenharia de desempenho e escalabilidade (carga, soak, p95/p99) | Commerce / KM One | Gerador de tráfego sintético, gargalo demonstrado e comparação antes/depois |

**Cobertura significa prática e comprovação, não adoção definitiva de cada ferramenta.** Todos os 24 itens são compromissos pedagógicos; nenhum deve ser marcado como concluído só por constar da tabela. O acompanhamento de evidências é no ledger transversal, e os trabalhos concretos ficam nos repositórios das três frentes.

## Relação com os currículos legados

O [mapeamento anterior](data/legacy-curriculum-mapping.json) continua válido para rastrear os **312 tópicos do AcervoLab** e as **40 semanas da Engenharia Avançada**. Seus antigos estados condicionais indicavam *adoção no produto*; a nova regra torna **o estudo e a prática avançada obrigatórios**, com adoção em produção condicionada a adequação técnica.

A trilha Edge AI/Robotics/Physical AI deixa de ser um objetivo ativo. Conteúdos eventualmente sobrepostos (telemetria, mensageria, inferência, Kubernetes) entram somente nos objetivos gerais desta matriz, sem robótica, ROS, Gazebo ou hardware como nova especialização.

## Próximo uso do currículo

- **KM One agora:** auditoria .NET somente leitura, escopo do MVP Node.js, contratos e testes críticos de segurança/isolamento; publicar na Azure antes da evolução avançada. [Estratégia](CAREER_STRATEGY.md).
- **Commerce:** estoque concorrente, transações e arquitetura; inserir os checkpoints de sistemas distribuídos por incrementos.
- **Connect Lab:** consolidar runtime e usar experiências isoladas para tecnologias avançadas ainda sem uso natural nos produtos.

**Este documento planeja aprendizado; não atesta testes, código pronto, domínio ou deploy já realizados.**
