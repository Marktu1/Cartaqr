# Graph Report - cartaqr  (2026-12-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 933 nodes · 2934 edges · 37 communities (24 shown, 13 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a9cca241`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Encomendas, respostas e base de dados
- API pública e segurança
- Assistente de criação (wizard)
- categories.ts
- db.ts
- Painel admin e newsletter
- Carta com magia (ecrã)
- next
- Validação, ocasiões e IA
- Experiências e formulários protegidos
- env
- Surpresas da carta
- Config TypeScript
- dependencies
- card.ts
- services
- Experiência Refinada e RSVP
- get
- updates
- package.json
- scripts
- tailwindcss
- lenis
- @anthropic-ai/sdk
- Raspadinha da data
- Auditoria
- autoprefixer@^10.6.1
- Config Next
- pdf-lib
- react-dom
- @types/node@^26.6.2
- css.d.ts
- @types/qrcode@^1.5.6
- @types/react@^19.3.0

## God Nodes (most connected - your core abstractions)
1. `run()` - 63 edges
2. `limit()` - 49 edges
3. `next` - 49 edges
4. `get()` - 45 edges
5. `getCategory()` - 43 edges
6. `handle()` - 41 edges
7. `LetterView()` - 41 edges
8. `fail()` - 38 edges
9. `all()` - 37 edges
10. `ok()` - 35 edges

## Surprising Connections (you probably didn't know these)
- `deleteSubscriber()` --calls--> `run()`  [EXTRACTED]
  src/lib/newsletter.ts → src/lib/db.ts
- `contactSchema` --calls--> `normalizePhone()`  [EXTRACTED]
  src/lib/validation.ts → src/lib/format.ts
- `count()` --calls--> `get()`  [EXTRACTED]
  src/lib/media.ts → src/lib/db.ts
- `done()` --calls--> `celebrate()`  [EXTRACTED]
  src/components/LetterView.tsx → src/components/letter/Celebration.tsx
- `trackEvent()` --calls--> `run()`  [EXTRACTED]
  src/lib/analytics.ts → src/lib/db.ts

## Import Cycles
- None detected.

## Communities (37 total, 13 thin omitted)

### Community 0 - "Encomendas, respostas e base de dados"
Cohesion: 0.06
Nodes (93): bcryptjs, main(), register(), hashPassword(), missingRequired(), Row, run(), applyDiscount() (+85 more)

### Community 1 - "API pública e segurança"
Cohesion: 0.10
Nodes (73): zod, GET(), POST(), POST(), Body, POST(), POST(), POST() (+65 more)

### Community 2 - "Assistente de criação (wizard)"
Cohesion: 0.05
Nodes (66): metadata, Sair(), UnsubscribeButton(), send(), Block(), ExperienceEditor(), experienceErrors(), Lines() (+58 more)

### Community 3 - "categories.ts"
Cohesion: 0.10
Nodes (25): AdminPreview(), metadata, CartaPage(), dynamic, metadata, Notice(), demoExperience(), DemoPage() (+17 more)

### Community 4 - "db.ts"
Cohesion: 0.07
Nodes (28): GET(), GET(), GET(), alt, contentType, size, dynamic, currentAdminId() (+20 more)

### Community 5 - "Painel admin e newsletter"
Cohesion: 0.11
Nodes (41): blockAction(), cancelAction(), completeAction(), confirmPaymentAction(), createDiscountAction(), ctx(), deleteContentsAction(), deleteDiscountAction() (+33 more)

### Community 6 - "Carta com magia (ecrã)"
Cohesion: 0.07
Nodes (36): CandleLayer(), CandleToggle(), MoodLayer(), burstFor(), BurstKind, CelebrationLayer(), P, PALETTES (+28 more)

### Community 7 - "next"
Cohesion: 0.05
Nodes (45): next, metadata, viewport, dynamic, SiteLayout(), dynamic, OcasiaoPage(), delay() (+37 more)

### Community 8 - "Validação, ocasiões e IA"
Cohesion: 0.10
Nodes (24): AIProvider, aiStatus(), AiUnavailableError, AnthropicProvider, MockProvider, provider(), runAi(), buildUserPrompt() (+16 more)

### Community 9 - "Experiências e formulários protegidos"
Cohesion: 0.23
Nodes (11): react, Capsule(), save(), fmt(), post(), Reactions(), react(), RsvpForm() (+3 more)

### Community 10 - "env"
Cohesion: 0.06
Nodes (41): name, runs-on, steps, env, name, runs-on, steps, ADMIN_EMAIL (+33 more)

### Community 11 - "Surpresas da carta"
Cohesion: 0.18
Nodes (18): celebrate(), accentBtn, Finale(), done(), FlipCards(), flip(), fmt(), GiftBox() (+10 more)

### Community 12 - "Config TypeScript"
Cohesion: 0.10
Nodes (19): compilerOptions, allowJs, baseUrl, esModuleInterop, incremental, isolatedModules, jsx, lib (+11 more)

### Community 13 - "dependencies"
Cohesion: 0.15
Nodes (13): dependencies, bcryptjs@^3.0.3, next@^16.5.3, postcss@^8.5.28, react@^19.3.0, tsx@^4.23.15, @types/bcryptjs@^2.4.6, @types/react-dom@^19.3.0 (+5 more)

### Community 14 - "card.ts"
Cohesion: 0.17
Nodes (18): GET(), Assets, buildCardPdf(), CardInput, CardSize, center(), CREAM, frame() (+10 more)

### Community 15 - "services"
Cohesion: 0.11
Nodes (17): mountPath, name, sizeGB, generateValue, key, sync, value, services (+9 more)

### Community 16 - "Experiência Refinada e RSVP"
Cohesion: 0.11
Nodes (26): AmbientPlayer(), AMBIENT_LABEL, Familia(), rot(), AMBIENT_LABEL, Heart(), Pedido(), AMBIENT_LABEL (+18 more)

### Community 17 - "get"
Cohesion: 0.05
Nodes (71): Mensagens(), NewsletterAdmin(), OrderDetail(), AdminHome(), Settings(), GET(), Contacto(), metadata (+63 more)

### Community 18 - "updates"
Cohesion: 0.17
Nodes (11): seguranca, interval, applies-to, patterns, updates, directory, groups, open-pull-requests-limit (+3 more)

### Community 19 - "package.json"
Cohesion: 0.20
Nodes (10): qrcode@^1.5.4, devDependencies, typescript@5.6, engines, node, name, private, version (+2 more)

### Community 20 - "scripts"
Cohesion: 0.25
Nodes (8): scripts, audit:security, build, dev, seed, start, test, test:e2e

### Community 21 - "tailwindcss"
Cohesion: 0.50
Nodes (3): tailwindcss@^3.4.19, tailwindcss, config

### Community 24 - "Raspadinha da data"
Cohesion: 0.53
Nodes (5): ScratchDate(), ScratchDisc(), check(), point(), scratch()

### Community 25 - "Auditoria"
Cohesion: 0.40
Nodes (3): bad, BUILD_ONLY, vulns

## Knowledge Gaps
- **13 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `next` connect `next` to `API pública e segurança`, `Assistente de criação (wizard)`, `categories.ts`, `db.ts`, `Painel admin e newsletter`, `Carta com magia (ecrã)`, `dependencies`, `card.ts`, `get`, `package.json`?**
  _High betweenness centrality (0.153) - this node is a cross-community bridge._
- **Should `Encomendas, respostas e base de dados` be split into smaller, more focused modules?**
  _Cohesion score 0.05521576622494054 - nodes in this community are weakly interconnected._
- **Why does `getCategory()` connect `Experiência Refinada e RSVP` to `Encomendas, respostas e base de dados`, `API pública e segurança`, `Assistente de criação (wizard)`, `categories.ts`, `Carta com magia (ecrã)`, `Validação, ocasiões e IA`, `get`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Should `API pública e segurança` be split into smaller, more focused modules?**
  _Cohesion score 0.09509783294761204 - nodes in this community are weakly interconnected._
- **Why does `react` connect `Experiências e formulários protegidos` to `Assistente de criação (wizard)`, `categories.ts`, `Painel admin e newsletter`, `Carta com magia (ecrã)`, `next`, `Surpresas da carta`, `dependencies`, `Experiência Refinada e RSVP`, `get`, `package.json`, `Raspadinha da data`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `Assistente de criação (wizard)` be split into smaller, more focused modules?**
  _Cohesion score 0.05443037974683544 - nodes in this community are weakly interconnected._
- **Should `categories.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09759759759759759 - nodes in this community are weakly interconnected._