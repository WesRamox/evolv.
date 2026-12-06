# evolv.

> Become your next version.

Uma plataforma de aprendizado gamificada que transforma objetivos pessoais em roadmaps interativos, ajudando o usuário a estudar com direção, consistência e autonomia.

**Status:** planejamento do MVP.

## 1. O que estamos construindo?

O evolv. não é uma plataforma de cursos. O usuário escolhe o que deseja aprender, organiza sua jornada, estuda com seus próprios materiais e acompanha sua evolução.

O produto resolve três problemas: não saber o que estudar, perder a consistência e não conseguir visualizar o próprio progresso.

**Público inicial:** pessoas que estudam tecnologia de forma autônoma. A plataforma não será limitada a esse nicho.

## 2. Como o usuário utiliza o app?

Exemplo: Wesley quer aprender arquitetura de software.

1. Cria sua conta e define uma meta diária de 60 minutos.
2. Cria um roadmap manualmente ou solicita uma sugestão à IA.
3. Personaliza as etapas e começa a jornada.
4. Escolhe um tópico, acessa seus materiais e inicia uma sessão de foco.
5. Registra o que aprendeu em uma anotação.
6. Conclui o tópico, recebe XP e acompanha seu progresso.
7. Retorna no dia seguinte, mantém seu streak e continua de onde parou.

```mermaid
flowchart TD
    A[Definir objetivo] --> B[Criar roadmap]
    B --> C[Escolher tópico]
    C --> D[Estudar / Modo foco]
    D --> E[Registrar aprendizado]
    E --> F[Concluir tópico]
    F --> G[Receber XP e atualizar progresso]
    G --> C
```

## 3. Estrutura de um roadmap

Um roadmap representa um objetivo. Ele é dividido em etapas, que agrupam tópicos de estudo.

```text
Roadmap: Arquitetura de Software
├── Etapa 1: Fundamentos
│   ├── Acoplamento e coesão
│   ├── Separação de responsabilidades
│   └── Injeção de dependência
├── Etapa 2: Design Patterns
│   ├── Strategy
│   └── Factory
└── Etapa 3: Processamento assíncrono
    ├── Queues e Workers
    └── Retry e DLQ
```

Cada tópico pode ter descrição, materiais de referência, estimativa de estudo, anotações e status. No MVP, a ordem é uma sugestão: o usuário pode estudar qualquer tópico. Dependências obrigatórias e ramificações ficam para depois.

## 4. Telas do MVP

| Tela | O que deve permitir |
| --- | --- |
| Login / cadastro | Criar conta e acessar dados pessoais. |
| Dashboard | Ver XP, nível, streak, meta diária e continuar um roadmap. |
| Meus roadmaps | Listar, criar, editar e arquivar jornadas. |
| Criar roadmap | Escolher criação manual ou por IA e revisar a estrutura. |
| Detalhes do roadmap | Navegar pelas etapas e visualizar o progresso. |
| Detalhes do tópico | Ler descrição, acessar materiais, iniciar foco, escrever notas e concluir. |
| Modo foco | Iniciar, pausar, retomar e encerrar uma sessão. |
| Anotações | Consultar e editar anotações dos estudos. |
| Perfil | Consultar nível, histórico, conquistas e configurar meta diária. |

Navegação principal: Início · Roadmaps · Anotações · Perfil. O modo foco pode ser aberto a partir do tópico.

## 5. Regras de negócio iniciais

### Roadmaps e progresso

- Cada roadmap pertence a um usuário.
- Etapas e tópicos podem ser criados e reordenados.
- Tópicos possuem status `pending`, `in_progress` ou `completed`.
- Uma etapa está concluída quando todos os seus tópicos estão concluídos.
- Progresso do roadmap = tópicos concluídos / total de tópicos × 100. Um roadmap vazio tem 0%.
- É possível reabrir um tópico. A primeira conclusão é a única que concede XP.
- Arquivar um roadmap preserva seus dados e histórico.

### Gamificação

| Ação | XP inicial |
| --- | ---: |
| Concluir um tópico pela primeira vez | 25 |
| Concluir uma sessão de foco de pelo menos 15 minutos | 15 |
| Concluir um roadmap pela primeira vez | 100 |

- A recompensa é calculada no backend e registrada em um histórico de XP.
- A mesma ação não pode conceder XP duas vezes, mesmo com requisições concorrentes.
- Nível inicial: 1. A cada 100 XP acumulados, o usuário sobe um nível.
- Conquistas iniciais: primeiro tópico, primeiro roadmap, 7 dias de streak e 10 sessões válidas.
- XP indica participação na plataforma, não comprova domínio técnico.

### Streak e foco

- Um dia é ativo quando o usuário conclui um tópico pela primeira vez ou acumula pelo menos 15 minutos de foco válido.
- Streak conta dias ativos consecutivos no fuso horário do usuário; várias atividades no mesmo dia não aumentam a sequência.
- A meta diária de minutos é independente do streak.
- Sessões registram duração efetiva, descontando pausas; apenas uma sessão ativa por usuário.
- Sessões encerradas abaixo de 15 minutos contam para o tempo estudado, mas não geram XP individual.

### Anotações e IA

- Uma anotação pode ser vinculada a um tópico ou ser independente.
- Começar com Markdown; editor avançado é opcional.
- A IA recebe objetivo, nível atual e disponibilidade e retorna uma sugestão estruturada de etapas e tópicos.
- O usuário revisa e edita a sugestão antes de salvar o roadmap.
- Validar a resposta da IA no backend. Falhas não devem criar roadmaps incompletos.

> As regras de XP, streak e organização são hipóteses iniciais, ajustáveis após testar o produto.

## 6. Passo a passo de construção

A ordem abaixo prioriza o fluxo principal antes de funcionalidades complementares. Não comece pelo dashboard completo: ele depende de dados que ainda não existem.

### 0 — Fundação

- [ ] Criar repositório e organizar frontend e backend.
- [ ] Configurar NestJS, Next.js, PostgreSQL, Prisma e Docker Compose.
- [ ] Configurar variáveis de ambiente, migrations e testes básicos.
- [ ] Definir modelo inicial de usuário e autenticação (usuário de teste apenas no ambiente local, se necessário).

**Pronto quando:** a API conecta ao banco e o ambiente pode ser iniciado localmente.

### 1 — Roadmaps manuais (núcleo do produto)

- [ ] Modelar `Roadmap`, `RoadmapStage` e `RoadmapTopic`.
- [ ] Criar endpoint para salvar um roadmap com etapas e tópicos.
- [ ] Implementar listagem, detalhes, edição, ordenação e arquivamento.
- [ ] Criar telas simples para criação e visualização.
- [ ] Testar persistência e acesso somente pelo proprietário.

**Pronto quando:** o usuário cria, consulta e edita uma jornada manualmente.

### 2 — Geração por IA

- [ ] Criar formulário de objetivo, nível e disponibilidade.
- [ ] Definir contrato da resposta estruturada e validar os dados.
- [ ] Implementar geração inicialmente simples, podendo usar um provedor simulado durante os testes.
- [ ] Permitir revisar, editar e salvar a sugestão.
- [ ] Evoluir para queue e worker quando a latência ou o estudo de processamento assíncrono justificar.

**Pronto quando:** uma sugestão da IA se transforma em um roadmap editável sem duplicar dados nem salvar respostas inválidas.

### 3 — Progresso e aprendizado

- [ ] Alterar status dos tópicos.
- [ ] Calcular progresso de etapas e roadmaps.
- [ ] Exibir próximo tópico sugerido e opção de continuar estudo.
- [ ] Registrar conclusões e reaberturas.

**Pronto quando:** o usuário consegue percorrer uma jornada do início ao fim.

### 4 — XP, níveis e conquistas

- [ ] Criar histórico de XP e regras de recompensa.
- [ ] Calcular nível a partir do XP acumulado.
- [ ] Garantir atomicidade e impedir recompensas duplicadas.
- [ ] Desbloquear conquistas básicas sem duplicidade.
- [ ] Exibir recompensas na interface.

**Pronto quando:** concluir um tópico concede XP exatamente uma vez, inclusive sob concorrência.

### 5 — Modo foco e streak

- [ ] Criar timer com iniciar, pausar, retomar e encerrar.
- [ ] Persistir sessões vinculadas a tópicos.
- [ ] Calcular tempo estudado, meta diária e dias ativos.
- [ ] Calcular streak atual e recorde respeitando o fuso horário.
- [ ] Testar pausas, sessões curtas, virada de dia e requisições duplicadas.

**Pronto quando:** o estudo realizado aparece corretamente no histórico e na gamificação.

### 6 — Anotações

- [ ] Criar, editar, listar e excluir notas.
- [ ] Vincular notas a tópicos opcionalmente.
- [ ] Adicionar busca simples por título ou conteúdo.
- [ ] Validar autorização de acesso.

**Pronto quando:** o usuário consegue registrar e recuperar conhecimentos de uma jornada.

### 7 — Dashboard e lançamento do MVP

- [ ] Exibir roadmaps ativos, progresso, XP, nível e streak.
- [ ] Exibir tempo estudado e meta diária.
- [ ] Adicionar histórico semanal e conquistas.
- [ ] Validar autenticação, autorização, erros, estados vazios e responsividade.
- [ ] Configurar deploy, limites de uso da IA, logs e testes de fluxos críticos.
- [ ] Utilizar o produto e coletar feedback de usuários reais.

**Pronto quando:** o fluxo completo de criar um roadmap, estudar, anotar, concluir e evoluir funciona sem intervenção manual no banco.

## 7. Stack e arquitetura inicial

| Camada | Tecnologia proposta |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS e shadcn/ui |
| Backend | NestJS |
| Banco | PostgreSQL e Prisma |
| Autenticação | Better Auth (avaliar integração com a API NestJS) |
| IA | API de LLM com saída estruturada |
| Testes | Jest, Supertest e PostgreSQL de teste |
| Ambiente | Docker Compose |

Começar com monólito modular. Adicionar SQS ou BullMQ, worker, Redis e OpenTelemetry conforme necessidades e experimentos do plano J2. React Flow pode ser explorado após a versão linear dos roadmaps funcionar.

```text
evolv/
├── apps/
│   ├── web/
│   └── api/
├── docs/
│   ├── adr/
│   └── studies/
├── docker-compose.yml
└── README.md
```

Módulos previstos: `auth`, `users`, `roadmaps`, `learning`, `gamification`, `focus`, `notes`, `ai` e `analytics`. Criá-los à medida que suas responsabilidades surgirem.

Entidades previstas: `User`, `Roadmap`, `RoadmapStage`, `RoadmapTopic`, `TopicProgress`, `XPTransaction`, `Achievement`, `UserAchievement`, `StudySession` e `Note`. O streak pode inicialmente ser derivado do histórico de atividades. Não é necessário criar todas as tabelas de uma vez.

## 8. Conexão com meu plano J2

O projeto funciona como laboratório de engenharia. A ordem de estudos pode intercalar implementação e refatoração, sem exigir que todo o MVP esteja pronto em 60 horas.

| Semana | Estudo | Experimento no evolv. |
| --- | --- | --- |
| 01 | Acoplamento e coesão | Criação manual: Service vs. Use Case. |
| 02 | SOLID e composição | Fluxos manual e IA: `switch` vs. Strategy, se fizer sentido. |
| 03 | Domínio e persistência | Prisma direto vs. Repository. |
| 04 | Arquitetura modular | Limites e responsabilidades dos módulos. |
| 05 | Transações e concorrência | Progresso e XP sem duplicidade. |
| 06 | Queues e workers | Geração de roadmaps em background. |
| 07 | Resiliência | Timeout, retry, DLQ e idempotência. |
| 08 | Performance | Índices, agregações e cache no dashboard. |
| 09 | Testes | Unitários, integração e E2E. |
| 10 | Observabilidade | Logs, métricas e tracing API → worker. |
| 11 | System Design | Capacidade, custos e evolução da arquitetura. |
| 12 | Comunicação | Revisar ADRs, evidências e defender decisões. |

**Rotina:** segunda estudar; terça implementar; quarta comparar; quinta testar e medir; sexta documentar e argumentar. Uma hora por dia.

Para cada decisão relevante, registrar em `docs/adr/`:

- Qual problema estou resolvendo?
- Quais alternativas considerei?
- Quais vantagens, riscos e custos cada alternativa apresenta?
- Por que escolhi essa solução?
- Como validei e quando mudaria de opinião?

Testes e documentação começam na primeira semana. As semanas específicas aprofundam essas competências.

## 9. Fora do MVP

Mentor IA contínuo, flashcards e repetição espaçada, missões diárias, ranking, comunidade, roadmaps públicos, árvore global de habilidades, dependências entre tópicos, assinatura premium e aplicativo mobile nativo.

## 10. Primeira tarefa

**Implementar `POST /roadmaps` com criação manual de etapas e tópicos.**

```json
{
  "title": "Arquitetura de Software",
  "description": "Evoluir meu repertório técnico",
  "stages": [
    {
      "title": "Fundamentos",
      "topics": [
        { "title": "Acoplamento e coesão" },
        { "title": "Separação de responsabilidades" }
      ]
    }
  ]
}
```

Critérios de aceite: título válido, ordenação preservada, propriedade definida pelo usuário autenticado (ou fixture local), persistência atômica e rejeição de dados inválidos. Começar com Controller + Service + Prisma, escrever testes e depois comparar com Use Case separado.

---

**Norte do produto:** ajudar pessoas a aprender com direção e consistência.

**Norte técnico:** construir soluções simples, entender alternativas e evoluir a arquitetura com evidências.
