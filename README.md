# Software Mastery Roadmap

> **Perfil unificado de aprendizagem (DECA):** [Abrir perfil transversal](docs/LEARNING_PROFILE.md) · [Ledger de competências por conceito](docs/data/cross-project-competencies.json). Connect Lab, KM One e Trevvos Commerce compartilham um único histórico conceitual: sem repetir fundamentos conhecidos; transferência entre stacks com evidência; nenhuma competência marcada como dominada só por quiz ou trabalho do Codex.

Repositório oficial da formação **Backend Software Engineering & Azure Cloud** e do **Programming Mastery Lab**.

Este repositório é a fonte da verdade para quatro coisas diferentes:

1. **Roadmap** — o que estudar e em qual ordem.
2. **Progress** — o que foi iniciado/concluído nos cursos.
3. **Mastery** — o que realmente consegue ser explicado, construído, depurado e transferido sem ajuda.
4. **Retention** — o que continua disponível na memória depois de dias/semanas.
5. **Método Especial JCI** — como combinar profundidade japonesa, treino deliberado chinês e pragmatismo indiano em cada etapa relevante.

> Curso concluído não significa domínio. Certificado é evidência externa; Mastery Gate é evidência interna.

> **Política atual (02/12/2026):** apenas Connect Lab, KM One e Trevvos Commerce são frentes ativas. [Currículo transversal](docs/SHARED_CURRICULUM.md) · [Cobertura obrigatória das 24 competências avançadas](docs/ADVANCED_COMPETENCY_COVERAGE.md) · [Acervos históricos](docs/LEGACY_TRACKS_MIGRATION.md). Conteúdo avançado será praticado nos três projetos, mesmo quando exigir experimento isolado, sem impor tecnologia injustificada à produção. A trilha Edge AI/Robotics/Physical AI foi retirada do site; histórico Git preservado.

> As seções abaixo sobre AcervoLab, Engenharia Avançada e OrderOps documentam **currículos históricos**, não recomendações para abrir ou continuar projetos paralelos.

## Trevvos Institute of Computer Science — planejado para após o IMA

Formação acadêmica independente em Ciência da Computação: oito períodos, 40 disciplinas, 3.200 horas planejadas e oito projetos integradores. A primeira sessão será o diagnóstico CC101, somente após a prova do IMA-SC prevista para 14/02/2027. Nenhuma disciplina iniciada. Sem reconhecimento pelo MEC; fora do catálogo de credenciais oficiais e sem competir com as frentes ativas antes da prova.

- [Ambiente acadêmico](https://lucastrevvos.github.io/software-mastery-roadmap/trevvos-institute/) · [Matriz e pré-requisitos](docs/trevvos-institute/curriculum.json) · [Histórico](docs/trevvos-institute/historico.csv).

## Direção profissional vigente — 02/12/2026

**Node.js/TypeScript como especialidade; Azure como cloud principal; recolocação e entrega real como prioridades.** [Plano estratégico vigente](docs/CAREER_STRATEGY.md). Connect Lab mantém fundamentos, KM One migra para o menor MVP Node.js seguro e evolui em produção, Trevvos Commerce mantém NestJS. C#/.NET é experiência complementar e fica pausado como trilha ativa. NestJS está confirmado desde o MVP do KM One, com TypeScript, pg e PostgreSQL Neon; Connect Lab absorve Node nativo, Express e mecanismos internos do framework. Commerce integrará futuramente a infraestrutura Azure e identidade da Trevvos, sem antecipar implementação. Os registros anteriores abaixo são históricos quando divergirem desta política; não representam novas frentes ativas.

## Production Engineering Lab — OrderOps

Formação DECA de engenharia de produção: Codex entrega um monólito modular incrementalmente; o estudante assume operação, Git avançado, AWS, Terraform, CI/CD, observabilidade, sustentação, segurança, performance, bancos, microserviços, CQRS, MongoDB, Kubernetes e SRE. Produção didática isolada com tráfego sintético, sem staging permanente, mantendo testes e CI efêmero. Incidentes reais no laboratório com limites e rollback.

- **Grade:** 20 módulos, 256 tópicos, laboratórios e mastery gates.
- **Painel:** [Production Engineering Lab](https://lucastrevvos.github.io/software-mastery-roadmap/production-engineering/) · [currículo](docs/production-engineering/curriculum.json) · [manual](docs/production-engineering/README.md) · [Codex](docs/production-engineering/CODEX.md) · [progresso](docs/production-engineering/PROGRESS.md) · [teoria](docs/production-engineering/theory.json).
- **Retomada:** PE-001, fundação do OrderOps. Nenhuma aplicação ou infraestrutura criada ainda. Progresso exige evidência e commit; Runtime Lens transversal.

## AcervoLab Academy — Engenharia de Software, .NET e IA (6 semestres)

Nova trilha acadêmica independente, baseada em **um único sistema simples de empréstimos e reservas**. O AcervoLab evolui de Console C# para monólito com PostgreSQL/API/web, cloud, arquitetura modular, sistemas distribuídos e **Engenharia de IA** (ML, LLM, RAG, agentes, LLMOps, segurança, governança e operação).

- **Grade:** 6 semestres, 25 disciplinas, 312 tópicos, acesso livre, sem bloqueios de navegação.
- **Teoria:** cada conceito é documentado e versionado no GitHub em `docs/acervolab/theory.json`. Doze conceitos de POO/SOLID/GoF estudados anteriormente foram registrados sem marcação de domínio.
- **Progresso:** notas e status no navegador com exportação/importação; comprovação oficial em `PROGRESS.md` via commit após evidência.
- **Protocolo:** problema → teoria → decisão → incremento de código → teste → evidência → revisão (Método DECA e mastery gates).
- **Painel:** [AcervoLab Academy](https://lucastrevvos.github.io/software-mastery-roadmap/acervolab/) · [currículo](docs/acervolab/curriculum.json) · [teoria](docs/acervolab/theory.json) · [manual de continuidade](docs/acervolab/README.md) · [progresso oficial](docs/acervolab/PROGRESS.md).
- **Início técnico:** `ACV-101 / T01 — Problema e atores`. Não criar abstrações antes de haver problema demonstrado.

> A página é estática; atualização pública de teoria exige commit feito pelo assistente ou por quem edita o repositório. O painel não sincroniza automaticamente dados locais com o GitHub.

## Engenharia de Software Avançada — 5 módulos / 40 semanas

Trilha prática para evoluir de desenvolvedor para engenharia e arquitetura de sistemas de alto nível, com **480–640 horas** orientativas, projeto integrador **ServiceOps**, **40 semanas**, **5 projetos de consolidação** e **15 checkpoints de aceite**.

- **M1 (1–8):** algoritmos, estruturas de dados, runtime, código e testes.
- **M2 (9–16):** SQL/PLSQL, MVCC, locks, isolamento, deadlocks e otimização de SGBDs.
- **M3 (17–24):** design, Clean/Hexagonal Architecture, DDD e monólito modular.
- **M4 (25–32):** sistemas distribuídos, RabbitMQ, Saga, Transactional Outbox/Inbox e EDA.
- **M5 (33–40):** containers, CI/CD, Kubernetes, cloud, observabilidade e SRE.
- **Critério de domínio:** execução própria, testes, diagnósticos, documentação de trade-offs, evidências e revisão. Curso visto ≠ competência demonstrada.
- **Painel:** [Abrir Engenharia Avançada](https://lucastrevvos.github.io/software-mastery-roadmap/engenharia-avancada/) · [Currículo estruturado](docs/engenharia-avancada/data.json) · [Manual](docs/engenharia-avancada/README.md).
- **Persistência:** status de semanas/checkpoints e evidências ficam somente no navegador, com exportação/importação JSON (sem sync automático com GitHub).

> Trilha independente; não altera automaticamente o progresso já registrado nas demais especializações.

## Especialização Mobile Engineering — Android nativo + Flutter

- **Objetivo:** construir especialização mobile profunda, com Android/Kotlin/Jetpack Compose primeiro e Flutter depois, aproveitando experiência prévia em .NET, Carga Cheia e KM One.
- **Início pedagógico:** do zero, **sem diagnóstico inicial**; 7 fases e 80 tópicos, com evidência de domínio em cada gate.
- **Certificações:** Kotlin Professional Certificate by JetBrains (P1), GitHub Actions GH-200 (P2); Google Play Store Listing complementar e AWS Developer Associate opcional.
- **Painel interativo:** [Mobile Engineering Roadmap](https://lucastrevvos.github.io/software-mastery-roadmap/mobile/) · [currículo](docs/mobile/data.json) · [guia completo](docs/mobile/README.md) · [progresso oficial](docs/mobile/PROGRESS.md) · [credenciais](docs/mobile/CERTIFICACOES.md) · [carreira e portfólio](docs/mobile/CARREIRA_PORTFOLIO.md).
- **Persistência:** acompanhamento no navegador com exportação/importação JSON; conquistas oficiais são versionadas por commits, sem sincronização automática.

> Esta é uma trilha de **especialização independente**, não apaga as demais trilhas, nem afirma domínio anterior apenas por experiência profissional.

## Preparação vestibular UFSC/IFC 2027 — Projeto Arquimedes

- **Objetivo:** Engenharia Eletrônica; inscrição informada como realizada.
- **Matemática:** 15 blocos curriculares definidos para o curso, com **129 tópicos registrados**; as demais disciplinas já têm espaço reservado para detalhamento posterior.
- **Método:** Recall → Trace → Rebuild → Repair → Transfer → Retest. O status *estudado* não representa domínio; a promoção para *dominado* exige evidência e nível 6 ou 7.
- **Registro-base no GitHub:** [dados e tópicos](docs/vestibular/data.json); **painel interativo:** [abrir no GitHub Pages](https://lucastrevvos.github.io/software-mastery-roadmap/vestibular/).
- **Persistência:** cliques e lançamentos no painel ficam no navegador. Exportação/importação JSON fornece backup; dados oficiais do GitHub são atualizados por commits (não há sincronização automática).
- **Ponto de partida:** frações, decimais, porcentagens, juros simples, operações e conjuntos básicos foram **apresentados** nas aulas anteriores, mas ainda estão **sem Retest concluído**. Próxima aula: Razão e Proporção.

## Trilha temporária de concursos — CASAN → CGU 2026

- **CASAN — Analista de Sistemas / Desenvolvimento**: prova prevista para 22/11/2026; prioridade até essa data.
- **CGU — AFFC / TI / Desenvolvimento**: prova prevista para 13/12/2026; parte comum estudada antes e imersão após 22/11.
- **Diagnóstico-base Dataprev 2026 (extraoficial)**: 37 acertos em 70; 59,5/115 pontos (FGV preliminar de 13/10; sujeito a recursos). Principais intervenções: Português, governança, segurança, gestão do tempo; BI/ETL priorizado na janela CGU.
- **AMS concurso**: Workshop com 10 questões comentadas + Lab com 10 questões respondidas antes da correção; sem bloqueio de tópicos.
- **[Abrir painel de estudos CASAN → CGU](https://lucastrevvos.github.io/software-mastery-roadmap/concursos/estudos/)** · [Arquivo diagnóstico](docs/concursos/estudos/dataprev-2026-extraoficial.md) · [Plano estruturado](docs/concursos/estudos/plano-2026.json).

> Esta é uma janela temporária de foco em concursos, sem apagar ou reordenar definitivamente as trilhas de engenharia. A atualização de progresso no painel é local e pode ser exportada em JSON.

## Concurso Mastery Engine (CME)

Motor adaptativo de estudos para CASAN e CGU: prioridades por conteúdo do edital, urgência, desempenho observado, causa dos erros, gestão do tempo e recuperação espaçada. É um programa de treino **sem promessa de aprovação**.

- [Abrir motor CME no GitHub Pages](https://lucastrevvos.github.io/software-mastery-roadmap/concursos/estudos/motor.html)
- [Método e transparência do algoritmo](docs/concursos/estudos/MOTOR_ADAPTATIVO.md)
- O histórico inserido no CME permanece no navegador e deve ser exportado em JSON para backup/arquivamento; não há escrita automática no repositório.

## Estado registrado anteriormente — histórico de cursos e credenciais

- **CS50x:** concluído em 17/09/2026 — certificado oficial: https://certificates.cs50.io/45c5bcfe-b8cc-4aac-ad26-96b3f4824997.pdf?size=letter. Final Project: **LifeBoard** — https://github.com/lucastrevvos/lifeboard · demo: https://youtu.be/9Tg2Lx1C2bk.
- **freeCodeCamp JavaScript Certification:** em andamento e agora é a **trilha principal ativa**. Posição registrada: Variables and Strings; próximo exercício: Build a Sentence Maker.
- **CS50's Introduction to Databases with SQL:** em andamento em paralelo desde 18/09/2026; etapa atual: Week 0 — Querying — https://cs50.harvard.edu/sql/weeks/0/.
- **Foundational C# with Microsoft:** concluído (certificação registrada em `docs/data/progress.json`); aprofundamento aplicado de .NET permanece secundário.
- **Introduction to Linux (LFS101):** concluído em **20/11/2026**, certificado de conclusão emitido pela The Linux Foundation, ID `LF-kj0budahoa`. PDF original conferido e mantido fora do repositório público. **URL pública da Credly pendente**: a rota interna de compartilhamento não deve ser usada no currículo/LinkedIn. Diferente da certificação profissional LFCS ou do exame LPI Linux Essentials.
- **Jungle iGaming e KM One:** projetos em andamento; seus conteúdos técnicos estão mapeados em `docs/data/projects.json` com status reais (em prática/planejado), sem duplicação como módulos internos independentes.
- **GitHub Actions GH-200:** certificação não iniciada; será preparada com pipeline real e estudo oficial, sem confundir execução do projeto com aprovação na prova.
- **Programming Mastery Lab:** ativo em modo de checkpoints cumulativos. A conclusão do CS50x registra progresso externo, mas não promove automaticamente competências para Mastery 7.
- **Engineering Impact:** trilha transversal ativa para transformar maturidade técnica em projetos, documentação, open source e contribuição pública quando fizer sentido.
- **Método Especial JCI:** camada transversal ativa; Japão = profundidade, China = treino deliberado, Índia = aplicação/empregabilidade. Ver [JCI_METHOD.md](JCI_METHOD.md).


## Política do catálogo oficial — versão 3.6.0

A **Trilha completa** do painel lista exclusivamente **cursos ou tutoriais estruturados oferecidos oficialmente** por instituições/mantenedores, e **certificações/credenciais externas identificáveis**, gratuitas ou pagas.

Não entram como cursos independentes: trilhas guiadas por IA, documentos e artigos oficiais isolados, Mastery Gates, projetos internos e recortes próprios de documentação. Conteúdos como TypeScript, Node.js core, SWEBOK, .NET backend, arquitetura, CI/CD, observabilidade continuam sendo estudados conforme as necessidades do **Jungle iGaming** e **KM One**, ou como preparação para as credenciais externas mantidas.

- **Frontend único:** React pelo Full Stack Open, com Next.js Learn como evolução opcional no mesmo ecossistema; não manter outras trilhas de framework frontend no catálogo.
- **Credenciais mantidas:** Harvard/CS50, freeCodeCamp, Linux Foundation, LPI, Cisco, NestJS (cursos oficiais pagos), HackerRank, GitHub GH-200, AWS, Azure/Microsoft, IEEE, iSAQB, Helsinki, IBM, University of Maryland, Alteryx, Oracle e Carnegie Mellon SEI.
- **Preservação de histórico:** entradas antigas removidas do catálogo ficam documentadas em `docs/data/roadmap.json → meta.removedNonOfficialCourses`. Registros de estudos internos anteriores ficam em `docs/data/progress.json → archivedInternalTracks`, sem aparecer entre os cursos.

## Node.js — plano oficial com certificação freeCodeCamp

- **Formação principal:** [Back-End Development and APIs — freeCodeCamp](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/), gratuita, currículo oficial atualizado, com cinco projetos obrigatórios e avaliação final para certificado verificável.
- **Node.js Learn:** https://nodejs.org/learn fica somente como referência técnica mantida pelo Node.js, sem etapa ou certificação própria no catálogo.
- **LFW111:** retirado do roadmap; o usuário verificou que a Linux Foundation não oferece mais matrícula direta.
- **Na sequência:** HackerRank Node Basic como avaliação complementar opcional; NestJS Fundamentals como curso oficial especializado.
- **Situação:** trilha backend freeCodeCamp ainda não iniciada. JavaScript e CS50 SQL seguem em andamento.

## Linux Foundation — Cybersecurity Essentials (LFC108)

- **Curso oficial:** https://training.linuxfoundation.org/training/cybersecurity-essentials-lfc108/ (gratuito, ~1 hora de material, autoinstrucional).
- **Badge oficial:** https://www.credly.com/org/the-linux-foundation/badge/lfc108-cybersecurity-essentials (gratuito, após 70% na avaliação final).
- Aparece no catálogo ao lado do LFS101, antes dos conteúdos de redes; é uma credencial introdutória de conscientização em segurança, não exame profissional.
- **Situação:** não iniciado.

## Estratégia histórica de execução — Employment First (substituída pela direção vigente)

O roadmap é executado em **janelas de imersão**, não como uma lista de tecnologias estudadas em paralelo.

Regra operacional:

- no máximo **2 cursos ativos** ao mesmo tempo;
- **1 principal** (~70–80% do esforço);
- **1 complementar** (~20–30%);
- uma nova stack só abre quando a janela anterior atingiu um ponto claro de uso profissional.

Ordem estratégica atual:

1. **JavaScript + SQL** — concluir cursos e credenciais oficiais ativos.
2. **Node.js + NestJS** — certificar Node.js/Express pela freeCodeCamp; HackerRank Node opcional e cursos oficiais NestJS depois. Comprovar backend com Jungle iGaming e, futuramente, KM One.
3. **Full Stack Open + React** — ampliar candidaturas para full stack sem abandonar a identidade backend.
4. **Backend Senior Depth** — LFS101 e LFC108 (Linux Foundation), Cisco, GH-200, iSAQB, IEEE, AWS e Azure; DDD, SWEBOK, arquitetura, sistemas distribuídos e observabilidade como estudo aplicado dentro de Jungle/KM One.
5. **AI-Enabled Backend** — Python e fundamentos oficiais de IA; LLM apps, RAG, agentes e LLMOps entram no KM One por demanda real.
6. **C#/.NET + Azure** — credenciais oficiais Microsoft e prática de backend sem criar curso interno.
7. **Frontend React** — Full Stack Open primeiro e Next.js Learn como extensão opcional.
8. **AI/Data/Security avançados + Capstone** — especialização e credenciais de longo prazo.

> **Aprendizado aplicado:** Jungle iGaming é o laboratório atual de backend financeiro (NestJS, TDD, Money e ADRs). KM One é produto Android ativo; sua futura API NestJS/Neon/Azure será iniciada quando houver requisitos. Observabilidade, CI/CD, DDD, C4, mensageria, segurança e IA são competências incorporadas a esses dois projetos, com evidências e etapas futuras documentadas em [docs/data/projects.json](docs/data/projects.json).

> Empregabilidade Gate #2: após o Full Stack Open, ampliar candidaturas para posições Node/React/TypeScript Full Stack.


## Aprendizado integrado aos projetos — registro histórico

Os temas internos de DDD, C4/ADRs, consistência, mensageria, resiliência, observabilidade, containers, CI/CD, integração full stack, IA aplicada e defesa de arquitetura não são mais cursos avulsos da trilha principal.

- **Jungle iGaming:** NestJS/TypeScript, testes, Money, DDD, transações, concorrência, idempotência; próximos gates incluem integração, CI/CD, Docker, observabilidade e documentação arquitetural.
- **KM One:** Android/Kotlin ativo. Backend NestJS/Neon, segurança, Azure, GitHub Actions, C4, integrações, observabilidade e IA são entregas planejadas ou condicionais, não concluídas.
- **Certificações externas preservadas:** GitHub Actions GH-200, iSAQB, cloud e cursos oficiais ainda exigem preparação ou exame próprios. Implementar uma ferramenta no projeto não é conquistar a credencial.

A fonte de verdade de competências por projeto é `docs/data/projects.json`; os temas retirados do catálogo permanecem rastreados em `docs/data/roadmap.json → meta.projectIntegratedTopics`.

## Método do laboratório

Todo conhecimento importante pode passar por seis provas:

**Recall → Reason/Trace → Rebuild → Repair → Remix/Transfer → Retest**

A escala de domínio é:

- `0` desconhecido
- `1` reconhece
- `2` explica
- `3` executa com ajuda
- `4` executa sozinho
- `5` depura
- `6` transfere para problema novo
- `7` retido após revisões espaçadas

### Learning Mode

Durante laboratórios de aprendizagem, IA não entrega a solução completa antes da tentativa do aluno. Ela pode dar pistas, criar testes, revisar raciocínio, apontar classes de erro e elevar/reduzir dificuldade.

### Production Mode

Em trabalho real, vale usar ChatGPT, Codex, autocomplete, documentação e demais ferramentas para produtividade máxima.

## Método Especial JCI

O Mastery Lab é reforçado pelo **JCI — Japão, China e Índia**:

- **Japão:** primeiros princípios, mecanismos por baixo das abstrações, implementação e explicação;
- **China:** repetição progressiva, Error Ledger, variações, reteste e sessões cronometradas quando apropriado;
- **Índia:** DSA, Core CS, entrevistas, system design e aplicação prática.

Plataformas prioritárias: **Aizu Online Judge, AtCoder, Luogu, Nowcoder e CodeChef**. **NPTEL/IIT/SWAYAM** entra como aprofundamento universitário sob demanda, não como segunda grade curricular. Detalhes e política anti-inchaço em [JCI_METHOD.md](JCI_METHOD.md).

## Ciclo de trabalho

1. Lucas informa no chat um avanço real de curso.
2. O progresso é atualizado em `docs/data/progress.json`.
3. O conteúdo estudado é convertido em competências em `docs/data/mastery.json`.
4. Quando necessário, nasce um laboratório em `labs/` ou um Mastery Gate em `mastery-gates/`.
5. O [Método Especial JCI](JCI_METHOD.md) decide se o tópico merece profundidade extra, treino externo, reteste cronometrado ou aplicação profissional — sem duplicar cursos por burocracia.
6. Tópicos maduros são avaliados pela trilha [Engineering Impact](ENGINEERING_IMPACT.md): estudo apenas, projeto, artigo, open source, contribuição comunitária ou palestra.
7. Lucas executa localmente, faz commit e push.
8. O código é revisado no GitHub.
9. Erros conceituais recorrentes entram em `docs/data/error-ledger.json`.
10. Revisões futuras entram em `docs/data/reviews.json`.
11. Só após retenção e transferência o tópico chega a Mastery 7.

## Estrutura

```text
software-mastery-roadmap/
├── README.md
├── docs/                  # GitHub Pages / dashboard
│   ├── index.html
│   ├── css/app.css
│   ├── js/app.js
│   └── data/
├── labs/                  # exercícios implementados localmente
├── mastery-gates/         # provas de domínio
├── reviews/               # revisões espaçadas
└── projects/              # projetos integradores
```

## Regra de ouro

**Memória para fundamentos. Modelos mentais para mecanismos. Prática para padrões. Documentação para detalhes.**

---

Atualizado continuamente conforme o avanço real nos cursos e nos laboratórios.

## Método de execução vigente

DECA para aprender, TDD para construir, arquitetura evolutiva para crescer. O proprietário executa manualmente toda a construção e operação do novo backend; Codex audita/revisa, com exceção limitada à preparação histórica do repositório na Missão 04. [Política completa](docs/CAREER_STRATEGY.md).
