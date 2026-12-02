# Perfil unificado de aprendizagem — Backend / Engenharia de Software

**Atualização:** 02/12/2026 · **Currículo único:** [SHARED_CURRICULUM.md](SHARED_CURRICULUM.md) · **Fonte de verdade das evidências:** [cross-project-competencies.json](data/cross-project-competencies.json)

Este documento é o **perfil pedagógico de conceitos** usado em paralelo por **Connect Lab (Node.js)**, **KM One (Node.js/TypeScript; migração planejada)** e **Trevvos Commerce (NestJS/TypeScript)**. Não é currículo profissional nem substitui histórico de entregas. O objetivo é **aprender o fundamento uma vez, consolidar e transferir**, não repetir a mesma aula em três chats.

## Cursos legados absorvidos

Os currículos **AcervoLab Academy**, **Engenharia de Software Avançada · 40 semanas** e o laboratório **Production Engineering / OrderOps** são agora referências históricas, não frentes ativas de estudo. **Edge AI · Robotics · Physical AI** foi removido da navegação e do site; seu histórico permanece recuperável no Git. Consultar [a decisão e as lacunas](LEGACY_TRACKS_MIGRATION.md) e o [mapeamento de 312 tópicos e 40 semanas](data/legacy-curriculum-mapping.json) sem contar itens mapeados como aprendidos.

## Diretriz transversal (obrigatória para tutor e agentes)
1. **Antes de ensinar**, ler o ledger e o progresso da trilha atual. Procurar o conceito **pelo identificador conceitual**, não pelo nome da linguagem.
2. **Já apresentado:** “Isso é X, vimos em Y”; uma checagem curta de lembrança se necessário. **Já reconhecido:** não repetir aula introdutória. **Praticado com ajuda:** colocar em uso e investigar diferenças reais. **Demonstrado/transferido:** ir direto ao problema novo; retestar apenas se houver erro, perda de retenção ou risco relevante.
3. **Novo conceito:** ensinar pelo DECA (D → E → C → A), conceito antes de código, um passo por vez. Em **todo código didático**, Runtime Lens adaptado ao runtime ou infraestrutura; diferenciar simulação de comportamento observado.
4. **Sem inflação de domínio:** acerto em múltipla escolha = reconhecimento; execução reportada com Codex = experiência assistida; domínio independente, transferência e retenção exigem evidências adicionais. Usar escala 0–7 do [mastery.json](data/mastery.json) quando houver gate.
5. **Transferência, não repetição:** explicar diferenças específicas entre Node event loop/worker e Task/ThreadPool do .NET; Jest e xUnit; middleware Express/Nest e ASP.NET Core; transação/constraint independente da stack.
6. **Registro de avanço:** atualizar o mesmo ID do conceito no JSON, com projeto, data/evidência, status e próximo gate; nunca criar um conceito duplicado porque apareceu em outro produto. Atualizar por commit; **não existe sincronização automática** entre conversas/arquivos locais/GitHub.

## Compromisso de cobertura avançada

A [matriz de 24 competências avançadas](ADVANCED_COMPETENCY_COVERAGE.md) é **obrigatória para aprendizagem e prática** distribuída entre os três projetos, mesmo quando um assunto não seja requisito de produção. Para tópicos sem uso natural, criar exercício técnico isolado e reversível na frente escolhida, sem inventar novo produto e sem prejudicar os usuários reais. O estado de planejamento **não altera níveis de domínio** deste perfil; atualizar apenas após evidência.

## Direção vigente

Consultar [CAREER_STRATEGY.md](CAREER_STRATEGY.md). Não abrir nova trilha .NET; preservar evidências anteriores. Priorizar MVP em produção antes de arquitetura avançada e manter os gates DECA independentes da entrega.

## Projetos ativos
| Frente | Função pedagógica | Ponto de retomada conhecido |
| --- | --- | --- |
| Connect Lab | Mecanismos de backend e runtime usando Node/TypeScript; laboratório inspirado em necessidades públicas de atendimento digital | [PROGRESS.md](connect-lab/PROGRESS.md): 56 desafios introdutórios em 01/12; gate de runtime pendente. Avanços conversacionais mais recentes exigem conciliação. |
| KM One | Backend Node.js mínimo planejado; preservar contratos e evidências do ASP.NET Core/EF Core histórico | Histórico .NET: 4 testes de repositório relatados; HTTP 001–006 trabalhados, 004 corrigido; HTTP 007 sem resposta. Retomada atual: auditoria local e escopo do MVP Node.js; testes antigos não comprovam a nova implementação. |
| Trevvos Commerce | Produto NestJS/TypeScript; estoque, pedidos, integrações e operação | COM-001 (estoque central) discutido; COM-002 (SKU por tenant) apresentado e pendente. **Não confundir com o antigo laboratório OrderOps.** |

## Exemplos práticos de não repetição

| Conceito transversal | Onde foi visto | Como ensinar na próxima aplicação |
| --- | --- | --- |
| **BOLA / IDOR** | KM One: HTTP 003–006, respostas e correção do 004 | No Commerce, só recordar a regra em uma frase e aplicar teste de isolamento de tenant/pedido. Ainda não há teste HTTP real confirmando o comportamento. |
| **Concorrência vs. paralelismo** | Connect Lab: Promises, Worker Threads, memória compartilhada, Atomics, pools | No KM One aplicar event loop, workers e I/O do Node.js; no Commerce aplicar a overselling e operações atômicas, não refazer definição. |
| **HTTP 401/403/404** | KM One, HTTP 002–005 | Aplicar nos testes do próximo endpoint, sem nova sequência de múltipla escolha básica; lembrar que 404 pode ocultar existência por política do endpoint. |
| **Idempotência** | KM One: SaveIdempotentlyAsync + teste PostgreSQL; discussões anteriores de backend | No Commerce, aplicar reenvio de pedido/pagamento e conflitos, mantendo um único ID de competência. |
| **Isolamento de testes e Fail Fast** | KM One: PostgreSQL dedicado, ambiente e quatro testes aprovados | Em outro projeto usar um setup equivalente sem repetir a configuração inteira; validar o risco real. |
| **Test doubles / TDD** | Connect Lab: Stub, Fake, Spy, Mock, testes de caracterização | Transferir para xUnit/NestJS/Jest e focar API concreta, não reproduzir a aula de tipos de doubles. |

## Critérios para escolher o próximo passo

**Não recomeçar do zero.** Ao detectar o conceito:
- **Conhecimento apresentado mas frágil:** recap de 1–3 frases + uma verificação curta; aprofundar só diante de lacuna.
- **Conhecimento com prática orientada:** pedir previsão/execução ou correção em contexto novo.
- **Novo conceito:** aula DECA completa, com Runtime Lens.
- **Questão de segurança/integridade:** mesmo quando conhecida, exigir teste negativo e evidência concreta antes de declarar resolvida.

**Registrar diferenças entre aplicações:** fundamentos universais não são três cursos; **Node, .NET e NestJS têm particularidades reais**, que merecem ensino focalizado.

## Fontes e limites

- [Connect Lab — PROGRESS](connect-lab/PROGRESS.md)
- [AcervoLab — PROGRESS](acervolab/PROGRESS.md) — conhecimento apresentado em POO/SOLID não equivale a gate
- [Production Engineering Lab — PROGRESS](production-engineering/PROGRESS.md) — antigo laboratório; não confundir seus status com Trevvos Commerce
- [Mastery 0–7 e evidências históricas](data/mastery.json)
- [Progresso do catálogo](data/progress.json)

Os fatos de KM One e Trevvos Commerce na fotografia de 02/12 foram relatados na conversa/Codex, **não foram verificados diretamente nos repositórios locais**. Conteúdo remoto das trilhas pode estar atrasado em relação aos arquivos locais. Não fazer merge, reset, checkout ou push dos projetos de produto como parte deste perfil.

## Decisão pedagógica vigente — NestJS desde o MVP

Connect Lab estuda Node nativo, Express, DI manual e mecanismos internos do NestJS, incluindo migração didática se útil. KM One começa diretamente com NestJS simples, pg e Neon: entrega em produção antes de evolução arquitetural. Commerce mantém NestJS e integração futura à plataforma Azure e identidade comum. Não repetir no produto uma migração artificial de framework. Nenhuma competência ou entrega é promovida por esta decisão.

## Política de execução — DECA + TDD (02/12/2026)

TDD é o método preferencial de desenvolvimento das funcionalidades em KM One e Trevvos Commerce e será praticado no Connect Lab. Para cada incremento: requisito e critérios de aceitação → conceito e previsão (DECA) → teste de comportamento falhando pelo motivo esperado (Red) → implementação mínima (Green) → refatoração se necessária com testes verdes (Refactor) → evidência, verificação de entendimento e versionamento. Não exigir TDD literal para scaffolding, instalação ou infraestrutura: usar verificações objetivas. Priorizar testes de comportamento, não cobertura artificial nem abstrações apenas para mocks. NestJS: Jest, @nestjs/testing e Supertest como ferramentas iniciais propostas; PostgreSQL real isolado para constraints, transações, idempotência e concorrência; Docker/Testcontainers conforme necessidade. Nunca testar destrutivamente no Neon de produção ou injetar falhas em usuários reais.

**Autoria e execução:** proprietário executa manualmente todos os passos do novo backend, desde o primeiro comando até código, testes, banco, Docker, CI/CD, Azure, deploy e operação, com orientação incremental do ChatGPT. Codex pode auditar, revisar e consultar; não implementar entregas pedagógicas autonomamente. Exceção expressa e limitada: Missão 04, preservar/versionar o .NET pendente, arquivar em legacy/dotnet e liberar src/backend, sem iniciar NestJS, instalar dependências ou criar scaffolding. Não atribuir domínio a trabalho da IA. Manter MVP first, Runtime Lens, gates e currículo avançado; TDD não exige arquitetura complexa antecipada.
