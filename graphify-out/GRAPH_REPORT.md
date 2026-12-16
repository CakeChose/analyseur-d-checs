# Graph Report - analyseur d'échecs  (2026-12-16)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 403 nodes · 1057 edges · 16 communities (15 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `cbe41ab4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Classification des coups et profil
- Moteur Stockfish
- Workflow de déploiement
- Dépendances npm
- Écran du profil
- Échiquier et liste des coups
- Problèmes et exercices
- Commentaires du coach
- Calibrage de la précision
- Config TypeScript
- Ouvertures
- Import chess.com et Lichess
- Sauvegarde et restauration
- Chargement des parties
- Évaluation en direct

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
- `runAnalysis()` --calls--> `analyseGame()`  [EXTRACTED]
  src/main.ts → src/analysis.ts

## Import Cycles
- 2-file cycle: `src/main.ts -> src/openings-view.ts -> src/main.ts`
- 2-file cycle: `src/main.ts -> src/problems.ts -> src/main.ts`

## Communities (16 total, 1 thin omitted)

### Community 0 - "Classification des coups et profil"
Cohesion: 0.06
Nodes (57): analyseGame(), Classification, fastLine(), gameAccuracy(), GameAnalysis, isRecapture(), isSacrifice(), LABELS (+49 more)

### Community 1 - "Moteur Stockfish"
Cohesion: 0.21
Nodes (8): evaluatePosition(), AnalyseOptions, Engine, EngineLine, parseInfo(), evaluateNode(), goodAnswers(), winPercent()

### Community 2 - "Workflow de déploiement"
Cohesion: 0.06
Nodes (32): runs-on, steps, concurrency, cancel-in-progress, group, environment, needs, runs-on (+24 more)

### Community 3 - "Dépendances npm"
Cohesion: 0.08
Nodes (24): dependencies, chess.js@^1.4.0, @lichess-org/chessground@^10.5.0, stockfish@^19.0.1, devDependencies, typescript@^7.0.2, vite@^8.3.8, license (+16 more)

### Community 4 - "Écran du profil"
Cohesion: 0.17
Nodes (24): brilliantHtml(), brilliantsCard(), eloSeries(), eloTrend(), endingsCard(), fact(), heroCard(), mountMiniBoards() (+16 more)

### Community 5 - "Échiquier et liste des coups"
Cohesion: 0.21
Nodes (18): applyAnalysis(), jumpKeyMoment(), legalDests(), moveSpan(), onUserMove(), puzzleMove(), puzzleTarget(), recordPuzzle() (+10 more)

### Community 6 - "Problèmes et exercices"
Cohesion: 0.16
Nodes (26): profileCauses, profileMistakes, profileName, showView(), startPuzzleQueue(), exoKey(), ExoScore, exoScore() (+18 more)

### Community 7 - "Commentaires du coach"
Cohesion: 0.13
Nodes (38): formatScore(), article(), cap(), CENTER, coachText(), colorName(), defenceRemoved(), describeGain() (+30 more)

### Community 8 - "Calibrage de la précision"
Cohesion: 0.11
Nodes (15): best, CACHE, CURRENT, DEPTH, Engine, engines, gameAccuracy(), moveAccuracy() (+7 more)

### Community 9 - "Config TypeScript"
Cohesion: 0.17
Nodes (11): compilerOptions, isolatedModules, lib, module, moduleResolution, noEmit, skipLibCheck, strict (+3 more)

### Community 10 - "Ouvertures"
Cohesion: 0.11
Nodes (24): board, choosePromotion(), current, go, root, CatalogueLine, loadCatalogue(), familyIndex() (+16 more)

### Community 11 - "Import chess.com et Lichess"
Cohesion: 0.07
Nodes (36): chessComPlayerExists(), fetchChessCom(), fetchChessComStats(), fetchLichess(), OnlineGame, SpeedStats, accById, BAD (+28 more)

### Community 12 - "Sauvegarde et restauration"
Cohesion: 0.17
Nodes (17): cacheAll(), cacheDelete(), cacheGet(), cacheKeys(), cachePut(), run(), summaryAll(), summaryKey() (+9 more)

### Community 13 - "Chargement des parties"
Cohesion: 0.20
Nodes (18): gameId(), estimateElo(), finishAnalysis(), importDialog(), linkOf(), load(), openFiche(), openListGame() (+10 more)

### Community 14 - "Évaluation en direct"
Cohesion: 0.42
Nodes (10): analyseLive(), clearEngine(), isBookNode(), puzzleFree(), renderEval(), renderReview(), setEvalBar(), setShapes() (+2 more)

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `chess.js` connect `Dépendances npm` to `Classification des coups et profil`, `Commentaires du coach`, `Calibrage de la précision`, `Ouvertures`, `Import chess.com et Lichess`?**
  _High betweenness centrality (0.178) - this node is a cross-community bridge._
- **Should `Classification des coups et profil` be split into smaller, more focused modules?**
  _Cohesion score 0.06451612903225806 - nodes in this community are weakly interconnected._
- **Why does `@lichess-org/chessground` connect `Dépendances npm` to `Ouvertures`, `Import chess.com et Lichess`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **Should `Workflow de déploiement` be split into smaller, more focused modules?**
  _Cohesion score 0.0625 - nodes in this community are weakly interconnected._
- **Why does `Engine` connect `Moteur Stockfish` to `Classification des coups et profil`, `Import chess.com et Lichess`, `Sauvegarde et restauration`, `Chargement des parties`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Dépendances npm` be split into smaller, more focused modules?**
  _Cohesion score 0.07816091954022988 - nodes in this community are weakly interconnected._
- **Should `Commentaires du coach` be split into smaller, more focused modules?**
  _Cohesion score 0.13225371120107962 - nodes in this community are weakly interconnected._