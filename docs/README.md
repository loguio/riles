# Documentation — Projet Riles

Point d'entrée central de toute la documentation du projet **Riles** (coach sportif IA adaptatif & asynchrone).

## Structure

```text
docs/
├── README.md                              # Index central (ce fichier)
├── ROADMAP.md                             # Suivi global des phases et tâches
├── specs/
│   ├── cahier-des-charges.md              # Cahier des charges fonctionnel et technique (v1.0)
│   └── cahier-des-charges-suite.md        # Annexe stratégique : Running Clubs, garde-fous & terrain
├── architecture/
│   ├── datalake.md                        # Stratégie Data Lake (.jsonl sur Supabase Storage)
│   └── scale-readiness.md                 # Préparation à l'échelle (10 000 utilisateurs, SLO, coûts)
├── marketing/
│   ├── playbook.md                        # Playbook marketing, nom de domaine & validation pré-lancement
│   └── benchmark-concurrents.md           # Analyse concurrentielle (Kairn, Kilva.run, RestoreTrain, Kotcha...)
└── operations/
    ├── testing.md                         # Stratégie de tests
    └── orchestration.md                   # Journal d'orchestration (Phase 5B)
```

## Navigation rapide

### Pilotage

- [`ROADMAP.md`](./ROADMAP.md) — État d'avancement du MVP, Phases 1 à 6 et liens directs vers le code.

### Spécifications produit

- [`specs/cahier-des-charges.md`](./specs/cahier-des-charges.md) — Vision produit, SWOT technique, concurrence, architecture asynchrone, onboarding, modèle économique et conformité RGPD.
- [`specs/cahier-des-charges-suite.md`](./specs/cahier-des-charges-suite.md) — Running Clubs, éligibilité physiologique, guérilla marketing, simulateur web et IA de reformulation.

### Architecture & scalabilité

- [`architecture/datalake.md`](./architecture/datalake.md) — Collecte asynchrone (Flux A & B), anonymisation SHA-256, partitionnement `.jsonl` sur Supabase Storage (`training-datalake`).
- [`architecture/scale-readiness.md`](./architecture/scale-readiness.md) — Cible 10 000 utilisateurs, tests de charge k6, coûts et SLO.

### Marketing & pré-lancement

- [`marketing/playbook.md`](./marketing/playbook.md) — Nom de domaine, déploiement Netlify, analytics (Clarity / PostHog / GA4), A/B test et kit d'acquisition.
- [`marketing/benchmark-concurrents.md`](./marketing/benchmark-concurrents.md) — Positionnement face aux nouveaux acteurs du coaching running.

### Opérations & qualité

- [`operations/testing.md`](./operations/testing.md) — Stratégie de tests sur les sous-modules.
- [`operations/orchestration.md`](./operations/orchestration.md) — Journal d'orchestration Phase 5B.

## Dépôts & ressources

| Dossier | Description |
| --- | --- |
| [`../back-riles/`](../back-riles/) | Backend NestJS / Prisma / PostgreSQL ([`README.md`](../back-riles/README.md)) |
| [`../front-riles/`](../front-riles/) | Application mobile React Native / Expo Router ([`README.md`](../front-riles/README.md)) |
| [`../landing-riles/`](../landing-riles/) | Landing page & simulateur interactif statique ([`README.md`](../landing-riles/README.md)) |
| [`../maquettes/`](../maquettes/) | Maquettes visuelles de référence de l'application (PNG) |
| [`../tests/load/`](../tests/load/) | Tests de charge k6 ([`README.md`](../tests/load/README.md)) |
