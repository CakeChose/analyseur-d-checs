# Graph Report - analyseur d'échecs  (2026-12-16)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 404 nodes · 1058 edges · 12 communities (11 shown, 1 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `fe7537e5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Profil, sauvegarde et restauration
- Moteur et classification des coups
- Workflow de déploiement
- Dépendances npm
- Parties et arbre des coups
- Problèmes et exercices
- Commentaires du coach
- Calibrage de la précision
- Config TypeScript
- Écran du profil et ouvertures
- Interface principale (main.ts)

## God Nodes (most connected - your core abstractions)
1. `$` - 40 edges
2. `load()` - 25 edges
3. `show()` - 23 edges
4. `explainMove()` - 23 edges
5. `esc()` - 19 edges
6. `coachText()` - 18 edges
7. `renderProfile()` - 16 edges
8. `describeMove()` - 15 edges
9. `openingName()` - 14 edges
10. `runAnalysis()` - 14 edges

## Surprising Connections (you probably didn't know these)
- `runAnalysis()` --calls--> `Engine`  [EXTRACTED]
  src/main.ts → src/engine.ts
- `analyseProfile()` --calls--> `Engine`  [EXTRACTED]
  src/profile.ts → src/engine.ts
- `PositionEval` --references--> `EngineLine`  [EXTRACTED]
  src/analysis.ts → src/engine.ts
- `PlayedHere` --calls--> `posKey()`  [EXTRACTED]
  src/openings-view.ts → src/profile.ts
- `runAnalysis()` --calls--> `cachePut()`  [EXTRACTED]
  src/main.ts → src/cache.ts

## Import Cycles
- 2-file cycle: `src/main.ts -> src/openings-view.ts -> src/main.ts`
- 2-file cycle: `src/main.ts -> src/problems.ts -> src/main.ts`

## Communities (12 total, 1 thin omitted)

### Community 0 - "Profil, sauvegarde et restauration"
Cohesion: 0.08
Nodes (39): Classification, GameAnalysis, THRESHOLDS, cacheAll(), cacheDelete(), cacheGet(), cacheKeys(), cachePut() (+31 more)

### Community 1 - "Moteur et classification des coups"
Cohesion: 0.11
Nodes (28): analyseGame(), evaluatePosition(), fastLine(), gameAccuracy(), isRecapture(), isSacrifice(), LABELS, markBook() (+20 more)

### Community 2 - "Workflow de déploiement"
Cohesion: 0.06
Nodes (32): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+24 more)

### Community 3 - "Dépendances npm"
Cohesion: 0.08
Nodes (24): dependencies, chess.js@^1.4.0, @lichess-org/chessground@^10.5.0, stockfish@^19.0.1, devDependencies, typescript@^7.0.2, vite@^8.3.8, license (+16 more)

### Community 5 - "Parties et arbre des coups"
Cohesion: 0.23
Nodes (11): MoveReview, PositionEval, Game, parseClock(), parsePgn(), Fiche, buildTree(), findNode() (+3 more)

### Community 6 - "Problèmes et exercices"
Cohesion: 0.16
Nodes (26): profileCauses, profileMistakes, profileName, showView(), startPuzzleQueue(), exoKey(), ExoScore, exoScore() (+18 more)

### Community 7 - "Commentaires du coach"
Cohesion: 0.12
Nodes (41): formatScore(), article(), cap(), CENTER, coachText(), colorName(), defenceRemoved(), describeGain() (+33 more)

### Community 8 - "Calibrage de la précision"
Cohesion: 0.10
Nodes (15): best, CACHE, CURRENT, DEPTH, Engine, engines, gameAccuracy(), moveAccuracy() (+7 more)

### Community 9 - "Config TypeScript"
Cohesion: 0.17
Nodes (11): compilerOptions, isolatedModules, lib, module, moduleResolution, noEmit, skipLibCheck, strict (+3 more)

### Community 10 - "Écran du profil et ouvertures"
Cohesion: 0.08
Nodes (46): board, brilliantHtml(), brilliantsCard(), current, eloSeries(), eloTrend(), endingsCard(), fact() (+38 more)

### Community 11 - "Interface principale (main.ts)"
Cohesion: 0.06
Nodes (86): gameId(), drawGraph(), MARKED, chessComPlayerExists(), fetchChessCom(), fetchChessComStats(), fetchLichess(), OnlineGame (+78 more)

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `chess.js` connect `Dépendances npm` to `Profil, sauvegarde et restauration`, `Moteur et classification des coups`, `Parties et arbre des coups`, `Commentaires du coach`, `Calibrage de la précision`, `Écran du profil et ouvertures`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.178) - this node is a cross-community bridge._
- **Should `Profil, sauvegarde et restauration` be split into smaller, more focused modules?**
  _Cohesion score 0.08084163898117387 - nodes in this community are weakly interconnected._
- **Why does `@lichess-org/chessground` connect `Dépendances npm` to `Écran du profil et ouvertures`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **Should `Moteur et classification des coups` be split into smaller, more focused modules?**
  _Cohesion score 0.11411411411411411 - nodes in this community are weakly interconnected._
- **Why does `Engine` connect `Moteur et classification des coups` to `Profil, sauvegarde et restauration`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Workflow de déploiement` be split into smaller, more focused modules?**
  _Cohesion score 0.0625 - nodes in this community are weakly interconnected._
- **Should `Dépendances npm` be split into smaller, more focused modules?**
  _Cohesion score 0.08465608465608465 - nodes in this community are weakly interconnected._