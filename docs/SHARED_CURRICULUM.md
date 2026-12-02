# Currículo transversal — Connect Lab, KM One e Trevvos Commerce

**02/12/2026 | Revisão estratégica: Node.js e MVP primeiro.** Este é o mapa único **do que aprender**, distinto do [perfil/evidências](LEARNING_PROFILE.md) e do [ledger estruturado de conceitos](data/cross-project-competencies.json), que registram **o que foi de fato visto, aplicado e transferido**.

## Consolidação dos currículos antigos (02/12/2026)

**Somente Connect Lab, KM One e Trevvos Commerce são frentes ativas de engenharia de software.** AcervoLab Academy (312 tópicos), Engenharia de Software Avançada (40 semanas) e Production Engineering Lab/OrderOps ficam como **acervo histórico e referência**, sem novos aplicativos didáticos obrigatórios.

A trilha **Edge AI · Robotics · Physical AI** também foi retirada do roadmap e do site público: não há mais uma quarta especialização ou um novo produto PhysicalOps. Seus registros permanecem no histórico Git.

**Cobertura avançada obrigatória:** [ADVANCED_COMPETENCY_COVERAGE.md](ADVANCED_COMPETENCY_COVERAGE.md) define 24 competências e exemplos de exercícios nos três projetos. Mesmo sem necessidade imediata do produto, serão estudadas e praticadas em experiências isoladas e reversíveis; isso não obriga adoção em produção.

Veja [LEGACY_TRACKS_MIGRATION.md](LEGACY_TRACKS_MIGRATION.md) para a decisão e as lacunas; [data/legacy-curriculum-mapping.json](data/legacy-curriculum-mapping.json) liga os **312 tópicos e 40 semanas** aos três projetos. Ser mapeado **não significa estudado, implementado ou dominado**. Manter o histórico, as notas e evidências intactos.

## Direção ativa

[Decisão estratégica e marcos de entrega](CAREER_STRATEGY.md): Node.js/TypeScript como ecossistema principal, Azure como cloud dos produtos, .NET pausado e preservado. KM One publica o MVP seguro antes de evoluções arquiteturais; Connect Lab mantém fundamentos isolados e Commerce continua NestJS. NestJS está confirmado desde o MVP do KM One (TypeScript, pg, Neon, Azure); Node nativo, Express, DI manual e mecanismos internos do NestJS ficam no Connect Lab. Commerce integrará futuramente infraestrutura e identidade da Trevvos; não antecipar arquitetura. Toda a cobertura avançada permanece obrigatória, sem bloquear o lançamento.

## Princípio central

**Cada fundamento tem um ID conceitual único.** Não devemos criar três aulas de BOLA, paralelismo, idempotência ou TDD porque o problema reaparece em Node, .NET ou NestJS. O problema real define **onde aplicar**; as diferenças de runtime, framework, ORM e cloud definem **o que aprender de novo**. Nenhum projeto fica bloqueado aguardando que outro termine.

| Domínio universal (currículo) | Primeira fonte de evidência conhecida | Próxima aplicação / lacuna |
| --- | --- | --- |
| Runtime, stack, heap, GC, event loop, I/O | Connect Lab M01 (nível introdutório) | Transferir mecanismos Node.js para o backend KM One; gate completo do Node ainda pendente |
| Concorrência × paralelismo; workers; atomicidade | Connect Lab M01; concorrência EF Core no KM One | Locks e reservas de estoque no Commerce; transferência sem refazer definição |
| HTTP, REST, roteamento, middleware | Connect Lab (Node HTTP/Express) | NestJS no KM One e Commerce; Node HTTP/Express no Connect Lab: testar particularidades dos pipelines |
| Autenticação, autorização, BOLA/IDOR, 401/403/404 | KM One HTTP 001–006 (quiz; 004 corrigido) | Teste HTTP real por usuário; isolamento por tenant no Commerce |
| Persistência e SQL; migrations; integridade | KM One: 4 testes PostgreSQL relatados; SQL histórico do roadmap | Aprender transações, índices, MVCC, isolamento sob pressão real |
| Idempotência, retries, concorrência de gravação | KM One: contrato de ofertas e testes de repositório | Pedidos e pagamentos Commerce; teste negativo de duplicidade |
| Testes, TDD, doubles, regressões | Connect Lab: primeiros testes/TDD/doubles; KM One: integração | Teste HTTP com autenticação no KM One; Jest em Commerce |
| Modelagem, invariantes, identidade de domínio | Connect Lab FSM/invariantes; Commerce COM-001 | SKU por tenant COM-002, agregado estoque, invariantes sob concorrência |
| Clean Architecture, DDD, SOLID, Patterns | Apresentados em AcervoLab/Connect Lab, sem domínio global comprovado | Decisões reais de separação de camadas, resultados, exceptions e módulos |
| Segurança de aplicação (além de BOLA) | Autenticação HTTP em estudo no KM One | Threat modeling, rate limit, secrets, autorização por função/tenant |
| Fluxos e integrações (queues, outbox, eventos) | Conceitos pontuais e laboratórios legados | Prática obrigatória no Commerce: falha parcial, outbox/inbox, mensageria, DLQ e saga; protótipo isolado quando não houver uso em produção |
| Git, versionamento, CI/CD e recuperação | KM One Android: RC 1.0.16 gerada pelo Codex com tags e checksums | Reproduzir operação em serviços backend; autoria independente a validar |
| Observabilidade, incidentes, performance e cloud | PE/OrderOps histórico; produtos reais ainda exigem validação | Exercitar telemetria, incidente, restore, CI/CD e Azure com custo limitado; Kubernetes em ambiente isolado mesmo se não for adotado |
| IA aplicada, copilotos, segurança/LLMOps | KM One possui Copiloto planejado/relatado; fundamentos específicos não conciliados | Praticar MCP, RAG, segurança de ferramentas e evals com critérios verificáveis; adoção no produto depende da decisão técnica |

## Compromisso de engenharia avançada

Não há mais tópicos avançados descartados simplesmente por não surgirem como requisito. A matriz [ADVANCED_COMPETENCY_COVERAGE.md](ADVANCED_COMPETENCY_COVERAGE.md) exige prática documentada de bancos avançados, DDD/CQRS, sistemas distribuídos, MongoDB/Redis, Kubernetes, Azure/SRE/DevSecOps e MCP/RAG/LLMOps. **Cobertura do currículo é obrigatória; adoção na arquitetura de produção, não.** O ledger de evidências continua sendo a fonte de progresso; toda a matriz inicia como planejamento, não como domínio adquirido.

## Rotina para os três chats

**Antes do desafio:** identificar o conceito e consultar `data/cross-project-competencies.json`. Caso tenha sido visto, usar uma frase (“Isto é BOLA, visto no KM One”) e ir ao **novo problema**; se for stack diferente, abordar só a diferença. Não criar novo quiz básico sobre conceito já reconhecido sem indício de lacuna.

**Durante o desafio:** DECA, um passo por vez; conceito antes da implementação; Runtime Lens em cada exemplo de código e em simulações técnicas quando pertinente. Não antecipar respostas.

**Após evidência:** atualizar **um registro conceitual** com fonte, projeto, data, nível e próximo gate. O progresso específico de Connect Lab, KM One e Commerce continua próprio; atualizar o ledger não implica concluir entregas dos outros projetos. Trabalho do Codex não significa domínio pessoal.

**Se o conhecimento não estiver registrado:** não inventar progresso. Distinguir desconhecido, apresentado, resposta correta, experiência guiada, implementação independente, transferência e retenção.

## Retomadas atuais (fotografia, não sincronização em tempo real)

- **Connect Lab:** o GitHub registrava 56 aulas/desafios introdutórios até 01/12/2026; o avanço posterior relatado ainda requer conciliação com o remoto. Próximo gate: consolidar runtime, especialmente Buffer/módulos/TypeScript e transferência.
- **KM One:** repositório PostgreSQL testado (4 PASS). O conteúdo conceitual BOLA/401/403/404 já passou por várias perguntas; **não criar mais um desafio de múltipla escolha equivalente ao HTTP 007** apenas para repetir o fundamento. Essas evidências pertencem ao backend .NET histórico. Próximo passo: auditoria local somente leitura, definição do MVP Node.js e reprodução dos contratos e testes críticos; não declarar a migração ou o deploy concluídos.
- **Trevvos Commerce:** COM-001 reconhecido (estoque central compartilhado); COM-002 SKU único por tenant ainda não confirmado. Ao tratar concorrência, recuperar conhecimentos dos workers/atomics/EF, mas explicar mecanismos reais da persistência em vez de confundir memória compartilhada com transação SQL.

## Limites

Este currículo é **incremental**, não uma importação completa de todos os desafios antigos; ampliar quando um fundamento novo for identificado. A versão remota não dá acesso automático ao código local de nenhum projeto. O acervo antigo de AcervoLab/Production Engineering Lab permanece preservado como referência, **sem ser contado como quarta ou quinta frente ativa**. Atualizar documentos por commit; sem sincronização automática entre abas do ChatGPT e GitHub.

## Política de execução — DECA + TDD (02/12/2026)

TDD é o método preferencial de desenvolvimento das funcionalidades em KM One e Trevvos Commerce e será praticado no Connect Lab. Para cada incremento: requisito e critérios de aceitação → conceito e previsão (DECA) → teste de comportamento falhando pelo motivo esperado (Red) → implementação mínima (Green) → refatoração se necessária com testes verdes (Refactor) → evidência, verificação de entendimento e versionamento. Não exigir TDD literal para scaffolding, instalação ou infraestrutura: usar verificações objetivas. Priorizar testes de comportamento, não cobertura artificial nem abstrações apenas para mocks. NestJS: Jest, @nestjs/testing e Supertest como ferramentas iniciais propostas; PostgreSQL real isolado para constraints, transações, idempotência e concorrência; Docker/Testcontainers conforme necessidade. Nunca testar destrutivamente no Neon de produção ou injetar falhas em usuários reais.

**Autoria e execução:** proprietário executa manualmente todos os passos do novo backend, desde o primeiro comando até código, testes, banco, Docker, CI/CD, Azure, deploy e operação, com orientação incremental do ChatGPT. Codex pode auditar, revisar e consultar; não implementar entregas pedagógicas autonomamente. Exceção expressa e limitada: Missão 04, preservar/versionar o .NET pendente, arquivar em legacy/dotnet e liberar src/backend, sem iniciar NestJS, instalar dependências ou criar scaffolding. Não atribuir domínio a trabalho da IA. Manter MVP first, Runtime Lens, gates e currículo avançado; TDD não exige arquitetura complexa antecipada.
