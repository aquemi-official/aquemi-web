# Page inventory

The draft website at https://aquemi-official.github.io/aquemi-web/ has 36 pages built from this system (the EMI and Products restructure of 2026-11-23 renamed the Systems pages as EMI skid pages and added the EDI skid, retired Compliance and Applications into content/retired/products-2026-11/ with their limits, configurations and supplier-check blocks re-homed on emi and quality, moved Documentation package to Services and Quality management to Company, and added Products with the P-40 and AeroWell pages, renamed Equipment and given EMI, P-80 and dosing tank the same day; pass 13 added privacy and retired ind-cdmo, and simplified every page on 2026-11-05: retired sections are in the section library, the earlier page files in content/retired/simplify-2026-11/; pass 11 added urs-guide, project-plan, first-system and buying, DR-026; pass 12 added ind-personal-care, ind-hospital-lab and ind-process, DR-027, renamed projects "Applications" and news "Technical notes", and made the header a mega menu, DR-029). Aquemi offers EMI, a modular Purified Water system of four skids in PP with PVC pretreatment (PT, RO, EDI, SDS) sharing one control panel, and standard products (P-40, P-80, dosing tank, AeroWell); the WFI, pure steam and biotechnology pages are retired to `content/retired/`. The repository is `Aquemi-Official/aquemi-web`; page copy lives in `content/pages.json`. Use this list when you design or write any page, deck or document so page names and structure match the site.

Every page is: NavBar, Hero, an optional SectionNav (pages whose blocks carry a short `nav` label, four or more), content sections, a closing navy Band, Footer, and the BackToTop button (shown once the reader is well down the page). The sections each page uses are listed below in order, each as `type (nav label, or heading when it has none, #anchor, fold: Look component)`; generated from the page files by the pass 12 integrator; `closing` notes a `cta.include` checklist, `cta.returns` and an explicit `cta.proof`.

## Home

| Page | Headline | Sections |
| --- | --- | --- |
| [Home](https://aquemi-official.github.io/aquemi-web/#home) | Modular Purified Water systems, from pretreatment to point of use | path (One package, one water path: SystemRun), table as router (Start from where your project is, #start: ManifoldRouter), grid (Same package, different limits by industry, #industries: IndustryDrops), steps (From order to water in use, #steps: ProjectRun), closing (checklist, returns) |

## Equipment

EMI (Water for industry) and the standard items (Water on site, Water from air) share the Equipment menu; the EMI pages keep their own section string "EMI" so their hero index lists the skids.

### EMI

| Page | Headline | Sections |
| --- | --- | --- |
| [EMI overview](https://aquemi-official.github.io/aquemi-web/#emi) | The skids your water needs | diagram (Modules, #modules: StrataRun), spec as gauges (Limits, #limits: LimitBento), grid (Configurations, #configurations: ConfigCards), spec (Site, #site: LimitPlan), faq (FAQ, #faq), closing (checklist, returns) |
| [PT · Pretreatment](https://aquemi-official.github.io/aquemi-web/#emi-pt) | Keep chlorine and scale off your membranes | diagram (The train, #train: SectionTrain), table as failures (Feed water, #feed-water, fold 3: MembraneAtlas), options as modules (Options, #options: OptionTaps), faq (FAQ, #faq), closing (checklist, returns) |
| [RO · Reverse osmosis](https://aquemi-official.github.io/aquemi-web/#emi-ro) | Reverse osmosis, sized for your coldest day | diagram (How it works, #process: WindingRoute), options as modules (Options, #options: GhostSkid), faq (FAQ, #faq), closing (checklist, returns) |
| [EDI · Electrodeionization](https://aquemi-official.github.io/aquemi-web/#emi-edi) | Ions out, no regeneration chemicals | diagram (How it works, #process: WindingRoute), options as modules (Options, #options: GhostSkid), faq (FAQ, #faq), closing (checklist, returns) |
| [SDS · Storage and distribution](https://aquemi-official.github.io/aquemi-web/#emi-sds) | Loops that hold quality to every outlet | spec as rules (Design rules, #sanitization, fold 4: RuleFigures), diagram (How it works, #loop: LoopCircuit), options as modules (Options, #options: LoopDock), faq (FAQ, #faq), closing (checklist, returns) |
| [Controls](https://aquemi-official.github.io/aquemi-web/#emi-controls) | Water data you can defend | diagram (Architecture, #layers: LayerStack), spec as callouts (Measurements, #instruments: SignalDial), faq (FAQ, #remote-access), closing (checklist, returns) |

### Standard equipment

| Page | Headline | Sections |
| --- | --- | --- |
| [All equipment](https://aquemi-official.github.io/aquemi-web/#equipment) | Water equipment, from a skid system to a cart | grid (Products, #range), table (EMI or a product, #which), faq (FAQ, #faq), closing (checklist, returns) |
| [P-40 portable pure-water cart](https://aquemi-official.github.io/aquemi-web/#p-40) | Low-mineral water, made where the job is | diagram (How it works, #process: WindingRoute), spec (Technical data, #data: ParamTiles, with the P-40 drawing in its blueprint cell), table (Consumables, #consumables: SparesKit), grid (Where it fits, #fits), docs (Documents, #documents), faq (FAQ, #faq), closing (checklist, returns) |
| [A-9 atmospheric water generator](https://aquemi-official.github.io/aquemi-web/#a-9) | Water from the air, into your own tank | diagram (How it works, #process: WindingRoute) · spec (Technical data, #data: ParamTiles with an A-9 nameplate) · table (Consumables, #consumables: SparesKit) · grid (Where it fits, #fits) · docs (Documents, #documents: DocList, three PDFs) · faq · related |
| [P-80 portable pure-water cart](https://aquemi-official.github.io/aquemi-web/#p-80) | More low-mineral water, made where the job is | diagram (How it works, #process: WindingRoute) · spec (Technical data, #data: ParamTiles with a P-80 nameplate) · table (Consumables, #consumables: SparesKit) · grid (Where it fits, #fits) · docs (Documents, #documents: DocList, two PDFs) · faq · related |
| [Dosing tank chemical dosing station](https://aquemi-official.github.io/aquemi-web/#dosing-tank) | A steady dose from one ready-built unit | diagram (How it works, #process: WindingRoute) · spec (Technical data, #data: ParamTiles with a nameplate) · table (Sizing, #sizing) · grid (Where it fits, #fits) · docs (Documents, #documents: DocList, two PDFs) · faq · related |
| [Portable CIP](https://aquemi-official.github.io/aquemi-web/#portable-cip) | Portable CIP: in design | spec (Technical data, #data), faq (FAQ, #faq), closing (checklist, returns) |

## Services

| Page | Headline | Sections |
| --- | --- | --- |
| [Services](https://aquemi-official.github.io/aquemi-web/#services) | Purified Water services, from design to upgrades | table as router (Where to start, #start: StairRouter), faq (FAQ, #faq), closing (checklist, returns) |
| [Writing your URS](https://aquemi-official.github.io/aquemi-web/#urs-guide) | Writing a URS for a Purified Water system | steps (Outline, #outline: BinderTabs), table (Must-haves, #priority: BidRoute), faq (FAQ, #faq), closing (checklist, returns) |
| [How a project runs](https://aquemi-official.github.io/aquemi-web/#project-plan) | How a project runs, from order to water in use | steps (Stages, #stages: CutoverSchedule), table as evidence (Who does what, #who: ReaderSplit), faq (FAQ, #changes), closing (checklist, returns) |
| [Process design and engineering](https://aquemi-official.github.io/aquemi-web/#svc-design) | Purified Water system design, traced to your URS | steps (Stages, #stages: FidelityLadder), docs (What you receive, #deliverables: IssuedSet), faq (FAQ, #faq), closing (checklist, returns) |
| [Fabrication](https://aquemi-official.github.io/aquemi-web/#svc-fabrication) | Trace any joint back to its welder and material | table as evidence (Joint log, #joint-log, fold 4: JointTag), steps (Hold points, #steps: JointSteps), faq (FAQ, #faq), closing (checklist, returns) |
| [FAT and SAT](https://aquemi-official.github.io/aquemi-web/#svc-fat-sat) | Watch it run on water before it ships | table as versus (FAT and SAT, #versus: VersusSpread), prose as explainer (Why water, #wet-run: WetRunHmi), steps (Process, #steps: TestSheet), faq (FAQ, #faq), closing (checklist, returns) |
| [Commissioning and qualification](https://aquemi-official.github.io/aquemi-web/#svc-cq) | IQ, OQ and a year of PQ | steps (Stages, #stages: StageTiles), table as roles (Who signs, #roles: SignatureBlocks), steps (PQ, #pq: PqCalendar), faq (FAQ, #faq), closing (checklist, returns) |
| [Documentation package](https://aquemi-official.github.io/aquemi-web/#svc-documentation) | Every document your auditor asks for | docs (Index, #index, fold 4: IndexSheet), spec (Site safety, #safety, fold 3: CostSkid), form (Specimens, #samples), faq (FAQ, #faq), closing (checklist, returns) |
| [Service and spare parts](https://aquemi-official.github.io/aquemi-web/#svc-service) | Service that keeps your water in specification | table as plans (Plans, #plans, fold 3: PlanChecker), spec (Running cost, #running-cost, fold 2: CostSkid), grid as route (Visits, #visit: VisitPlan), steps (Faults, #response: ResponseClock), faq (FAQ, #faq), closing (checklist, returns) |
| [Upgrades and retrofits](https://aquemi-official.github.io/aquemi-web/#svc-upgrades) | Upgrade the system you have | table as roles (Findings, #observation: ApprovalMerge), table as router (Upgrades, #upgrades: RetrofitPlant), grid as route (Assessment, #assessment: ReviewReticles), steps (How it runs, #steps: GateLine), faq (FAQ, #faq), closing (checklist, returns) |

## Industries

| Page | Headline | Sections |
| --- | --- | --- |
| [Industries](https://aquemi-official.github.io/aquemi-web/#industries) | Your product sets the grade | grid (Where it goes, #map: ApplicationWheel), diagram (Same package, #same-water: LimitWriters), faq (FAQ, #faq), closing (checklist, returns) |
| [Your first system](https://aquemi-official.github.io/aquemi-web/#first-system) | Planning your site's first Purified Water system | table as evidence (Is it for you, #fit: ReaderSplit), table as grades (Your water, #grade: DerivationSheet), spec (Your site, #site: RoomLimit), spec (Your team, #team: TimeCard), faq (FAQ, #faq), closing (checklist, returns) |
| [Pharmaceutical](https://aquemi-official.github.io/aquemi-web/#ind-pharma) | Water matched to your dosage forms | table as router (Where to start, #start: CheckerRouter), table as grades (Grade by dosage form, #grades: GradeLadder), table as grades (Natural health products, #nhp: GradeSwitch), faq (FAQ, #faq), closing (checklist, returns) |
| [Medical devices](https://aquemi-official.github.io/aquemi-web/#ind-meddevice) | Final rinse water you can defend at audit | table as router (Where to start, #start: NumeralIndex), table as grades (Grade by step, #grades: GradeMains), prose as explainer (At the washer, #rinse: WasherTrace), faq (FAQ, #faq), closing (checklist, returns) |
| [Cosmetics and personal care](https://aquemi-official.github.io/aquemi-web/#ind-personal-care) | Your product's class sets the water | table as router (Where to start, #start: MultiportRouter), table as grades (Water by product, #grade: CalcPad), grid (Where water goes, #uses: PlantStations), options as modules (From exchange DI, #from-di, fold 3: ModulePlinth), faq (FAQ, #faq), closing (checklist, returns) |
| [Hospitals and laboratories](https://aquemi-official.github.io/aquemi-web/#ind-hospital-lab) | Critical and reagent water, specified by your standard | table as evidence (Grades, #grades: GradeCrosswalk), grid as route (Reprocessing, #reprocessing: DrawingRegister), grid as route (Laboratories, #labs: BuildingLoop), docs (For consultants, #specification: SpineShelf), faq (FAQ, #faq), closing (checklist, returns) |
| [Food, beverage and industrial](https://aquemi-official.github.io/aquemi-web/#ind-process) | Demineralized water to the limit your process sets | table (Food and beverage, #food, fold 4: ScenePlates), table as router (Industrial and energy, #industrial: RiserValves), options as modules (Configurations, #generation: OptionTaps), faq (FAQ, #faq), closing (checklist, returns) |

## Company

| Page | Headline | Sections |
| --- | --- | --- |
| [About](https://aquemi-official.github.io/aquemi-web/#about) | Purified Water packages, designed and built in Ontario | spec (Company, #facts: Colophon), grid (Team, #people: SourceSkid), grid (Canada, #canada: SiteTiles), faq (FAQ, #faq), closing (checklist, returns) |
| [Buying from Aquemi](https://aquemi-official.github.io/aquemi-web/#buying) | How buying from us works | spec (Terms, #terms: ClauseTabs), table (Proposal, #proposal: JointSpine), steps (Your RFQ, #answer: BinderTabs), docs (Onboarding, #onboarding: OnboardingFan), faq (FAQ, #faq), closing (checklist, returns) |
| [Quality management](https://aquemi-official.github.io/aquemi-web/#quality) | Audit our quality system before you award | table as evidence (Processes, #processes, fold 3: RecordTrail), grid (Certification, #certification: CertSeals), table as router (Qualify us, #verify: CheckLedger), form (Request, #audit), faq (FAQ), closing (checklist, returns) |
| [Careers](https://aquemi-official.github.io/aquemi-web/#careers) | Design, build and service Purified Water packages | table as router (Roles, #roles: RoleLoop), steps (Hiring, #hiring: HirePath), form (Apply, #apply), faq (FAQ, #faq), closing (checklist, returns) |
| [Technical notes](https://aquemi-official.github.io/aquemi-web/#news) | Water questions, answered in three sentences | register (Notes, #notes: NoteSheet), table (PP or stainless, #pp-or-stainless: MacroLeaders), faq (FAQ, #faq), form (Subscribe, #subscribe), closing (checklist, returns) |
| [Privacy](https://aquemi-official.github.io/aquemi-web/#privacy) | Privacy notice | prose (What we collect, #collect), prose (Why we use it, #use), prose (This website, #website), prose (Sharing, #sharing), prose (Retention, #retention), prose (Your rights, #rights), closing. Linked from the footer's legal line and every privacy notice link (pass 13) |

## Contact

| Page | Headline | Sections |
| --- | --- | --- |
| [Request a proposal](https://aquemi-official.github.io/aquemi-web/#contact-proposal) | Tell us what you need. An engineer replies. | contact-routes (Three ways in), form (Send, #intake), table (Requests, #requests, fold 7: RequestMenu), closing (checklist, returns) |
| [Service request](https://aquemi-official.github.io/aquemi-web/#contact-service) | Service requests: faults, calibration and parts | contact-routes (Three ways in), table as router (Response times: RiserValves), form (Request, #request), faq (FAQ), closing (checklist) |
| [Locations](https://aquemi-official.github.io/aquemi-web/#contact-locations) | Where we are, how fast we reach you | contact-routes (Three ways in), table (Contacts, #locations, fold 4: SitePlates), table as router (Coverage, #coverage: CoverageMap), form (Visit, #visit), closing (checklist, returns) |

## Site sections and their components

| Site section | Component |
| --- | --- |
| page frame | Page, NavBar, Footer |
| hero | Hero: the page's Illustration with callouts to its `facts` when it has a drawing, otherwise KeyFacts; hub and company pages show a section index unless the page sets `hero_index: false`; `figure.look` draws a HeroScene instead (pass 12: module-lineup on systems, service-ring on services, site-room on first-system, use-fan on projects; round C: compliance-matrix on compliance, shop-bay on about and careers, reply-flow on contact-proposal, site-map on contact-locations: an IsoKit scene with numbered tags keyed to the hero's index or to one block's rows; compliance-matrix is an HTML ruled sheet with the package under its corner and no key; round D: `figure.art` gives a non-equipment page a hero line drawing in the Illustration mask, the audit table on cmp-quality and the schedule board on project-plan, and svc-upgrades and sys-monitoring have PP redrawings; round E: the masks are Gemini drawings at native 1024 px, the audit table with its pipe rack on cmp-quality, the three-step order, FAT and handover block on project-plan, a drafting board with the note sheet on news (`figure.art`, its first drawn hero), and PP redrawings on ind-personal-care, ind-hospital-lab, svc-service and svc-fat-sat) |
| prose | Prose inside SplitSection |
| grid | LinkGrid (rows; item `icon` → Icon in the index column, replacing the end drawing) |
| grid `as: "route"` | VisitRoute (numbered stops on one route, rows that snake on desktop, vertical on phones; last item `end: true` is the sign-off) |
| related | RelatedLinks |
| path | WaterPath |
| options | OptionList (rows; item `icon` → Icon) |
| steps | ProcessSteps (rows; item `icon` → Icon beside the number, not with hold points; item `link` → the row links to that page, plain rows only; item `hold` → stamped hold point with signature line, list drawn as a routed line with valves) |
| diagram | ProcessDiagram |
| readout | Readout |
| band | Band |
| tags | StandardsGrid (sunken band) |
| closing call to action | Closing (navy band), optional `include` checklist, optional `proof` box (explicit `cta.proof` only) |
| faq | FAQ inside SplitSection (an item may add `link`, a page id or `page#anchor`, with optional `link_label` and `intent`: one link after the answer, DR-009) |
| docs | DocList (hairline rows: index, code from `DOC_CODES` or an item's explicit `code`, name, detail; item `key` or block `key: N` emphasizes the deciding documents; block `link`, `link_label`, `intent` → one "Full index →" link under the list) |
| case | CaseStudy (an item with `art`, `outcomes` or `timeline` renders as the project record: drawing with what changed, outcome figures, order-to-release timeline). No page uses it today: the record returns on projects after the first delivered project, with its client's written approval (DR-016 rule 8); the template taken off the page is in git at dbee6fc |
| spec | SpecTable (`caption` shown as the section eyebrow; rows keep their order, `hl` rows tinted, optional row `link` with `link_label`; default words the linked block's heading, else the page's name) |
| spec as gauges | LimitGauges (limits as dials, two across when there are two; row `link`, `link_label`, `intent` → one link at the cell's foot; sys-pw, sys-pretreatment, sys-monitoring, svc-cq, ind-pharma, compliance) |
| spec as rules | LimitGauges rule variant (design rules as horizontal threshold bars; row `rule` sets the threshold; row `link`, `link_label`, `intent` → one link under the rule; sys-storage) |
| options `as: "decisions"` | OptionList decisions (framed rows, ? tag, fork mark on two-way decisions, optional `by`; item `link` → the row links to that page; ind-pharma) |
| spec as callouts | ParameterCallouts (rows with `at` on the page's drawing, the rest as SpecTable; sys-pw, sys-storage, sys-monitoring, svc-fabrication) |
| table | CompareTable (phones: records up to three value columns, tabs from four; link columns end each row; a cell is a string or `{t, link, intent}` in every table shape) |
| table `as: "plans"` | PlanTiers (plans side by side, phones stacked; "Suits" and "Price" rows head each plan; optional `recommend`; one page-CTA button per plan; a plan column `{t, intent}` gives that plan's button its own intent) |
| steps `as: "row"` | ProcessSteps row (a short sequence read across: rule on top, flow number, name, one sentence). No page uses it today: about cut its "How we work" row |
| contact-routes | ContactRoutes (the ways in as cards, each with three next steps and a response clock; `current` route marked "This page" and jumps to the form; `urgent` route on limestone with the phone set large, first on phones; in use on contact-proposal, contact-service, contact-locations) |
| register | NotesRegister (topic filter chips, featured note panel, register table date · no. · topic · title · standard; undated items show "Planned" in this base renderer, which no page uses; phones two-line rows, chips scroll). news renders its register with the NoteSheet look (round E; RevisionRegister before it), where an undated row shows the page that answers it and counts as a topic (DR-028) |
| standards-map | StandardsMap (zones of the water system on one pipe, each labelled with its standards; code chips scroll to the row that proves them; phones stacked rows with chips) |
| prose `as: "explainer"` | Explainer (one idea as a figure plus 3-4 numbered callouts; `figure` kind `levels` (bars against a dashed limit) or `art` (the page's drawing with numbered pins)) |
| form | EnquiryForm (with TextField and Button) inside SplitSection; with `steps` it renders the stepped variant; a field of kind `note` (with `when`, `label`, `link`, `action`) sends a request this form does not take to another page's form |
| block `nav` label | SectionNav (rendered by the page, not a block) |
| phone behaviour of a look (pass 12) | PhoneKit (shared, runs with motion off, only below the look's breakpoint): picker or accordion and a sticky compact figure keyed to the row on the reading line; used by ManifoldRouter, StairRouter, PidRoutes, TieInRun, JointSteps, ProjectRun, DecisionValve, BudgetBento, RuleFigures, MethodBento, CutoverSchedule and the pass 12 phone strips (each look's README, "Phones (pass 12)") |
| `[bracketed facts]` in any copy | Placeholder |

Every block opens with the standard section head (`wSecHead`: optional eyebrow, `h`, optional `intro`). Every site section has a component. A new kind of section needs a new component here first, then the site.
