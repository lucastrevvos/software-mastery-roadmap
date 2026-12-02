# Consolidação curricular — três projetos ativos (02/12/2026)

**Decisão de foco:** estudar engenharia de software em apenas três frentes ativas:

1. **Connect Lab (Node.js/TypeScript)** — fundamento de runtime, algoritmos, design, testes e experimentos de mecanismos.
2. **KM One (C#/.NET + Android)** — produto real, contratos, identidade, domínio, persistência, segurança e operação.
3. **Trevvos Commerce (NestJS/TypeScript)** — produto real multi-tenant, catálogo, pedidos, estoque, integrações, eventos e operação.

**Não abrir um quarto projeto didático para cumprir grade.** Conteúdos gerais são aprendidos uma vez, vinculados a um ID de competência e transferidos para outra stack sem repetir a aula inicial. Manter DECA + Runtime Lens e respeitar o nível efetivamente comprovado.

## Cursos convertidos em acervo histórico

- **AcervoLab Academy — Do fundamento à produção:** 6 semestres, 25 disciplinas, 312 tópicos. Não há necessidade de implementar o produto fictício de empréstimos apenas para estudar esses itens.
- **Engenharia de Software Avançada · 40 semanas:** 5 módulos, 40 semanas. O projeto fictício ServiceOps deixa de ser requisito; seus checkpoints passam a ser referências de competência.
- **Production Engineering Lab / OrderOps:** referência histórica adicional para operação, incidentes e deploy; **não confundir** seus experimentos já feitos com evidências do Trevvos Commerce. Não iniciar uma quarta produção didática.

A trilha **Edge AI · Robotics · Physical AI** também saiu do roadmap ativo e da publicação do site; sua página e dados foram retirados, mas podem ser recuperados pelo histórico Git. Não criar **Trevvos PhysicalOps**, ROS ou simulação robótica como quarta frente.

**Não apagar o histórico Git, as evidências e os arquivos dos currículos legados preservados.** Arquivar significa não consumir mais agenda nem exigir novo aplicativo. Progresso passado é preservado sem inflar níveis.

O mapeamento completo e verificável está em [data/legacy-curriculum-mapping.json](data/legacy-curriculum-mapping.json): **312/312 tópicos AcervoLab** e **40/40 semanas Engenharia Avançada** possuem uma frente responsável; isso é alocação curricular, **não cobertura prática concluída**.

## Matriz de absorção

| Conteúdo de origem | Principal projeto aplicador | Evidência exigida antes de considerar aprendido |
| --- | --- | --- |
| Acervo S1 — requisitos, C#, runtime, algoritmos e Git | Connect Lab + KM One | Requisitos e invariantes explicados; execução autônoma; testes |
| Acervo S2 — POO, SOLID, GoF, TDD e refatoração | Connect Lab; transferência em KM One/Commerce | Refatoração que corrige problema real com testes |
| Acervo S3 — SQL, EF Core, ASP.NET Core, UI, identidade e segurança | KM One; multi-tenancy no Commerce | Testes de integração, HTTP e segurança negativos |
| Acervo S4 — Linux, redes, contêineres, cloud, DevOps, concorrência e DDD | KM One + Trevvos Commerce | Telemetria, deploy, incidentes e decisões justificadas |
| Acervo S5 — eventos, estatística/ML, Python e LLM/RAG | Commerce + Connect Lab; Copiloto do KM One | Contratos de eventos e avaliações reais; ML aprofundado só se necessário |
| Acervo S6 — agentes, MCP, LLMOps, segurança/IA e defesa | Commerce + KM One + Connect Lab | Ferramentas seguras, testes/evals, custos e operação rastreável |
| Avançada M1 (sem. 1–8) — algoritmos, performance e testes | Connect Lab; diferenças CLR no KM One | Gate de runtime, revisão de complexidade e benchmarks |
| Avançada M2 (sem. 9–16) — SQL avançado, MVCC, transações, locks e otimização | Commerce + KM One | Concorrência real, EXPLAIN ANALYZE, retries e isolamento |
| Avançada M3 (sem. 17–24) — Clean, DDD, bounded contexts, CQRS | KM One + Commerce | ADR e mudanças concretas com testes; sem CQRS artificial |
| Avançada M4 (sem. 25–32) — distribuídos, EDA, outbox, sagas, resiliência | Commerce + KM One | Testes de duplicidade, falha parcial, reconciliação e recuperação |
| Avançada M5 (sem. 33–40) — CI/CD, Docker, Kubernetes, cloud, observabilidade, SRE | Commerce + KM One | Pipeline, publicação, métricas, alerta, backup/restore, incidente |

## Lacunas reais que não podem desaparecer

O currículo unificado **ainda não comprova** domínio em vários assuntos que apareciam nas grades antigas. A cobertura agora é **obrigatória como aprendizagem e experimento** nos três projetos, mesmo que a tecnologia não seja usada em produção. O plano de 24 competências, com frente aplicadora e evidência exigida, está em [ADVANCED_COMPETENCY_COVERAGE.md](ADVANCED_COMPETENCY_COVERAGE.md). Conservar especialmente:

- **Bancos avançados:** transações/isolamento, MVCC, índices e plano de execução, locks/deadlocks, migrações seguras e restore.
- **Engenharia de testes:** testes de contrato, propriedades, mutação, concorrência e segurança negativa.
- **Arquitetura:** bounded contexts, agregados, decisões documentadas, dívida técnica, estabilidade de contratos.
- **Distribuição:** outbox/inbox, retries, DLQ, consistência eventual, sagas, idempotência e recuperação de falha parcial.
- **Produção:** CI/CD, segurança de supply chain, containers, observabilidade, SLO, desempenho, incidentes, backup e recuperação.
- **IA:** testes e avaliação de qualidade (evals), grounding/RAG se necessário, segurança de ferramentas, MCP, custos e LLMOps.
- **Fundamentos gerais:** complexidade e estruturas de dados além de exercícios introdutórios; matemática/estatística necessária para dados e avaliações.

**Regra atualizada:** Kubernetes, CQRS, MongoDB, arquitetura de microserviços, práticas de ML/LLMOps e engenharia distribuída **serão estudados e praticados**. Quando injustificados em produção, usar experimentos de baixo risco nos próprios projetos, com ADR e testes; não implantar tecnologias só para cumprir checklist. Oracle/PLSQL, Flutter e especialização específica em robótica permanecem fora das competências avançadas prioritárias, a menos que uma futura decisão altere o escopo. Não confundir planejamento com aprendizagem concluída.

## Regra de operação para todos os chats/agentes

1. Consultar [LEARNING_PROFILE.md](LEARNING_PROFILE.md), [SHARED_CURRICULUM.md](SHARED_CURRICULUM.md) e [data/cross-project-competencies.json](data/cross-project-competencies.json) antes de propor aula/desafio.
2. Consultar este mapa ao escolher desafios e checkpoints. **Todos os 24 blocos avançados da matriz precisam de prática; não importar 352 itens como 352 aulas repetidas.**
3. Conceito já reconhecido: recordar em uma frase e avançar à implementação ou particularidade da stack. Novo conceito: DECA completo e gradual.
4. Registrar aplicação e evidência no **mesmo ID conceitual**; trabalho feito pelo Codex não significa competência pessoal demonstrada.
5. Tarefas de produto continuam no repositório correspondente; currículo central indica competências, lacunas e transferências. Nenhuma sincronização automática é presumida.
6. Para novos estudos de cloud, priorizar **Azure** para KM One e Trevvos Commerce, conforme decisão de formação atual, sem provisionamento automático.
7. Este documento não declara os 312 tópicos nem as 40 semanas concluídos.

## Histórico preservado

- [AcervoLab: currículo, teoria e progresso](acervolab/README.md)
- [Engenharia Avançada: currículo original de 40 semanas](engenharia-avancada/README.md)
- [Production Engineering Lab: currículo e evidências históricas](production-engineering/README.md)

**Resultado desejado:** três produtos/projetos ativos, um único perfil de engenharia, nenhum conteúdo importante perdido e nenhuma repetição didática desnecessária.
