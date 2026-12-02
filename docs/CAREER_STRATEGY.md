# Estratégia profissional e de aprendizagem — 02/12/2026

## Identidade e prioridades

Senior Software Engineer com mais de 12 anos de experiência; especialidade JavaScript, TypeScript, Node.js, Express e NestJS. C#/.NET permanece competência profissional complementar (Seedz), não uma frente ativa de especialização. CV e LinkedIn devem distinguir experiência profissional, projetos próprios e aprendizagem, sem atribuir tecnologias ou resultados não comprovados.

Priorizar recolocação em backend Node.js/TypeScript e entrega de produtos reais. Azure é a cloud principal dos produtos; certificação futura após experiência prática, sem exame escolhido ainda. Portfólio: KM One, Trevvos Commerce e trevvos.com.br. Não criar projetos extras para preencher currículo.

## Três frentes ativas

| Frente | Papel | Próximo marco |
| --- | --- | --- |
| Connect Lab | Fundamentos isolados, runtime, algoritmos e mecanismos | Continuar do progresso existente, sem reiniciar |
| KM One | Produto Android publicado; backend NestJS mínimo e evolução de engenharia de produção | Auditoria local somente leitura do backend .NET |
| Trevvos Commerce | Produto real NestJS/TypeScript; domínio, arquitetura e engenharia de software | Continuar currículo e entregas existentes |

## KM One: entregar primeiro, evoluir conscientemente

1. Auditoria: inventário local .NET, contratos Android, regras, dados, testes, segurança, lacunas e riscos; preservar código e evidências históricas.
2. Definir MVP: escopo mínimo de valor, NestJS desde o MVP, com TypeScript, pg e PostgreSQL Neon, persistência e contratos necessários. Não portar arquitetura mecanicamente.
3. Implementar incrementalmente pelo DECA: conceito, previsão, execução, verificação, correção e avanço; proprietário participa, Codex auxilia.
4. Publicar na Azure: HTTPS, proteção e autorização conforme risco, validação, integridade/idempotência quando necessária, privacidade, segredos, testes críticos, logs, health check, backup/restore quando houver dados persistidos, rollback e limites de custo.
5. Operar: observar erros, desempenho, uso e custos; corrigir problemas reais.
6. Evoluir: modularização, DDD, TDD, observabilidade avançada, CI/CD, DevSecOps, performance, mensageria, CQRS, Kubernetes, MCP/AIOps conforme necessidade ou exercício isolado. Não adiar o MVP para cumprir grade avançada.

Nenhuma etapa de migração, deploy ou domínio é considerada concluída por esta decisão. Android publicado não significa backend Node.js publicado. Não injetar falhas, carga artificial ou experimentos perigosos em produção real. Usar dados sintéticos e ambientes isolados.

## Método e preservação

Manter DECA, Runtime Lens, gates e ledger transversal; não repetir fundamentos conhecidos, nem marcar domínio por trabalho do Codex. Preservar AcervoLab, OrderOps, Engenharia Avançada e seus registros como acervo, não como frentes concorrentes. As 24 competências avançadas continuam obrigatórias na formação; adoção em produção é condicional. [Currículo](SHARED_CURRICULUM.md) · [Matriz avançada](ADVANCED_COMPETENCY_COVERAGE.md).

## Carreira e impacto

Candidaturas e preparação técnica em paralelo à entrega, com revisão das lacunas reais de entrevistas. Produzir artigos, contribuições e cases somente quando houver evidência útil; reconhecimento Microsoft MVP/GitHub Star permanece objetivo de longo prazo, sem compromisso com categoria específica. [Engineering Impact](../ENGINEERING_IMPACT.md).

Esta política substitui estratégias antigas conflitantes, sem apagar histórico de cursos, certificações ou evidências.

## Decisão confirmada: NestJS desde o MVP (02/12/2026)

Connect Lab absorve Node.js nativo, HTTP sem framework, Express, DI manual, middleware e estudo dos mecanismos internos do NestJS, incluindo uma eventual migração didática Express → NestJS. Não impor esse retrabalho ao produto: já há experiência profissional nessa migração na Khomp. KM One começa com NestJS simples, TypeScript, pg e PostgreSQL Neon, sem ORM obrigatório, arquitetura avançada ou migração artificial de framework. Azure é a cloud principal, hospedagem específica a definir após auditoria. MVP: coleta coletiva, cadastro obrigatório para coleta (impacto sobre uso local ainda a esclarecer), somente novas ofertas autorizadas, distâncias separadas e estimativas identificadas, cidade, consultas internas e menor custo possível. Preservar .NET. Trevvos Commerce continua NestJS e futuramente integra a infraestrutura Azure da Trevvos e capacidades comuns, especialmente identidade/autenticação; banco, processo, deployment e SSO não estão decididos. Não implementar Commerce agora nem antecipar abstrações de plataforma. No laboratório, construir a ferramenta para compreendê-la; no produto, utilizar a ferramenta para resolver o problema.

## Política de execução — DECA + TDD (02/12/2026)

TDD é o método preferencial de desenvolvimento das funcionalidades em KM One e Trevvos Commerce e será praticado no Connect Lab. Para cada incremento: requisito e critérios de aceitação → conceito e previsão (DECA) → teste de comportamento falhando pelo motivo esperado (Red) → implementação mínima (Green) → refatoração se necessária com testes verdes (Refactor) → evidência, verificação de entendimento e versionamento. Não exigir TDD literal para scaffolding, instalação ou infraestrutura: usar verificações objetivas. Priorizar testes de comportamento, não cobertura artificial nem abstrações apenas para mocks. NestJS: Jest, @nestjs/testing e Supertest como ferramentas iniciais propostas; PostgreSQL real isolado para constraints, transações, idempotência e concorrência; Docker/Testcontainers conforme necessidade. Nunca testar destrutivamente no Neon de produção ou injetar falhas em usuários reais.

**Autoria e execução:** proprietário executa manualmente todos os passos do novo backend, desde o primeiro comando até código, testes, banco, Docker, CI/CD, Azure, deploy e operação, com orientação incremental do ChatGPT. Codex pode auditar, revisar e consultar; não implementar entregas pedagógicas autonomamente. Exceção expressa e limitada: Missão 04, preservar/versionar o .NET pendente, arquivar em legacy/dotnet e liberar src/backend, sem iniciar NestJS, instalar dependências ou criar scaffolding. Não atribuir domínio a trabalho da IA. Manter MVP first, Runtime Lens, gates e currículo avançado; TDD não exige arquitetura complexa antecipada.

## Compromisso permanente de mentoria e preparação profissional (02/12/2026)

As três frentes constituem a base da trajetória profissional do proprietário: Connect Lab (fundamentos e mecanismos), KM One (entrega e operação de produto real) e Trevvos Commerce (domínio complexo, consistência e arquitetura). O tutor deve ensinar, instruir, desafiar e preparar para o mercado e problemas futuros, não apenas orientar funcionalidades. Cobrir profundidade técnica, engenharia de software, engenharia de produção, maturidade profissional, entrevistas/system design e engenharia de IA. A cada incremento relevante, relacionar conceito, problema real, alternativas, trade-offs, falhas possíveis, diagnóstico, segurança, custo e evidência de domínio, proporcionalmente à etapa. Introduzir perguntas de entrevista e cenários inéditos para verificar transferência; retestar lacunas sem repetir fundamentos já demonstrados. Propor incidentes e experimentos controlados exclusivamente em ambientes isolados, jamais provocar falhas em produção comercial. Diferenciar experiência profissional anterior, prática atual e conhecimento ainda em formação; não inflar competências ou métricas. Usar Engineering Impact para identificar contribuições públicas justificadas por evidência. Priorizar recolocação e entrega sem sacrificar integridade, privacidade ou aprendizagem. Proprietário executa; tutor orienta incrementalmente pelo DECA/TDD, Codex audita/revisa. Currículo avançado permanece obrigatório para formação, não para o lançamento do MVP. Revisar necessidades do mercado quando pertinente com evidência atual, sem abrir novas frentes por modismos.
