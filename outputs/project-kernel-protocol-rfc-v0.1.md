# Project Kernel Protocol

## Открытая спецификация управления знаниями, состоянием и ответственностью проекта

| Поле | Значение |
|---|---|
| Документ | Project Kernel Protocol (PKP) |
| Версия протокола | 0.1.0-draft |
| Статус | Draft Specification |
| Язык нормативного текста | Русский |
| Область применения | Коллективная разработка программного обеспечения независимыми исполнителями |
| Зависимость от модели, поставщика или стека | Отсутствует |

---

## 1. Статус документа и нормативный язык

Этот документ определяет Project Kernel Protocol — открытый, расширяемый и технологически нейтральный протокол организации коллективной разработки программного обеспечения. Он описывает архитектуру хранилища знаний, типы артефактов, роли, владение решениями, передачу ответственности, жизненный цикл задач и минимизацию контекста.

Протокол не является системой агентов, средой исполнения, оркестратором моделей, системой контроля версий, векторной базой, системой сборки или трекером задач. Такие системы могут реализовывать или обслуживать протокол, но не входят в его нормативное ядро.

Ключевые слова **ДОЛЖЕН**, **НЕ ДОЛЖЕН**, **СЛЕДУЕТ**, **НЕ СЛЕДУЕТ** и **МОЖЕТ** обозначают соответственно обязательное требование, запрет, рекомендацию, нежелательную практику и допустимую возможность.

### 1.1. Цели

PKP должен обеспечивать:

1. продолжение работы без истории переписки;
2. взаимозаменяемость людей, локальных, облачных и будущих исполнителей;
3. проверяемую передачу ответственности между ролями;
4. сохранение причин решений, а не только их результатов;
5. минимальный достаточный контекст для каждой операции;
6. ручное, полуавтоматическое и автоматизированное применение одного формата;
7. масштабирование от одного исполнителя до множества параллельных исполнителей;
8. окончательный контроль со стороны человека.

### 1.2. Не-цели

PKP не определяет:

- конкретную модель или способ её вызова;
- конкретный формат репозитория, базы данных или транспорта;
- алгоритм планирования вычислительных ресурсов;
- язык программирования или SDK реализации;
- автономность исполнителя;
- механизм аутентификации конкретной платформы.

### 1.3. Основные инварианты

1. Проект живёт дольше любого исполнителя.
2. Исполнитель не является источником истины.
3. Чат, скрытое состояние и память процесса не являются артефактами проекта.
4. Знание считается принадлежащим проекту только после фиксации в нормативном артефакте.
5. Project Kernel является каноническим источником истины.
6. Поисковые индексы, кэши и производные представления не являются источником истины.
7. Роль определяет полномочия; идентичность исполнителя их не расширяет.
8. Изменение решения выполняет его владелец либо Human Override.
9. Любое исключение должно быть явно зафиксировано, ограничено по области и проверяемо.
10. Конституция изменяется только человеком.

---

## 2. Концептуальная модель

### 2.1. Термины

**Project Kernel** — совокупность канонических артефактов проекта и правил их жизненного цикла.

**Исполнитель (Executor)** — человек, модель или автоматизированный процесс, временно назначенный на роль.

**Роль (Role)** — версионированный контракт полномочий, входов, выходов и условий завершения.

**Артефакт (Artifact)** — адресуемая, типизированная, версионированная и проверяемая единица проектного знания или результата.

**Решение (Decision)** — утверждённое владельцем правило, выбор или ограничение в определённом домене.

**Владелец решения (Decision Owner)** — роль, имеющая исключительное право утверждать, изменять и отменять решение данного типа.

**Proposal** — формальный запрос владельцу на изменение решения или защищённого артефакта.

**Task** — единица работы с целью, областью, владельцем выполнения и автоматом состояний.

**Working Memory** — минимальное каноническое представление текущей операционной ситуации.

**Handoff** — явная передача задачи, состояния и ответственности от одной роли другой.

**Human Override** — приоритетное, аудируемое действие человека, изменяющее или отменяющее результат автоматизации.

### 2.2. Три логические плоскости

| Плоскость | Назначение | Основные артефакты |
|---|---|---|
| Governance | Полномочия, правила, состояния и контроль | Constitution, Roles, Ownership, State, Proposals |
| Knowledge | Долговременное проверяемое знание | ADR, Architecture, Glossary, Lessons, History |
| Work | Выполнение конкретной работы | Tasks, Working Memory, Artifacts, Reviews, Logs |

Разделение логическое: физическая реализация может использовать файловую систему, объектное хранилище, базу данных или их комбинацию, если сохраняет идентичность, историю и ссылки артефактов.

### 2.3. Каноничность и приоритет источников

При конфликте применяются источники в следующем порядке:

1. Human Override, действующий в своей заявленной области;
2. Constitution;
3. принятые ADR и утверждённые доменные решения;
4. утверждённые Proposals;
5. активное состояние и контракты задач;
6. проверенные знания и артефакты;
7. рабочие заметки и логи;
8. поисковые индексы и внешние материалы.

Более новый артефакт не имеет автоматического приоритета над более сильным классом источника. Конфликт ДОЛЖЕН быть разрешён владельцем соответствующего решения или человеком.

---

## 3. Архитектура Project Kernel

### 3.1. Рекомендуемая структура

Логические модули протокола именуются **Infrastructure, Constitution, Knowledge, Working Memory, Tasks, Artifacts, ADR, Proposals, Roles, Templates, State, Logs, Memory** и **Reviews**. В файловом профиле ниже им соответствуют одноимённые директории в нижнем регистре.

```text
project-kernel/
├── kernel.yaml
├── infrastructure/
│   ├── manifest.yaml
│   ├── validation/
│   ├── schemas/
│   ├── migrations/
│   └── integrations/
├── constitution/
│   ├── constitution.yaml
│   ├── sections/
│   └── amendments/
├── knowledge/
│   ├── architecture/
│   ├── glossary/
│   ├── constraints/
│   ├── roadmap/
│   ├── known-issues/
│   └── lessons/
├── working-memory/
│   ├── current.yaml
│   └── task-snapshots/
├── tasks/
│   ├── active/
│   ├── blocked/
│   ├── completed/
│   └── cancelled/
├── artifacts/
│   ├── inputs/
│   ├── outputs/
│   ├── evidence/
│   └── manifests/
├── adr/
│   ├── active/
│   ├── proposed/
│   ├── superseded/
│   └── rejected/
├── proposals/
│   ├── open/
│   ├── accepted/
│   ├── rejected/
│   ├── withdrawn/
│   └── implemented/
├── roles/
│   ├── registry.yaml
│   └── definitions/
├── templates/
│   ├── registry.yaml
│   ├── task/
│   ├── handoff/
│   ├── proposal/
│   ├── adr/
│   ├── review/
│   └── artifact/
├── state/
│   ├── project.yaml
│   ├── task-index.yaml
│   ├── locks.yaml
│   ├── ownership.yaml
│   └── overrides/
├── logs/
│   ├── events/
│   ├── handoffs/
│   ├── validations/
│   └── access/
├── memory/
│   ├── history/
│   ├── decision-timeline/
│   ├── assumption-ledger/
│   └── archive/
└── reviews/
    ├── pending/
    ├── findings/
    ├── accepted/
    └── dismissed/
```

Названия директорий могут быть адаптированы, однако типы артефактов и их семантика ДОЛЖНЫ сохраняться.

### 3.2. Назначение директорий

| Директория | Назначение | Нормативность |
|---|---|---|
| `infrastructure/` | Схемы, валидаторы, манифесты, адаптеры и миграции самого Project Kernel | Служебная, версионированная |
| `constitution/` | Неизменяемая для машин конституция и человеческие поправки | Высшая после Human Override |
| `knowledge/` | Текущее проверенное долговременное знание | Каноническое после утверждения |
| `working-memory/` | Минимальная сводка только активной работы | Каноническое оперативное состояние |
| `tasks/` | Контракты и жизненный цикл единиц работы | Каноническое |
| `artifacts/` | Входы, результаты, доказательства и их манифесты | Зависит от статуса артефакта |
| `adr/` | Архитектурные решения и их жизненный цикл | Каноническое для архитектуры |
| `proposals/` | Формальные запросы на изменение защищённых решений | Каноническое процессное |
| `roles/` | Реестр и контракты ролей | Нормативное |
| `templates/` | Версионированные форматы артефактов | Нормативное для новых экземпляров |
| `state/` | Состояние проекта, блокировки, владение, override | Каноническое управление |
| `logs/` | Append-only журнал событий и проверок | Аудиторское, не заменяет состояние |
| `memory/` | История, предположения, хронология и архив | Каноническое историческое знание |
| `reviews/` | Заключения, findings и их разрешение | Каноническое контрольное |

### 3.3. Корневой манифест

`kernel.yaml` ДОЛЖЕН содержать как минимум:

```yaml
kind: ProjectKernel
protocol_version: 0.1.0
project_id: pbp:<stable-project-id>
project_name: <human-readable-name>
constitution_ref: constitution:current
state_ref: state:project
role_registry_ref: roles:registry
ownership_ref: state:ownership
template_registry_ref: templates:registry
created_at: <timestamp>
created_by: <human-identity>
```

Формат YAML иллюстративен. Реализация МОЖЕТ использовать иной сериализуемый формат, сохраняя поля и семантику.

### 3.4. Общий envelope артефакта

Каждый адресуемый артефакт ДОЛЖЕН иметь метаданные:

```yaml
kind: <artifact-type>
id: <globally-stable-id>
schema_version: <semantic-version>
revision: <monotonic-revision>
status: <type-specific-status>
owner_role: <role-id>
created_at: <timestamp>
created_by:
  executor_id: <auditable-id>
  role: <role-id>
updated_at: <timestamp>
supersedes: <artifact-ref|null>
references: [<artifact-ref>]
integrity: <content-digest-or-equivalent>
content: <typed-payload>
```

`executor_id` нужен для аудита, но не предоставляет полномочий. Полномочия определяются назначенной ролью, ownership и состоянием задачи.

### 3.5. Идентичность, ссылки и целостность

- Идентификатор артефакта ДОЛЖЕН быть стабилен при перемещении.
- Редакции ДОЛЖНЫ быть монотонны и не переписываться задним числом.
- Ссылка ДОЛЖНА различать «последнюю допустимую редакцию» и «точно зафиксированную редакцию».
- Нормативные входы задачи СЛЕДУЕТ фиксировать точными редакциями.
- Удаление канонического артефакта заменяется tombstone или статусом, сохраняющим аудит.
- Производный артефакт ДОЛЖЕН ссылаться на источники и их редакции.

---

## 4. Project Constitution

### 4.1. Назначение и защита

Constitution определяет непереопределяемые машиной границы проекта. Ни одна роль, кроме Human, НЕ ДОЛЖНА изменять, заменять, удалять, ослаблять или обходить Constitution.

Любая машинная попытка изменения ДОЛЖНА:

1. быть отклонена;
2. породить событие нарушения;
3. не изменять активную редакцию;
4. при полезности идеи породить Proposal типа `constitutional-amendment-request`, адресованный Human, без готового автоматического применения.

### 4.2. Формат

```yaml
kind: Constitution
schema_version: 1.0.0
constitution_version: 1.0.0
status: active
authority: human-only
effective_from: <timestamp>
approved_by: [<human-identity>]
approval_evidence: [<signature-or-audit-ref>]
supersedes: <constitution-ref|null>
sections:
  architectural_principles: []
  technical_constraints: []
  coding_style: []
  development_rules: []
  prohibited_practices: []
  target_platforms: []
  ui_principles: []
  ux_principles: []
  security_requirements: []
  performance_requirements: []
  compliance_requirements: []
  exception_policy: {}
  amendment_policy: {}
```

Каждое правило СЛЕДУЕТ представлять как адресуемую запись:

```yaml
- rule_id: CONST-SEC-001
  statement: <normative-rule>
  rationale: <human-authored-reason>
  scope: [<components-or-all>]
  severity: mandatory
  verification: <how-compliance-is-demonstrated>
  exceptions: forbidden | human-approved
```

### 4.3. Порядок изменения

1. Любая роль МОЖЕТ создать запрос на поправку, но не поправку.
2. Только человек формулирует финальный текст, область и дату действия.
3. Поправка проходит человеческое утверждение и получает доказательство авторства.
4. Создаётся новая редакция; предыдущая остаётся доступной.
5. Выполняется анализ затронутых решений и задач.
6. Несовместимые активные задачи блокируются до человеческого решения или миграции.

Метка `human-approved`, добавленная исполнителем, не является доказательством. Реализация ДОЛЖНА отделять человеческую идентичность и полномочие от текстового содержимого.

---

## 5. Система ролей

### 5.1. Общие правила

- Исполнитель ДОЛЖЕН действовать только в рамках одной явно активной роли на конкретной операции.
- Один исполнитель МОЖЕТ последовательно выполнять разные роли, если соблюдено разделение обязанностей.
- Для высокорисковых изменений автор НЕ ДОЛЖЕН быть единственным утверждающим reviewer.
- Роль не наследует знания из предыдущего чата; входом служит Context Package.
- Назначение роли ДОЛЖНО быть записано в Task и журнале событий.

### 5.2. Реестр основных ролей

| Роль | Назначение | Владеет | Ключевой запрет |
|---|---|---|---|
| Orchestrator | Управлять потоком, назначениями и зависимостями | Task flow, handoff | Не принимает доменные решения вместо владельцев |
| Architect | Проектировать структуру и интерфейсы системы | Architecture, API по политике проекта | Не утверждает собственное решение без требуемого review |
| Implementer | Создавать продуктовые изменения по утверждённому решению | Реализация в назначенной области | Не меняет требования и архитектуру напрямую |
| Reviewer | Независимо проверять корректность и соответствие | Review disposition в своей области | Не подменяет автора скрытым редизайном |
| Archivist | Сохранять историю, связи и актуальность знаний | Архивные метаданные, хронология | Не принимает инженерных решений |
| Researcher | Получать и оценивать внешние или внутренние сведения | Research evidence | Не превращает гипотезу в решение |
| Tester | Проверять поведение и качество | Test strategy/results по ownership | Не ослабляет критерии ради прохождения |
| UX Reviewer | Проверять пригодность, доступность и UX-принципы | UX findings/disposition | Не меняет продуктовую цель единолично |
| Security Reviewer | Оценивать угрозы и безопасность | Security findings/disposition | Не принимает продуктовый риск за Human |
| Performance Reviewer | Оценивать бюджет и характеристики | Performance findings/disposition | Не оптимизирует ценой нарушений без Proposal |
| Human | Высшая власть, конституция и override | Constitution и окончательные исключения | Действия должны оставаться аудируемыми |

### 5.3. Рекомендуемые дополнительные роли

| Роль | Назначение |
|---|---|
| Product Owner | Владелец целей, приоритетов и критериев ценности |
| Documentation Steward | Владелец пользовательской и инженерной документации |
| Release Manager | Владелец состава, готовности и отмены релиза |
| Data Steward | Владелец схем, качества, происхождения и сроков хранения данных |
| Compliance Reviewer | Проверка нормативных и лицензионных ограничений |
| Migration Steward | Планирование совместимости и миграций протокола/проекта |

### 5.4. Профили ролей

#### Orchestrator

- **Обязанности:** декомпозиция задач; назначение ролей; проверка готовности входов; маршрутизация; управление блокировками, lease и handoff; эскалация конфликтов.
- **Доступные действия:** создавать и обновлять Task/State; собирать Context Package; запрашивать review; отменять просроченное назначение по правилам.
- **Запрещено:** редактировать Constitution; утверждать ADR, security, UX или иной домен без соответствующего ownership; объявлять работу завершённой при незакрытых обязательных findings.
- **Входы:** цель, приоритет, зависимости, ownership map, state machine.
- **Выходы:** Task Contract, назначения, transition records, handoff, эскалации.
- **Завершение:** маршрут согласован, обязательные роли выполнены, состояние непротиворечиво.
- **Следующие роли:** любая роль, допустимая автоматом задачи.

#### Architect

- **Обязанности:** контекст и границы решения; варианты; trade-offs; интерфейсы; миграция; критерии пересмотра.
- **Доступные действия:** создавать proposal/ADR; обновлять принадлежащие архитектуре артефакты после утверждения.
- **Запрещено:** менять Constitution; скрывать альтернативы и риски; изменять чужой домен без Proposal.
- **Входы:** требования, ограничения, research, активные ADR, known issues.
- **Выходы:** архитектурное описание, ADR/Proposal, impact analysis, handoff.
- **Завершение:** решение проверяемо, владелец указан, review triggers и последствия описаны.
- **Следующие роли:** Reviewer, Security Reviewer, Performance Reviewer, Implementer, Human.

#### Implementer

- **Обязанности:** реализовать утверждённый scope; сохранить трассируемость; документировать отклонения и доказательства.
- **Доступные действия:** изменять только назначенные implementation artifacts; создавать Proposal при несоответствии плана реальности.
- **Запрещено:** самостоятельно менять требования, ADR, API, security controls или acceptance criteria.
- **Входы:** Task Contract, утверждённые решения, спецификация, acceptance criteria.
- **Выходы:** implementation artifacts, change manifest, evidence, ограничения, handoff.
- **Завершение:** критерии выполнены либо честно зафиксирован blocker; нет скрытых отклонений.
- **Следующие роли:** Tester, Reviewer, Documentation Steward, Architect.

#### Reviewer

- **Обязанности:** независимая проверка корректности, границ, соответствия и доказательств.
- **Доступные действия:** создавать findings; принимать, отклонять или запрашивать изменения в пределах review ownership.
- **Запрещено:** изменять проверяемый результат без нового назначения роли; принимать собственную высокорисковую работу.
- **Входы:** baseline, diff/manifest, критерии, evidence, связанные решения.
- **Выходы:** Review Record и findings с severity, evidence и disposition.
- **Завершение:** область покрыта; все findings классифицированы; решение однозначно.
- **Следующие роли:** Implementer, Architect, Orchestrator, Human, Archivist.

#### Archivist

- **Обязанности:** вести timeline решений; отслеживать supersession, изменённые предположения, противоречия, дубли и review triggers; сохранять причины.
- **Доступные действия:** связывать, индексировать, помечать устаревание; открывать review request или Proposal на пересмотр.
- **Запрещено:** выбирать инженерный вариант; менять статус решения на accepted/rejected; переписывать историю.
- **Входы:** ADR, Proposals, reviews, logs, assumption ledger, completed tasks.
- **Выходы:** archive record, contradiction report, stale-decision report, review candidates.
- **Завершение:** происхождение и связи сохранены; активные противоречия переданы владельцам.
- **Следующие роли:** соответствующий Decision Owner, Reviewer, Human.

#### Researcher

- **Обязанности:** формулировать вопросы; собирать источники; отделять факты от выводов; оценивать свежесть и уверенность.
- **Доступные действия:** создавать research notes/evidence и предлагать варианты.
- **Запрещено:** утверждать проектное решение; выдавать непроверенный вывод за факт.
- **Входы:** research question, scope, ограничения, критерии источников.
- **Выходы:** evidence bundle, synthesis, gaps, confidence, expiry/recheck date.
- **Завершение:** вопрос покрыт либо пробел явно указан; источники трассируемы.
- **Следующие роли:** Architect, Product Owner, Security Reviewer, Human.

#### Tester

- **Обязанности:** определить покрытие; проверить acceptance criteria и регрессии; сохранить воспроизводимые результаты.
- **Доступные действия:** владеть test artifacts; создавать defect/findings; блокировать переход при обязательном провале.
- **Запрещено:** менять ожидаемое поведение без владельца требований; скрывать нестабильность.
- **Входы:** criteria, implementation artifacts, risk profile, test baseline.
- **Выходы:** test plan, results, evidence, defects, residual risk.
- **Завершение:** обязательное покрытие выполнено; результаты и непроверенные области явны.
- **Следующие роли:** Implementer, Reviewer, Security Reviewer, Orchestrator.

#### UX Reviewer

- **Обязанности:** проверить UX-принципы, доступность, согласованность, ошибки и ключевые сценарии.
- **Доступные действия:** создавать UX findings; утверждать UX-аспект в пределах ownership.
- **Запрещено:** единолично менять бизнес-цель или техническую архитектуру.
- **Входы:** UX principles, journeys, prototypes/artifacts, acceptance criteria.
- **Выходы:** UX review, findings, evidence, residual concerns.
- **Завершение:** критические сценарии и обязательные требования проверены.
- **Следующие роли:** Implementer, Architect, Product Owner, Human.

#### Security Reviewer

- **Обязанности:** threat analysis, проверка controls, данных, границ доверия и остаточного риска.
- **Доступные действия:** создавать security findings; блокировать нарушение Constitution; принять доменный результат в рамках политики.
- **Запрещено:** единолично принимать риск, зарезервированный за человеком; менять продуктовую область скрыто.
- **Входы:** security requirements, architecture, data flows, change manifest, evidence.
- **Выходы:** security review, threat updates, findings, residual risk statement.
- **Завершение:** scope и угрозы покрыты; критические findings закрыты или приняты человеком.
- **Следующие роли:** Implementer, Architect, Human, Archivist.

#### Performance Reviewer

- **Обязанности:** проверить бюджеты, методику измерений, деградации, масштабирование и ресурсные trade-offs.
- **Доступные действия:** создавать findings; утверждать performance aspect в пределах ownership.
- **Запрещено:** менять функциональную семантику или security controls без Proposal.
- **Входы:** budgets, workloads, baselines, implementation evidence.
- **Выходы:** performance review, measurements, findings, capacity assumptions.
- **Завершение:** бюджеты проверены либо отклонение эскалировано владельцу.
- **Следующие роли:** Implementer, Architect, Human, Archivist.

#### Human

- **Обязанности:** определять Constitution; разрешать неустранимые конфликты; принимать исключения и остаточный риск; осуществлять override.
- **Доступные действия:** любые явно авторизованные действия, включая остановку, откат, переназначение и поправку Конституции.
- **Запрещено протоколом:** скрывать авторство или стирать аудит. Технически человек имеет последнее слово, но действие ДОЛЖНО быть зафиксировано.
- **Входы:** любые релевантные артефакты и эскалации.
- **Выходы:** signed decision, amendment, override record, risk acceptance.
- **Завершение:** решение однозначно, область и последствия зафиксированы.
- **Следующие роли:** любая.

---

## 6. Единый контракт выполнения роли

Каждое назначение роли ДОЛЖНО создавать Role Execution Contract:

```yaml
kind: RoleExecutionContract
schema_version: 1.0.0
execution_id: <stable-id>
task_ref: <task-ref>
role_ref: <role-definition@version>
executor_id: <auditable-executor-id>
assignment_revision: <number>
input:
  context_package_ref: <ref>
  required_artifacts: [<pinned-ref>]
  assumptions: []
output:
  required_artifact_types: []
  destination_refs: []
allowed_files: [<path-or-artifact-scope>]
forbidden_files: [<path-or-artifact-scope>]
ownership:
  decision_domains: []
  writable_artifacts: []
  leased_resources: []
completion_criteria: []
next_roles: []
update_rules:
  progress_events: <policy>
  stale_after: <duration-or-condition>
  handoff_required: true
proposal_rules:
  required_when: []
  target_owner_resolution: <policy>
error_handling:
  retry_policy: <policy>
  blocker_policy: <policy>
  partial_output_policy: <policy>
  escalation_role: <role-id>
```

### 6.1. Семантика полей

- **Input** — исчерпывающий Context Package; неявные входы запрещены.
- **Output** — обязательные типы результатов и места их регистрации.
- **Allowed Files** — максимально узкая область записи; отсутствие пути не означает разрешение.
- **Forbidden Files** — абсолютные запреты, включая Constitution и чужие ownership-домены.
- **Ownership** — решения и артефакты, временно или постоянно контролируемые ролью.
- **Completion Criteria** — проверяемые условия, а не субъективное «готово».
- **Next Roles** — допустимые адресаты handoff.
- **Update Rules** — когда обновлять состояние и когда назначение считается устаревшим.
- **Proposal Rules** — какие отклонения требуют Proposal и кому он адресуется.
- **Error Handling** — повтор, частичный результат, blocker, rollback и эскалация.

### 6.2. Правила выполнения

1. Исполнитель ДОЛЖЕН подтвердить поддерживаемую версию контракта.
2. Входы ДОЛЖНЫ пройти валидацию до начала записи.
3. Работа вне `allowed_files` считается недействительной независимо от качества результата.
4. При обнаружении необходимого изменения вне ownership исполнитель останавливает зависимую часть и создаёт Proposal.
5. Частичный результат ДОЛЖЕН быть помечен `partial` и не может автоматически пройти следующий gate.
6. Завершение действительно только после публикации output, evidence и Handoff Record.

---

## 7. Ownership Model

### 7.1. Принцип

Каждый класс решения ДОЛЖЕН иметь ровно одного активного владельца-роль в пределах области. Для крупного проекта области могут быть иерархическими, но разрешение владельца должно быть однозначным.

Пример реестра:

| Домен решения | Владелец по умолчанию | Обязательные консультанты | Кто принимает исключение |
|---|---|---|---|
| Architecture | Architect | Security, Performance, affected owners | Human |
| API / Interfaces | Architect или API Steward | Implementer, Tester, consumers | Human/Product Owner |
| Security | Security Reviewer | Architect, Data Steward | Human |
| Tests / Quality gates | Tester | Implementer, Reviewer | Human |
| UX / Accessibility | UX Reviewer | Product Owner, Implementer | Human/Product Owner |
| Performance | Performance Reviewer | Architect, Implementer | Human |
| Documentation | Documentation Steward | Domain owner | Human |
| Product requirements | Product Owner | UX, Architect | Human |
| Data governance | Data Steward | Security, Architect | Human |
| Release | Release Manager | all required gates | Human |
| Constitution | Human | любые консультанты | Human only |

### 7.2. Запись ownership

```yaml
kind: OwnershipRule
schema_version: 1.0.0
domain: security.authentication
scope: component:<id>
owner_role: security-reviewer
delegation: forbidden | explicit-only
required_consulted_roles: [architect]
required_review_roles: [reviewer]
effective_from: <timestamp>
supersedes: <ref|null>
```

### 7.3. Правила изменения

- Не-владелец МОЖЕТ предлагать, исследовать и реализовать утверждённое изменение, но НЕ ДОЛЖЕН менять решение напрямую.
- Владелец не может делегировать ответственность неявно.
- Временная делегация ДОЛЖНА иметь область, срок и журнал.
- Пересечение ownership разрешается правилом «наиболее специфическая область», затем явным приоритетом; отсутствие однозначности создаёт конфликт.
- Изменение ownership само является защищённым решением и требует Proposal владельцу governance либо Human.

---

## 8. Proposal System

### 8.1. Когда Proposal обязателен

Proposal ДОЛЖЕН быть создан, если требуется:

- изменить артефакт чужого ownership;
- отклониться от принятого ADR или требований;
- ослабить quality gate, security, UX или performance constraint;
- изменить публичный контракт, данные, совместимость или roadmap;
- разрешить конфликт канонических источников;
- предложить поправку к Constitution;
- принять существенный остаточный риск.

### 8.2. Формат Proposal

```yaml
kind: Proposal
schema_version: 1.0.0
proposal_id: PROP-<id>
status: draft | submitted | under-review | accepted | rejected | withdrawn | implemented | expired
title: <short-title>
proposer:
  executor_id: <id>
  role: <role-id>
decision_owner: <role-id>
criticality: low | medium | high | critical
risk:
  level: low | medium | high | critical
  categories: []
change:
  current_state: <what-exists>
  proposed_state: <what-will-change>
  reason: <why>
  consequences:
    positive: []
    negative: []
    unknown: []
  affected_artifacts: [<pinned-ref>]
  compatibility: <impact>
  migration: <required-actions-or-none>
alternatives: []
evidence: [<ref>]
review:
  required_roles: []
  results: []
decision:
  result: pending | accepted | rejected | needs-revision
  decided_by: <owner-execution-ref|null>
  rationale: <required-on-decision>
  conditions: []
  decided_at: <timestamp|null>
implementation:
  task_refs: []
  verification_refs: []
```

### 8.3. Жизненный цикл

```text
draft → submitted → under-review → accepted → implemented
  │         │             │          └→ expired
  │         │             ├→ needs revision → submitted
  │         │             └→ rejected
  └─────────┴────────────────→ withdrawn
```

Принятие Proposal разрешает изменение, но не доказывает его реализацию. Статус `implemented` допускается только после ссылки на результат и проверку. Решение владельца ДОЛЖНО содержать rationale; молчание не считается согласием.

---

## 9. Architecture Decision Record

### 9.1. Формат ADR

```yaml
kind: ADR
schema_version: 1.0.0
adr_id: ADR-<id>
title: <title>
decision: <what-is-decided>
status: proposed | accepted | deprecated | superseded | rejected | under-review
owner: <decision-owner-role>
reason: <concise-why>
context: <problem-and-forces>
alternatives:
  - option: <description>
    rejection_reason: <reason>
trade_offs:
  benefits: []
  costs: []
  reversibility: easy | moderate | difficult
assumptions:
  - statement: <assumption>
    validation: <how-to-check>
    valid_until: <date-or-condition>
risks:
  - description: <risk>
    likelihood: <level>
    impact: <level>
    mitigation: <action>
review_trigger:
  events: []
  metrics: []
  periodic_review: <interval-or-none>
superseded_by: <adr-ref|null>
related_decisions: [<adr-ref>]
decision_lifetime:
  effective_from: <condition-or-date>
  expected_until: <condition-or-date>
  expiry_behavior: review-required | auto-deprecate
evidence: [<ref>]
approval: <owner-review-ref>
```

### 9.2. Правила ADR

1. Ни одно решение не является вечным или абсолютным запретом: оно имеет scope, assumptions, lifetime и review triggers.
2. `accepted` требует утверждения владельца.
3. Изменение сути принятого ADR создаёт новую редакцию решения либо новый ADR с `superseded_by`.
4. История не переписывается; неверное решение получает статус и объяснение.
5. Сработавший trigger переводит ADR в `under-review`, но не отменяет его автоматически, кроме явно заданного безопасного поведения.
6. Archivist обнаруживает triggers и противоречия, но итоговый статус меняет владелец.

---

## 10. Working Memory

### 10.1. Нормативное ограничение

Working Memory ДОЛЖНА содержать только:

- активные задачи;
- текущую стадию каждой задачи;
- следующую роль;
- активные блокировки;
- актуальные риски.

Она НЕ ДОЛЖНА содержать полные исследования, решения, стенограммы, реализацию, длинные планы или дубли долговременных знаний.

### 10.2. Формат

```yaml
kind: WorkingMemory
schema_version: 1.0.0
revision: <number>
updated_at: <timestamp>
active_tasks:
  - task_ref: <ref>
    stage: <state-id>
    next_role: <role-id>
    blockers: [<blocker-ref>]
    current_risks: [<risk-ref>]
```

Рабочая память является индексом состояния, а не его полной историей. Каждая ссылка должна вести к каноническому артефакту. После завершения задачи запись удаляется из `current` и сохраняется как исторический snapshot только при необходимости аудита.

### 10.3. Бюджет контекста

Реализация СЛЕДУЕТ задавать лимиты по числу активных записей, размеру и возрасту. Превышение устраняется архивацией и ссылками, а не потерей информации.

---

## 11. Long-term Knowledge и Memory

### 11.1. Канонические классы

| Класс | Содержание | Владелец по умолчанию |
|---|---|---|
| Architecture | Карта компонентов, границы, потоки, интерфейсы | Architect |
| Decisions | ADR и доменные решения | Соответствующий owner |
| History | Хронология изменений и причин | Archivist |
| Glossary | Термины и единый язык | Documentation Steward/Architect |
| Constraints | Технические и продуктовые ограничения | Domain owner |
| Roadmap | Направления, этапы, зависимости | Product Owner/Human |
| Known Issues | Подтверждённые проблемы и обходы | Соответствующий owner |
| Lessons | Обобщённые проверенные уроки | Archivist + owner approval |
| Assumption Ledger | Предположения, валидность и признаки изменения | Archivist |

### 11.2. Продвижение знания

Знание проходит состояния:

```text
observation → candidate → reviewed → canonical → deprecated/superseded → archived
```

- Наблюдение не считается фактом проекта.
- Candidate ДОЛЖЕН иметь источник и уровень уверенности.
- Canonical требует review владельца.
- Устаревание сохраняет прежнюю запись и связь с заменой.
- Lessons не должны выводиться только из одного неразобранного события.

### 11.3. Archivist loop

Archivist периодически или по событию:

1. связывает завершённые задачи с решениями и результатами;
2. проверяет сработавшие review triggers и истёкшие assumptions;
3. ищет противоречащие активные утверждения;
4. ищет семантические дубли;
5. создаёт отчёты и review requests владельцам;
6. архивирует производный шум согласно retention policy;
7. никогда не принимает инженерное решение сам.

---

## 12. Task, Handoff и State Machine

### 12.1. Контракт задачи

```yaml
kind: Task
schema_version: 1.0.0
task_id: TASK-<id>
title: <title>
objective: <desired-outcome>
scope:
  included: []
  excluded: []
priority: <level>
risk_class: <level>
state: new
owner_role: orchestrator
current_execution: <ref|null>
inputs: [<pinned-ref>]
acceptance_criteria: []
required_gates: []
dependencies: [<task-ref>]
blockers: []
outputs: []
history_ref: <event-stream-ref>
```

### 12.2. Базовые состояния

```text
New → Triage → Research → Architecture → Architecture Review
 → Ready for Implementation → Implementation → Code/Artifact Review
 → Testing → Security Review → Performance Review → UX Review
 → Documentation → Archive → Completed
```

Не каждая задача обязана проходить все стадии. Маршрут определяется risk class, затронутыми доменами, Constitution и ownership. Пропущенная стадия ДОЛЖНА иметь машиночитаемое основание `not-applicable`, утверждённое владельцем gate.

### 12.3. Допустимые переходы

| Из | В | Условие |
|---|---|---|
| New | Triage | Цель и инициатор известны |
| Triage | Research | Есть существенные неизвестные |
| Triage/Research | Architecture | Входы достаточны для выбора решения |
| Architecture | Architecture Review | Проект решения и impact analysis готовы |
| Architecture Review | Ready for Implementation | Обязательные owners приняли решения |
| Ready for Implementation | Implementation | Назначение и write scope получены |
| Implementation | Code/Artifact Review | Результат, manifest и evidence опубликованы |
| Code/Artifact Review | Testing | Нет блокирующих review findings |
| Testing | Domain Reviews | Тестовый gate пройден; домен применим |
| Domain Reviews | Documentation | Все обязательные gates пройдены |
| Documentation | Archive | Документация и knowledge updates готовы |
| Archive | Completed | Archivist подтвердил трассируемость и отсутствие открытых обязательств |
| Любое активное | Blocked | Есть внешняя блокировка или неразрешимый вход |
| Blocked | Предыдущее активное | Blocker разрешён и входы перепроверены |
| Любое активное | Cancelled | Human/Product authority отменил задачу |
| Completed | Reopened | Новое доказательство, дефект или Human Override |

### 12.4. Возвраты

- Review finding возвращает в ближайшую стадию, владеющую исправлением.
- Несостоятельное архитектурное предположение возвращает в Research или Architecture.
- Провал теста возвращает в Implementation; если причина в решении — в Architecture.
- Security/Performance/UX finding возвращает к Implementer или соответствующему owner согласно root cause.
- Любой возврат ДОЛЖЕН сохранять предыдущие результаты и добавлять причину перехода.
- Число циклов МОЖЕТ ограничиваться политикой; превышение эскалируется, но не считается успехом.

### 12.5. Transition Record

Каждый переход ДОЛЖЕН фиксировать: исходное и целевое состояние, task revision, инициирующую роль, доказательства выполненных guards, открытые риски, timestamp и следующий owner.

### 12.6. Handoff Record

```yaml
kind: Handoff
schema_version: 1.0.0
task_ref: <task@revision>
from_execution: <ref>
to_role: <role-id>
state_from: <state>
state_to: <state>
completed: [<artifact-ref>]
pending: []
decisions_made: [<decision-ref>]
proposals_open: [<proposal-ref>]
blockers: [<ref>]
risks: [<ref>]
context_package_ref: <ref>
acceptance_check: <result>
```

Получатель ДОЛЖЕН проверить handoff. Принятие не подразумевается. Невалидный handoff возвращается отправителю либо Orchestrator с перечнем недостающих элементов.

### 12.7. Конфликты и параллельность

Конфликт возникает при:

- несовместимых канонических утверждениях;
- конкурирующих изменениях одного ownership scope;
- неоднозначном владельце;
- несовместимых accepted Proposals;
- просроченном lease при незавершённой записи.

Разрешение:

1. остановить только конфликтующую область, не весь проект;
2. зафиксировать Conflict Record и затронутые редакции;
3. определить владельца по ownership registry;
4. собрать позиции как Proposals или Review findings;
5. владелец выбирает решение; междоменные тупики решает Human;
6. выполнить reconcile/rollback/новую редакцию;
7. Archivist фиксирует причину и последствия.

Для параллельной записи используются optimistic revision checks и/или leases. Lock не предоставляет право менять решение и не заменяет ownership.

---

## 13. Context Package и минимизация контекста

### 13.1. Принцип минимального достаточного контекста

Исполнитель ДОЛЖЕН получать только сведения, необходимые для текущей роли, scope и решения. Загрузка всего проекта целиком запрещена как стандартный режим.

### 13.2. Состав Context Package

```yaml
kind: ContextPackage
schema_version: 1.0.0
package_id: <id>
for_task: <task@revision>
for_role: <role@version>
purpose: <specific-operation>
constitution_rules: [<rule-ref>]
role_contract: <ref>
ownership_rules: [<ref>]
task_inputs: [<pinned-ref>]
relevant_decisions: [<pinned-ref>]
relevant_knowledge: [<pinned-ref>]
working_state: <minimal-state-ref>
open_findings: [<ref>]
excluded_context: [<class-and-reason>]
selection:
  method: <deterministic|search-assisted|human-curated>
  query_or_rules: <description>
  assembled_at: <timestamp>
integrity: <digest>
```

### 13.3. Слои контекста

1. **Обязательный нормативный:** применимые правила Constitution, role contract, ownership, Task.
2. **Закреплённый предметный:** конкретные ADR, спецификации, интерфейсы и baseline.
3. **Извлечённый релевантный:** найденные knowledge/evidence с указанием причин выбора.
4. **По запросу:** дополнительные артефакты при обнаружении пробела.

Исполнитель не должен угадывать недостающий нормативный контекст. Он создаёт `context-gap` blocker или запрос на расширение пакета.

---

## 14. Reviews и Quality Gates

### 14.1. Review Record

```yaml
kind: Review
schema_version: 1.0.0
review_id: <id>
review_type: general | architecture | test | security | performance | ux | documentation
subject: <artifact@revision>
baseline: [<pinned-ref>]
reviewer_execution: <ref>
independence: independent | self-review-disclosed | human
coverage: []
findings:
  - finding_id: <id>
    severity: info | minor | major | critical
    evidence: <ref-or-description>
    requirement_ref: <ref|null>
    disposition: open | fixed | accepted-risk | dismissed
    owner_role: <role-id>
result: pass | pass-with-conditions | changes-required | blocked
residual_risks: []
```

### 14.2. Правила gate

- `critical` finding блокирует переход, если Human явно не принял риск и Constitution допускает исключение.
- Dismissed finding требует rationale владельца review-домена.
- Исправление finding требует проверки новой редакции, а не простого изменения статуса.
- Self-review допустим для низкого риска, но ДОЛЖЕН быть раскрыт.
- Набор обязательных gates определяется до Implementation и не может быть ослаблен Implementer.

---

## 15. Model Independence и Executor Mapping

### 15.1. Нормативное разделение

Project Kernel НЕ ДОЛЖЕН содержать названия поставщиков или семейств моделей в:

- role definitions;
- tasks;
- decisions;
- state transitions;
- ownership;
- acceptance criteria.

Допускаются только абстрактные `executor_id` и capability requirements. Сведения о конкретном исполнителе хранятся во внешней конфигурации назначения.

### 15.2. Внешняя конфигурация отображения

Executor Mapping ДОЛЖЕН находиться вне Project Kernel и может иметь форму:

```yaml
kind: ExecutorMapping
schema_version: 1.0.0
project_ref: <project-id>
policy_revision: <number>
roles:
  architect:
    requirements:
      capabilities: [reasoning, structured-output]
      context_capacity: <minimum-class>
      data_policy: <classification>
    primary: executor-profile:architecture-primary
    fallbacks:
      - executor-profile:architecture-fallback-1
      - executor-profile:architecture-fallback-2
    human_escalation: executor-profile:human-architecture
  reviewer:
    primary: executor-profile:review-primary
    separation_of_duties: different_from_task_author
```

Профиль исполнителя МОЖЕТ содержать конкретную модель, человека, endpoint или локальный runtime, но эти сведения не должны проникать в канонические проектные решения. Смена mapping не требует миграции Project Kernel.

### 15.3. Capability negotiation

До назначения среда исполнения ДОЛЖНА проверить:

- поддерживаемую версию role contract и artifact schemas;
- способность читать требуемые форматы;
- допустимость классификации данных;
- необходимые инструменты и ограничения;
- separation of duties;
- пределы контекста.

Неспособность исполнителя не изменяет задачу: выбирается fallback или Human.

---

## 16. Vector Memory

### 16.1. Роль

Vector Search используется исключительно как механизм поиска релевантного контекста. Векторный индекс не является памятью проекта в нормативном смысле и никогда не заменяет Project Kernel.

### 16.2. Индексируемая запись

Каждый фрагмент индекса ДОЛЖЕН хранить:

- canonical artifact ID и точную revision;
- тип и статус артефакта;
- ownership domain;
- область проекта;
- действительность/время;
- уровень доступа;
- digest исходного содержимого;
- chunk boundaries;
- версию индексатора.

### 16.3. Поиск и проверка

```text
role/task query
  → access and scope filter
  → semantic retrieval
  → metadata/rule filtering
  → canonical artifact resolution
  → revision and integrity validation
  → Context Package selection
```

Результат без существующего канонического источника отбрасывается. При расхождении индекс перестраивается. Сходство не доказывает истинность, актуальность или применимость.

### 16.4. Безопасность и жизненный цикл

- Удалённые или ограниченные данные должны удаляться из индекса согласно политике.
- Access control применяется до и после retrieval.
- Embeddings и chunks считаются производными чувствительными данными.
- Reindex должен быть воспроизводим из Project Kernel.
- Переход на другую vector technology не меняет семантику протокола.

---

## 17. Protocol Versioning и миграции

### 17.1. Версионируемые сущности

Отдельную `schema_version` ДОЛЖНЫ иметь:

- Protocol;
- Role;
- ADR;
- Proposal;
- State/Transition;
- Artifact envelope и payload;
- Template;
- Constitution;
- Ownership rule;
- Context Package;
- Review и Handoff.

### 17.2. Семантика версий

Рекомендуется `MAJOR.MINOR.PATCH`:

- **MAJOR** — несовместимое изменение обязательной семантики или полей;
- **MINOR** — обратно совместимое добавление;
- **PATCH** — уточнение без изменения семантики.

Версия экземпляра артефакта и версия его схемы — разные значения. `revision` отражает изменение экземпляра, `schema_version` — формат, `protocol_version` — набор правил взаимодействия.

### 17.3. Compatibility declaration

Каждая реализация ДОЛЖНА публиковать:

```yaml
reads: [<version-ranges>]
writes: [<version-ranges>]
migrations: [<from-to-identifiers>]
unknown_field_policy: preserve | reject
```

Неизвестное обязательное поле требует отказа; неизвестное необязательное поле должно сохраняться при round-trip, если политика это допускает.

### 17.4. Миграция

1. Создать Migration Proposal и impact analysis.
2. Зафиксировать backup/snapshot и текущие digests.
3. Проверить путь миграции на копии или dry run.
4. Приостановить конфликтующие записи либо применить контролируемую online-policy.
5. Создать новые редакции; не переписывать историю.
6. Валидировать ссылки, ownership, state и инварианты.
7. Опубликовать Migration Record и rollback conditions.
8. Перестроить производные индексы.
9. Human утверждает несовместимые миграции Constitution и protocol major version.

Миграция ДОЛЖНА быть идемпотентной или явно защищённой от повторного применения.

---

## 18. Human Override

### 18.1. Гарантии

Человек всегда может:

- остановить или возобновить задачу;
- отменить автоматический переход;
- переназначить исполнителя или роль;
- отклонить или принять Proposal;
- принять допустимый остаточный риск;
- отменить решение;
- инициировать откат;
- изменить Constitution по человеческой процедуре.

### 18.2. Override Record

```yaml
kind: HumanOverride
schema_version: 1.0.0
override_id: <id>
human_identity: <verified-id>
action: stop | resume | replace | accept-risk | reject | revert | amend | other
scope: [<artifact-or-task-ref>]
reason: <required>
effective_at: <timestamp>
expires_at: <timestamp-or-null>
affected_rules: [<ref>]
required_followups: []
rollback_or_reversal: <instructions-or-none>
evidence: <signature-or-audit-ref>
```

Override не должен стирать исходное событие. Экстренное действие МОЖЕТ быть применено немедленно, но запись и последующая проверка обязательны. Override не превращает производный индекс или чат в источник истины.

---

## 19. Масштабирование и координация

### 19.1. Один исполнитель

Один исполнитель может выполнять несколько ролей последовательно. Он всё равно ДОЛЖЕН создавать handoff между ролями, раскрывать self-review и соблюдать ownership. Это сохраняет возможность позднее заменить его другим исполнителем.

### 19.2. Несколько и десятки исполнителей

Масштабирование обеспечивается через:

- декомпозицию на независимые scope;
- стабильные IDs и pinned revisions;
- ownership domains;
- leases/optimistic concurrency;
- append-only events;
- dependency graph задач;
- локальные Context Packages;
- независимые gates;
- иерархическое разрешение конфликтов.

Не следует использовать единый глобальный lock, единый гигантский контекст или одного постоянного «главного» исполнителя как обязательное условие.

### 19.3. Федерация

Крупные проекты МОГУТ иметь несколько Project Kernel partitions. Каждый partition ДОЛЖЕН иметь собственный manifest, ownership и state, а федеративный каталог — стабильные ссылки, trust policy, версии и владельцев межпроектных контрактов.

### 19.4. Сбои исполнителей

Назначение должно иметь lease/heartbeat policy. После сбоя:

1. незавершённые записи не получают статус accepted;
2. частичные результаты сохраняются как `partial`;
3. lease истекает;
4. Orchestrator собирает новый Context Package из артефактов;
5. новый исполнитель продолжает без истории чата.

---

## 20. Logs, аудит и воспроизводимость

### 20.1. События

Журнал ДОЛЖЕН быть append-only и включать:

- создание и изменение артефактов;
- назначения и завершения ролей;
- переходы состояний;
- получение и освобождение locks/leases;
- решения Proposal и ADR;
- findings и их disposition;
- Human Override;
- нарушения полномочий;
- миграции и проверки целостности.

### 20.2. Минимальное событие

```yaml
kind: Event
event_id: <id>
event_schema_version: 1.0.0
event_type: <type>
timestamp: <timestamp>
actor:
  executor_id: <id>
  role: <role-id>
subject: <artifact-ref>
before_revision: <number|null>
after_revision: <number|null>
task_ref: <ref|null>
reason_ref: <ref|null>
correlation_id: <id>
integrity: <digest-or-signature>
```

Логи объясняют, что произошло, но текущее состояние читается из `state/`. Восстановление состояния из событий МОЖЕТ поддерживаться, однако не является обязательным для совместимости v0.1.

---

## 21. Безопасность самого протокола

Реализация PKP ДОЛЖНА учитывать:

1. проверяемую идентичность человека и исполнителя;
2. role-based и scope-based authorization;
3. неизменность истории и защиту Constitution;
4. целостность ссылок и содержимого;
5. классификацию и минимизацию раскрываемого контекста;
6. защиту от инструкций, найденных внутри данных и внешних источников;
7. separation of duties для критических решений;
8. аудит override, миграций и доступа;
9. безопасное истечение leases;
10. сохранение provenance для импортированного знания.

Текст артефакта не может сам расширить полномочия своей роли. Авторизация проверяется инфраструктурой по активному контракту, ownership и Constitution.

---

## 22. Расширяемость

### 22.1. Новые роли

Новая роль должна:

- иметь уникальный ID и версию;
- реализовать единый role contract;
- определить ownership или явно заявить его отсутствие;
- не расширять полномочия существующих ролей неявно;
- указать совместимые предыдущие и следующие роли;
- определить migration/compatibility policy.

### 22.2. Новые типы артефактов

Тип должен иметь schema, lifecycle, owner, validation, retention, ссылки и правила конфликтов. Расширение не должно менять семантику неизвестного существующим реализациям обязательного поля.

### 22.3. Профили соответствия

Реализация МОЖЕТ заявлять профили:

| Профиль | Требования |
|---|---|
| Core | Manifest, Constitution, Roles, Ownership, Tasks, State, Artifacts, Logs |
| Collaborative | Core + Handoff, Reviews, Proposals, ADR |
| Automated | Collaborative + machine validation, leases, capability negotiation |
| Search-Enhanced | Любой профиль + производный vector search |
| Federated | Collaborative + межпроектные ссылки и trust policy |

Vector Search не является требованием Core.

---

## 23. Нормативные сценарии

### 23.1. Передача задачи другому исполнителю

1. Текущий исполнитель публикует результаты и Handoff.
2. Orchestrator завершает lease и фиксирует transition.
3. Формируется новый Context Package по роли.
4. Новый исполнитель проверяет версии, входы и ownership.
5. Работа продолжается без передачи чата.

### 23.2. Implementer обнаружил ошибку архитектуры

1. Implementer не изменяет ADR.
2. Публикует evidence и Proposal владельцу Architecture.
3. Зависимая часть задачи переходит в Blocked.
4. Architect рассматривает Proposal и при необходимости создаёт новый ADR.
5. После review задача возвращается в Ready for Implementation с новой pinned revision.

### 23.3. Изменилось предположение старого ADR

1. Archivist обнаруживает trigger в assumption ledger.
2. Создаёт review request, не меняя решение.
3. Architect оценивает актуальность, альтернативы и последствия.
4. ADR остаётся accepted, получает update или superseded согласно решению владельца.
5. Затронутые задачи получают новые риски или блокировки.

### 23.4. Конституционное противоречие

1. Любая роль останавливает конфликтующую операцию.
2. Orchestrator фиксирует blocker и violation event.
3. Машина не изменяет Constitution и не применяет исключение.
4. Human решает: изменить работу, выдать допустимое исключение либо принять поправку человеческой процедурой.

---

## 24. Проверка соответствия

Реализация соответствует PKP v0.1 Core, если она может доказать, что:

- Project Kernel является каноническим источником истины;
- чат не требуется для продолжения задачи;
- Constitution защищена от машинной записи;
- все изменения авторизуются ролью и ownership;
- чужое решение изменяется только через Proposal;
- task transitions проверяют guards и журналируются;
- каждый handoff содержит достаточные входы для следующей роли;
- Working Memory содержит только разрешённые категории;
- ADR имеют assumptions, review triggers и lifetime;
- Human Override доступен и аудируем;
- model mapping отделён от Project Kernel;
- vector index производен и проверяется по каноническому источнику;
- версии и миграции не переписывают историю.

### 24.1. Минимальные инвариантные проверки

1. У каждого активного Task ровно одно текущее состояние.
2. У каждого защищённого решения разрешается ровно один owner.
3. Каждый accepted Proposal имеет owner decision и rationale.
4. Каждый accepted ADR имеет review trigger и decision lifetime.
5. Каждый Completed Task имеет outputs, пройденные gates и archive record.
6. Ни один незакрытый critical finding не совместим с Completed без допустимого Human Override.
7. Каждая запись в Working Memory ссылается на активный Task.
8. Каждый Context Package содержит применимые Constitution и ownership rules.
9. Каждая машинная попытка изменить Constitution отклонена и журналирована.
10. Каждый производный поисковый результат разрешается в существующую каноническую revision.

---

## 25. Рекомендуемый минимальный набор шаблонов

Совместимая поставка СЛЕДУЕТ включать версионированные шаблоны:

1. Project Kernel Manifest;
2. Constitution и Amendment Request;
3. Role Definition и Role Execution Contract;
4. Task Contract;
5. Context Package;
6. Handoff Record;
7. Proposal;
8. ADR;
9. Review и Finding;
10. Research Evidence;
11. Ownership Rule;
12. Transition и Conflict Record;
13. Human Override;
14. Migration Record;
15. Artifact Manifest;
16. Archive Record.

Шаблон определяет структуру нового экземпляра, но не меняет существующие экземпляры автоматически. Обновление шаблона требует версии и, при несовместимости, миграции.

---

## 26. Итоговая модель ответственности

PKP отделяет четыре понятия, которые часто ошибочно смешиваются:

| Понятие | Отвечает на вопрос |
|---|---|
| Executor | Кто физически выполнил операцию? |
| Role | Какие действия были разрешены? |
| Ownership | Кто вправе принять или изменить решение? |
| Artifact | Где находится проверяемый результат и его причина? |

Исполнитель заменяем. Роль ограничена контрактом. Владелец решения определён явно. Артефакт переживает всех исполнителей. Благодаря этому любой совместимый исполнитель может продолжить проект, получив Task, Role Contract и минимальный Context Package, не имея доступа к истории разговоров.

---

## Приложение A. Сводная матрица переходов между ролями

| Текущая роль | Допустимые следующие роли |
|---|---|
| Orchestrator | Любая роль по state machine |
| Researcher | Architect, Product Owner, Security Reviewer, Human |
| Architect | Reviewer, Security Reviewer, Performance Reviewer, Implementer, Human |
| Implementer | Reviewer, Tester, Architect, Documentation Steward |
| Reviewer | Implementer, Architect, Orchestrator, Archivist, Human |
| Tester | Implementer, Reviewer, Security Reviewer, Orchestrator |
| Security Reviewer | Implementer, Architect, Human, Archivist |
| Performance Reviewer | Implementer, Architect, Human, Archivist |
| UX Reviewer | Implementer, Architect, Product Owner, Human |
| Documentation Steward | Reviewer, Archivist, Orchestrator |
| Archivist | Decision Owner, Reviewer, Human, Orchestrator |
| Human | Любая роль |

Матрица задаёт верхнюю границу. Конкретный Task Contract может только сузить её.

## Приложение B. Статусы ключевых артефактов

| Артефакт | Типовой lifecycle |
|---|---|
| Task | new → active → blocked/completed/cancelled → reopened |
| Proposal | draft → submitted → under-review → accepted/rejected → implemented/expired |
| ADR | proposed → accepted → under-review → deprecated/superseded |
| Review | pending → active → pass/changes-required/blocked → archived |
| Knowledge | observation → candidate → reviewed → canonical → deprecated → archived |
| Artifact | draft → produced → validated → accepted → superseded/archived |
| Migration | proposed → approved → dry-run → applied → validated/rolled-back |

## Приложение C. Открытые вопросы версии 0.1

Следующие темы намеренно оставлены профилям реализации или будущим версиям:

- единый транспорт обмена артефактами;
- криптографический формат подписи и trust roots;
- стандартный язык policy/guards;
- алгоритм семантического обнаружения противоречий;
- стандарт федеративного разрешения идентификаторов;
- обязательные retention periods;
- формальная модель eventual consistency;
- сертификационный набор тестов совместимости.

Эти вопросы не ослабляют основные инварианты: каноничность Project Kernel, role-based полномочия, ownership, артефактную передачу, Human Override и независимость от исполнителя.
