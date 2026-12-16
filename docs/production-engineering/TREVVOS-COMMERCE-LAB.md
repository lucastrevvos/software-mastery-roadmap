# Trevvos Commerce — Production Engineering Lab
Decisão de 02/12/2026. Substitui OrderOps como projeto ativo; corrige identificação anterior equivocada como KM One. KM One permanece na trilha de desenvolvimento .NET/Azure, separado. Connect Lab (projeto inspirado na Plug Social) permanece responsável pelos fundamentos Node.js/TypeScript. Commerce é produto real da Trevvos, construído pelo estudante com tutor DECA em NestJS e implantado profissionalmente na AWS, separadamente da infraestrutura Azure da empresa. Não delegar implementação integral ao Codex; apoio pontual sob controle do estudante. Nenhuma competência nova dominada.
## Fonte de produto
Site oficial atualizado https://www.trevvos.com.br/ consultado em 02/12/2026: Commerce em planejamento/desenvolvimento, SaaS B2B; três pilares: gestão comercial multicanal, caixa de atendimento centralizada e agentes de IA com dados da operação e autorização para ações sensíveis. Demonstração do site é conceitual e fictícia. Integrações previstas, não operacionais. Prioridades divulgadas: Mercado Livre e Nuvemshop. Roadmap comercial: catálogo/vendas, atendimento, IA, expansão. Planos comerciais ainda preliminares. Não prometer aprovação de APIs nem funcionalidades inexistentes.
## Plano proposto de engenharia
1. Discovery: fluxos de lojistas, recorte MVP, regras e invariantes, fronteiras e fonte de verdade de produtos, anúncios, estoque, pedidos; identidade de tenant; critérios de aceite; validar acesso oficial a canais antes de comprometer integração.
2. Fundação NestJS: monólito modular como hipótese inicial, TypeScript, PostgreSQL candidato, REST/OpenAPI, migrations, configuração, validação, logging estruturado, testes unitários/integrados/E2E, health/readiness; decidir ORM e organização por ADR quando necessário. Não repetir fundamentos já validados no Connect Lab; verificar transferência para DI, módulos, providers, guards, pipes, interceptors, filters e lifecycle NestJS por uso real.
3. Primeira fatia vertical: organização/loja e membros, catálogo interno, SKU, preço e estoque; isolamento de tenant, autorização e testes de acesso cruzado; painel mínimo. Publicação inicial pequena, segura, com dados sintéticos.
4. AWS desde a primeira fatia funcional: conta/ambiente independente, IAM least privilege, orçamento e alertas, rede, TLS, secrets, imagens, registry, IaC, CI/CD com testes, scans e aprovação, banco privado, backups e restore, observabilidade e rollback. Comparar EC2/ECS/Fargate/RDS/S3/CloudFront/ALB etc. antes de escolher; não provisionar sem aprovação de custo/arquitetura. Não copiar segredos, dados ou infraestrutura Azure. Sem staging permanente por padrão, CI efêmero. Produção real inicial de acesso restrito; abertura comercial só após gates.
5. Integrações comerciais: conectores por canal com APIs oficiais e OAuth conforme requisitos; catálogo/anúncios, estoque/preço, pedidos, webhooks, sincronização, deduplicação, idempotência, rate limiting, retries/backoff, reconciliação, auditoria, filas quando necessário; iniciar com sandbox/simulador antes de contas reais. Mercado Livre e Nuvemshop são prioridades do site, ordem técnica depende de viabilidade.
6. MVP comercial: dashboard com métricas definidas e rastreáveis, onboarding e operação, isolamento, segurança/LGPD, suporte e validação com lojistas; não confundir pedido externo com checkout próprio.
7. Atendimento: conversas, mensagens, atribuição, estados, histórico, vínculo produto/pedido, canais autorizados, humano no loop.
8. IA: ferramentas de consulta autorizadas, MCP quando agregar valor, RAG onde necessário, evals, segurança de agentes, aprovações e auditoria; ações de escrita após gates. AIOps após diagnóstico manual e observabilidade.
9. Evolução contínua por necessidades: DDD, Clean/Hexagonal, TDD, Redis, mensageria, CQRS, MongoDB, extração de serviços, Kubernetes; não impor tecnologias no MVP. Git em tarefas reais, documentação e manuais de consulta. Simulação de usuários própria ou adaptação validada; nunca gerar tráfego artificial contra APIs de terceiros sem autorização. Incidentes somente em produção didática isolada ou réplica controlada, nunca causar indisponibilidade deliberada aos clientes reais. Gates: escopo, rollback, backup/restauração, limites, telemetria, autorização.
## Método
DECA: um pequeno passo, conceito contextual, estudante implementa e executa, tutor revisa, Runtime Lens em exemplos de código, evidência e reteste. Codex não constrói produto inteiro; apenas apoio pontual e incidentes isolados quando autorizados. Preservar histórico e manual Git do OrderOps, sem reiniciar fundamentos. Currículo 29 módulos/362 tópicos local reportado; adaptar aplicação e ordem, sem deletar evidências. KM One não será reescrito.
## Primeiro desafio COM-001
Modelar a distinção Produto interno vs Anúncio de canal (um produto pode aparecer em vários canais; identificadores externos, preço e estado podem diferir). Definir quem é fonte de verdade e como relacionar o tenant antes de escolher entidades e tabelas. Depois verificar repositório e iniciar primeira fatia vertical. Nenhum recurso AWS criado, nenhuma implementação ou alteração no produto existente. Decisões de arquitetura propostas, não aprovadas definitivamente.

## Diário DECA — Commerce
| Experimento | Evidência | Estado |
| --- | --- | --- |
| COM-001 | Escolheu B, raciocínio opcional não informado. Identificou estoque físico compartilhado e anúncios com disponibilidade sincronizada. Exemplo simplificado: 50 menos 3 = 47, sem reservas ou alocação por canal; publicação externa pode atrasar. | conceito validado nesta atividade |

| COM-002 | Escolheu C corretamente, mas declarou desconhecer SKU. Unicidade por tenant no catálogo interno compreendida na alternativa; significado de SKU e aplicação em variantes requerem reforço e reteste. | validação parcial; reteste pendente |

| COM-002.1 | Escolheu C; raciocínio opcional não informado. Identificou baixa somente no SKU vendido do tenant A: saldos A 20 e 10, B 40. Reteste COM-002 aprovado no cenário proposto. | conceito validado nesta atividade |

| COM-003 | Escolheu D, raciocínio opcional não informado. Identificou que a organização precisa ser determinada/validada no servidor a partir da identidade autenticada e autorização; não confiar em tenantId fornecido pelo cliente. | conceito validado nesta atividade |

| COM-004 | Inventário local reportado: Node v24.15.0, npm 11.12.1, Git 2.49.0.windows.1, sem diretório correspondente aos glob patterns commerce/Commerce em C:\\dev\\PROJETOS. Node 24 LTS compatível com Nest CLI 12 conforme documentação oficial; versões de patch devem ser revistas antes do deploy. | inventário validado; scaffold pendente |

| COM-005 | Escolheu C corretamente; raciocínio opcional não informado. Listagem local confirma scaffold trevvos-commerce v0.0.1 em C:\\dev\\PROJETOS, src/test/node_modules e package-lock.json. Manifesto ESM, Nest ^12.0.1, TS ^6.0.2, Vitest ^4.1.2, Oxlint, platform-express; versões declaradas, não exatas instaladas. AGENTS.md presente apesar de skip-skills; .gitignore e .git ausentes na listagem. Build, testes, conteúdo dos fontes e execução ainda não comprovados. | conceito e scaffold validados; baseline pendente |

### Decisões e hipóteses de domínio
- Produto interno e anúncio externo são conceitos distintos. Estoque físico compartilhado no cenário didático; não duplicar saldo por anúncio. Autoridade sobre estoque e política de sincronização precisam ser definidas para o MVP; não pressupor Commerce como fonte universal se houver ERP externo.
- Disponibilidade desejada e disponibilidade efetivamente publicada podem divergir. Overselling, reservas, idempotência e reconciliação serão estudados quando o fluxo exigir. Nenhuma implementação ou tecnologia adicional aprovada neste experimento.

- SKU (Stock Keeping Unit) é identificador comercial interno de item controlável em estoque; não equivale a ID técnico, GTIN ou ID de anúncio. Variantes comercializáveis podem ter SKUs e saldos distintos. Unicidade por tenant é regra candidata do MVP, não requisito universal; validar escopo com domínio antes de implementar constraints.

- Primeira fatia vertical proposta: catálogo de organização autorizada, cadastro e consulta de itens e unicidade de SKU por organização. Guard é mecanismo candidato, não substitui escopo de consultas e controles de persistência. Usuário pode pertencer a várias organizações; seleção fornecida pelo cliente exige validação de associação e permissão no servidor. Nenhuma implementação ainda.

- Fundação proposta: Nest CLI 12.0.15 fixada no comando npx, TypeScript estrito (default do Nest 12 com exceção strictPropertyInitialization), ESM e testes padrão Vitest; sem Observe ou agent skills inicialmente; Git iniciado explicitamente pelo estudante depois de revisar scaffold. npm lockfile será versionado, npm ci em CI; não confundir CLI pin com pin de todas as dependências. Fontes: https://docs.nestjs.com/cli/usages ; https://docs.nestjs.com/migration-guide ; https://nodejs.org/en/about/previous-releases .

- Scaffold local confirmado. Antes de git add/commit, revisar/criar .gitignore (node_modules, dist, coverage, arquivos de ambiente/segredos, logs), revisar AGENTS.md e README, verificar dependências efetivas e baseline de qualidade. private:true impede publicação npm normal, não torna repositório GitHub privado. Não executar nest deploy automaticamente. Nenhuma infraestrutura AWS criada.

### Próximo passo
COM-006 — bootstrap e baseline de compilação: ler src/main.ts, src/app.module.ts e tsconfig.build.json; executar npm run build e listar dist (se build passar). Interpretar entrypoint, root module, criação da aplicação e início do listener; não iniciar servidor antes de confirmar binding/porta; não editar ou versionar ainda. Em etapa seguinte, validar unit/E2E/lint e preparar .gitignore/Git. Estudante executa e envia evidências. Nenhum domínio integral atribuído.

## Retomada de produto — 16/12/2026
Usuário alterou explicitamente o método para execução direta pelo ChatGPT no GitHub, como KM One backend e Trevvos GTA: branches curtas, PRs, testes/CI, homologação pelo proprietário nos marcos, correção de falhas e evolução incremental. Esta decisão supera a exigência anterior de implementação manual do Commerce; preservar DECA contextual e Connect Lab independente. Não registrar domínio por implementação delegada. Produto comercial real, NestJS/AWS independente da Azure existente. Não modificar KM One, Trevvos Platform ou OrderOps por esta iniciativa.
### Inventário confirmado
- Scaffold local de 02/12/2026 reportado em C:/dev/PROJETOS/trevvos-commerce: NestJS 12, Node 24, ESM, TypeScript, Vitest, Oxlint, lockfile. COM-006 não executado/confirmado. Estado local atual não acessível.
- Busca de repositórios GitHub acessíveis por commerce não retornou resultados; lista do proprietário não mostrou trevvos-commerce. Não afirmar inexistência absoluta. Conector disponível não oferece criação de repositório. Proprietário deve criar repositório privado separado e conectar o scaffold existente, com .gitignore e revisão antes de publicar; não copiar segredos.
- README main de lucastrevvos/trevvos-platform confirma backend legado arquivado e frontends Azure preservados. Não usar esse repositório como destino do Commerce.
- Site oficial https://www.trevvos.com.br/ revisado: produto em desenvolvimento; catálogo/vendas, atendimento e agentes; Mercado Livre e Nuvemshop prioridade MVP, dependentes de APIs e aprovação. Demonstração fictícia.
### Backlog de entregas proposto (sem implementação ainda)
| Marco | Entrega | Aceite mínimo |
| --- | --- | --- |
| TC-000 | Repositório privado e importação do scaffold | main acessível; lockfile versionado; sem segredos/node_modules; baseline preservada |
| TC-001 | Fundação e CI | build, lint, testes unitários/E2E; configuração validada; liveness; README e ADRs; PR com CI verde |
| TC-002 | Persistência e identidade/tenancy | PostgreSQL/migrations, autenticação e membership; testes de isolamento e autorização; não confiar em tenant do cliente |
| TC-003 | Catálogo e variantes | CRUD mínimo, SKU único por tenant, preços em moeda/inteiros ou decimal adequado, constraints, testes de concorrência e isolamento |
| TC-004 | Estoque e painel funcional | movimentos rastreáveis, saldos e proteção contra negativos; frontend de cadastro/listagem e estoque; homologação local |
| TC-005 | Primeira publicação AWS restrita | decisão de custo e arquitetura aprovada; IaC, CI/CD, TLS, secrets, backups/restore, observabilidade, rollback; dados sintéticos |
| TC-006 | Motor de integrações | contratos, OAuth, webhooks, idempotência, retries, reconciliação e adaptadores simulados; sem credenciais reais |
| TC-007 | Mercado Livre/Nuvemshop e vendas | APIs oficiais e permissões verificadas; homologação por canal; pedidos, métricas e sincronização |
| TC-008 | Atendimento e IA | etapas independentes após MVP; integrações oficiais, segurança, auditoria e aprovação de ações |
### Próxima ação efetiva
TC-000: proprietário cria/importa o repositório privado lucastrevvos/trevvos-commerce (nome proposto) e confirma acesso ao GitHub. Então inspeção do código real, PR TC-001 sem tocar main diretamente; não declarar CI verde sem evidência. Nenhum recurso pago ou integração externa criada. Incidentes apenas em ambiente isolado, nunca clientes reais.

## Consolidação no monólito — 16/12/2026
Usuário aprovou Commerce dentro de lucastrevvos/trevvos-platform, monólito NestJS unificado, Azure como destino inicial de produção e AWS como ambiente isolado de aprendizagem futuro. Substitui TC-000 de repositório independente e Prisma proposto. Código real da main 48055f3 confirma IdentityModule, DriversModule, OffersModule, DatabaseModule, pg/dbmate, NestJS 12; README raiz estava desatualizado. TC-001 iniciado em PR draft https://github.com/lucastrevvos/trevvos-platform/pull/25, head e4594bf, sete arquivos: módulo Commerce, organização/owner membership transacional e listagem restrita ao usuário autenticado, migration schema commerce, quatro casos E2E e decisão arquitetural. Sem alteração dos módulos KM One, sem deploy, sem migrations executadas pelo ChatGPT. CI e testes pendentes de confirmação; validar migration/rollback em banco descartável e regressão antes de merge; onboarding público depende de quotas e autenticação web. Próximo TC-002: membership e autorização. Nenhum domínio atribuído.

### TC-001 — validação de 16/12/2026
CI do PR #25 falhou inicialmente em TS4053; corrigida exportação do tipo Organization e retorno explícito no controller (34f07ef). CI 49860906114 verde: lint, typecheck, 100 unitários, build e audit produção sem vulnerabilidades reportadas. Proprietário enviou evidência de migration protegida no Neon de testes e 61/61 E2E (11 arquivos, 4 Commerce); 161 testes no total, sem regressões detectadas. Workflow separado de rollback/reapply em PostgreSQL 17 descartável adicionado ao PR (4eab8bf), ainda sem resultado confirmado. Não alterado guard Neon, sem merge ou deploy. TC-001 aguardando gate de rollback, TC-002 depois.
