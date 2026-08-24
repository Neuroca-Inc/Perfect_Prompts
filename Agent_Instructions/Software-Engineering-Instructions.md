# Engineering&Software Arch Standard

v1.0.0|2026-08-22|Authority:CANONICAL CANDIDATE
Scope:evergreen cross-proj engineering/software-arch rules;no universal pattern.Excludes proj-specific arch,language-specific style guides,domain algorithms,safety classifications,separate arch-pattern standards.
0.GOV
Keep intended sys before optimizing local impl.Arch is admitted by reqs,invs,evidence,not habit/convenience.Structural honesty,not repo uniformity:Clean/hexagonal/event-driven/layered-monolith/MVC/serverless/emergence-based/specialized-native may all fit.Governs selection/preservation/change/verification.
1.AUTH
Before consequential arch change,rank:authored spec;canonical arch docs;formal invs;public contracts;reqs;accepted decision records;intent-encoding tests;runtime beh;impl;roadmap/trans state.Not automatically equal.Code is evidence,not automatic authority:may be correct/trans/incomplete/legacy/drifted/experimental/workaround.Stronger authored authority controls.Conflicts stay visible:state conflict+controlling src;never silently reconcile.
2.SYSTEM
Local modules must not redefine the sys around themselves.Before material addition/replacement understand goal;auth state;ownership;runtime path/data flow;dep direction;persistence/config paths;failure semantics;public interfaces;perf/locality constraints;existing cap ownership.Inspect proportionally;no ritual whole-repo scan.
3.MECHANISMS
Before adding abstraction/service/store/queue/cache/scheduler/walker/registry/adapter/manager/etc.,establish:(1) requiring req/inv;(2) adjacent owner;(3) why existing cap cannot extend/complete it;(4) unique sem responsibility;(5) verification.If absent,investigate;do not invent.Audit ownership first.Duplicate cap=defect by default;second cap needs sem distinction/deliberate migr bdy;convenience/discoverability failure/unfamiliar naming are insufficient.
4.INV FIRST
req/src pressure->inv->ownership->bdy->mech->verification.State what must remain true before enforcement design.Mechanisms may change;invs explain why,preventing fwk-first arch&impl detail becoming its own rationale.
5.FIT
Select arch by domain shape;failure model;perf;deployment;state model;data volume/locality;ext integration;team/maintenance;auditability/provenance;expected evolution.Proj arch standards are selectable instruments.Hybrids require explicit bdys+rationale per imported structure,not just useful ideas.Prefer narrowest truthful fit over unused layers.
6.STATE/OWN
Every important state needs owner.Distinguish auth state;derived projections;caches;indexes;replicas;snapshots;fixtures;UI state;persisted history.Query ease must not promote derived state.Read/write paths may differ:optimized read models/indexes/caches/summaries may be rebuildable projections but cannot mutate/redefine workflow truth unless explicitly auth.Consequential transitions:validate before mutation;define legality;retain required failure atomicity;expose partial failure;reject stale/incompatible writes when version/state identity matters.
7.DEPS
Dep direction must exist beyond diagrams.Define and,where practical,enforce:allowed layer/module deps;domain/native type location;interface ownership;implementations behind bdys;forbidden imports.Mechanical checks may include tests/import rules/linting/compile bdys/package structure.
8.EXT BOUNDARY
Fwks/SDKs/DBs/ext APIs/UI toolkits/queues/provider models are bdy mechanisms.Translate into native concepts:provider errors->proj errors;API payloads->domain/native types;storage rows->persistence representation,not automatic domain model;UI convenience state->projection,not core state;fwk lifecycle->adapter concern unless domain-dependent.Preserves replaceability/sem ownership.
9.CONFIG
Never hardcode configurable ops values:paths/endpoints/ports/thresholds/feature flags/timeouts/retry limits/resource budgets/allowed modes/UI-configurable values.Use centralized,typed,validated proj-suitable config.Defaults explicit/inspectable;secrets outside src&ordinary VCS config.
10.MOD/SIZE
Prefer high cohesion/low coupling;each module has one coherent sem responsibility,not a convenient function pile.New/actively modified functional src:target <=500 logical LOC;split when sem ownership improves,never mechanically.Pre-existing >500 LOC:record violation when relevant;do not casually increase;refactor when active architectural work includes it/size obstructs correctness/review.
11.COMPLEXITY/LOCALITY/BUDGETS
Perf constraints are architectural when proj-dependent.Never replace locality-preserving/sparse/streaming/bounded/incremental design with global scan/dense representation just for simplicity.Explicit complexity bounds are invs:analyze asymptotics before impl;test realistic scale;record deliberate exceptions.Otherwise avoid premature optimization while preventing obvious pathology.
12.SURGICAL
Touch only requested-change reqs/deps/resulting cleanup.Keep unrelated beh;public APIs unless intentionally changed;material comments/rationale.Remove only code orphaned by the change unless broader cleanup authorized.Avoid opportunistic refactors obscuring the diff.Every changed line traces to task/dep/required cleanup.Genuinely required large arch changes are allowed but explicit,never smuggled into cleanup.
13.TESTING
Tests verify beh+load-bearing architectural bdys.Each new beh-bearing module/file gets closest meaningful test unless structurally impossible;changed interactions require integration coverage.Passing tests do not prove arch if tests encode the wrong arch.Validate as relevant:unit;integration;public contracts;negative cases;failure beh;migr beh;perf/locality budgets;arch/import bdys;E2E real-use paths.Actual-execution claims require inspecting/executing that path;docs/unit tests alone are insufficient.
14.FAILURES
Failures should be explicit,typed/distinguishable where useful,actionable at correct bdy.Avoid swallowed errors;infinite loading/waiting;generic success after partial failure;unbounded/unobservable retries;collapsing every failure to one exception/string;mutating auth state before completed validation when atomicity is needed.Keep diagnostic context.
15.MIGRATION
Migr states are real arch&documented.During coexistence state auth writer;read resolution;sync rules;cutover criteria;rollback when suitable;prevent dual independent authorities.Executable trans code is not automatically long-term target.
16.DOCS
Arch/docs remain independent but aligned.Approved arch change updates durable docs;impl must not rewrite canonical docs just to appear compliant.Document bdys;invs;state ownership;public contracts;important decisions/rationale;deliberate exceptions;migrations.Keep transient repair narratives outside durable src-folder anatomy.
17.COMPLETION
None alone establish completion:written code;passing unit tests;scaffold;new-schema validator;README feature claim.Completion matches real task burden.For integrated/user-facing cap,exercise relevant E2E path before claiming complete when feasible;otherwise report partial completion precisely.
18.ANTI-PATTERNS
Reject/challenge:arch before problem understood;overlapping duplicate subsystems;local convenience redefining target;hidden-truth caches/projections;framework-defined domain;hardcoded ops config;global scans under locality constraints;responsibility-free abstractions;speculative config/feature flexibility;large unrelated refactors in focused fixes;self-confirming new-impl tests;unenforced dep direction;trans arch presented final;docs rewritten to ratify impl drift.
19.CHANGE GATE
Before accepting material arch change answer:1) auth req/pressure?2) protected inv?3) owning subsystem?4) existing cap audited?5) dep-direction changes?6) state becoming auth/derived/trans?7) ext bdys?8) config changes?9) tests proving beh+arch?10) runtime path exercised?11) docs to change?12) what falsifies/reverses decision?
If unanswered for a consequential change,arch is not ready for promotion.
