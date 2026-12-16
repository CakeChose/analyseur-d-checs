# Graph Report - analyseur d'échecs  (2026-12-16)

## Corpus Check
- 23 files · ~27,265 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: (none) 2, .webmanifest 1, .css 1)

## Summary
- 402 nodes · 1051 edges · 13 communities (12 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.85)
- Token cost: 167,135 input · 0 output

## Graph Freshness
- Built from commit: `3e883457`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Profil et cache
- Moteur et classification des coups
- Workflow de déploiement
- Dépendances npm
- Écran du profil
- Arbre des coups
- Problèmes et exercices
- Commentaires du coach
- Calibrage de la précision
- Config TypeScript
- Ouvertures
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
- `analyseProfile()` --calls--> `fetchChessCom()`  [EXTRACTED]
  src/profile.ts → src/import.ts
- `runAnalysis()` --calls--> `Engine`  [EXTRACTED]
  src/main.ts → src/engine.ts
- `PositionEval` --references--> `EngineLine`  [EXTRACTED]
  src/analysis.ts → src/engine.ts
- `PlayedHere` --calls--> `posKey()`  [EXTRACTED]
  src/openings-view.ts → src/profile.ts
- `runAnalysis()` --calls--> `cachePut()`  [EXTRACTED]
  src/main.ts → src/cache.ts

## Import Cycles
- 2-file cycle: `src/main.ts -> src/openings-view.ts -> src/main.ts`
- 2-file cycle: `src/main.ts -> src/problems.ts -> src/main.ts`

## Communities (13 total, 1 thin omitted)

### Community 0 - "Profil et cache"
Cohesion: 0.09
Nodes (36): Classification, cacheAll(), cacheGet(), cacheKeys(), cachePut(), run(), summaryAll(), summaryKey() (+28 more)

### Community 1 - "Moteur et classification des coups"
Cohesion: 0.11
Nodes (28): analyseGame(), evaluatePosition(), fastLine(), gameAccuracy(), GameAnalysis, isRecapture(), isSacrifice(), LABELS (+20 more)

### Community 2 - "Workflow de déploiement"
Cohesion: 0.06
Nodes (32): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+24 more)

### Community 3 - "Dépendances npm"
Cohesion: 0.08
Nodes (24): dependencies, chess.js@^1.4.0, @lichess-org/chessground@^10.5.0, stockfish@^19.0.1, devDependencies, typescript@^7.0.2, vite@^8.3.8, license (+16 more)

### Community 4 - "Écran du profil"
Cohesion: 0.20
Nodes (18): brilliantHtml(), brilliantsCard(), eloSeries(), eloTrend(), endingsCard(), fact(), heroCard(), mountMiniBoards() (+10 more)

### Community 5 - "Arbre des coups"
Cohesion: 0.33
Nodes (8): MoveReview, PositionEval, Fiche, buildTree(), findNode(), makeNode(), playMove(), TreeNode

### Community 6 - "Problèmes et exercices"
Cohesion: 0.16
Nodes (25): profileCauses, profileMistakes, profileName, recordPuzzle(), exoKey(), ExoScore, exoScore(), ExoStats (+17 more)

### Community 7 - "Commentaires du coach"
Cohesion: 0.12
Nodes (42): formatScore(), article(), cap(), CENTER, coachText(), colorName(), defenceRemoved(), describeGain() (+34 more)

### Community 8 - "Calibrage de la précision"
Cohesion: 0.11
Nodes (15): best, CACHE, CURRENT, DEPTH, Engine, engines, gameAccuracy(), moveAccuracy() (+7 more)

### Community 9 - "Config TypeScript"
Cohesion: 0.17
Nodes (11): compilerOptions, isolatedModules, lib, module, moduleResolution, noEmit, skipLibCheck, strict (+3 more)

### Community 10 - "Ouvertures"
Cohesion: 0.11
Nodes (31): board, current, go, isBookNode(), root, CatalogueLine, key(), loadCatalogue() (+23 more)

### Community 11 - "Interface principale (main.ts)"
Cohesion: 0.06
Nodes (87): gameId(), drawGraph(), MARKED, chessComPlayerExists(), fetchChessCom(), fetchChessComStats(), fetchLichess(), OnlineGame (+79 more)

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `chess.js` connect `Dépendances npm` to `Profil et cache`, `Moteur et classification des coups`, `Arbre des coups`, `Commentaires du coach`, `Calibrage de la précision`, `Ouvertures`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.178) - this node is a cross-community bridge._
- **Should `Profil et cache` be split into smaller, more focused modules?**
  _Cohesion score 0.09102564102564102 - nodes in this community are weakly interconnected._
- **Why does `@lichess-org/chessground` connect `Dépendances npm` to `Ouvertures`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **Should `Moteur et classification des coups` be split into smaller, more focused modules?**
  _Cohesion score 0.10668563300142248 - nodes in this community are weakly interconnected._
- **Why does `Engine` connect `Moteur et classification des coups` to `Profil et cache`, `Interface principale (main.ts)`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Workflow de déploiement` be split into smaller, more focused modules?**
  _Cohesion score 0.0625 - nodes in this community are weakly interconnected._
- **Should `Dépendances npm` be split into smaller, more focused modules?**
  _Cohesion score 0.07816091954022988 - nodes in this community are weakly interconnected._