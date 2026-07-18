# Plano: Evoluir `traffic_simulator_3d` para o jogo "Engenheiro de Tráfego"

## Contexto

O usuário tem um simulador de tráfego 3D em Godot 4.4 (`/home/user/Modelagem/traffic_simulator_3d`) — 1 intersecção fixa, carros com IA IDM + 4 personalidades, semáforos, spawn com rush hour e analytics. É simulação pura que roda sozinha; ele quer transformá-la num **jogo single-player para ele mesmo jogar**, com:
- **Núcleo**: mecânica de "engenheiro de tráfego" (controlar/configurar semáforos para cumprir metas);
- **Progressão de verdade**: fases, objetivos, estrelas, dinheiro, menu, save/load;
- **Mapa maior**: de 1 intersecção para múltiplas (rede de vias data-driven);
- **Pilares de gameplay de naturezas diferentes** (pedido explícito): incidentes dinâmicos (reação), economia/upgrades e expansão urbana (construção), e arquitetura aberta para um futuro modo "assumir o volante" (não implementar agora).

Decisões já tomadas com o usuário: evoluir direto no `traffic_simulator_3d` (não criar projeto novo); primeira meta = versão com progressão + mapa maior.

## Conceito consolidado

O jogador é o engenheiro de trânsito da prefeitura. Cada fase entrega uma malha viária, demanda com horários de pico e metas (espera média, throughput, evitar gridlock). Ele ajusta ciclos/offsets dos semáforos ("onda verde"), reage a incidentes (acidente bloqueando faixa, viatura de emergência, obra) e investe orçamento em upgrades (faixa extra, semáforo com sensor, rotatória). Estrelas → dinheiro → expansão da cidade (novos quarteirões geram mais demanda) — loop city-builder leve sobre o motor IDM existente.

**Loop de uma fase**: Briefing (pausado) → Planejamento (tempos/upgrades) → Execução em tempo real (1x–5x, rush + incidentes + overrides) → Avaliação (métricas → score → 0–3 estrelas → $) → meta-loop (upgrades/expansão/desbloqueio).

## Bugs confirmados no código atual (corrigir na Fase 0)

Verificados por leitura direta:
1. **Registro duplicado de carros**: `Car._ready()` (`scripts/Car.gd:102`) E `SpawnSystem.set_car_spawn_position()` (`scripts/SpawnSystem.gd:442`) chamam `register_car` → contadores ~2x inflados e vazamento de referências (unregister só remove 1).
2. **`average_wait_time` nunca calculado**: só inicializado (`TrafficManager.gd:40`) e lido (`:205`); nenhuma atribuição em todo o código. É a métrica central do jogo — precisa existir.
3. **Ciclo por relógio de parede**: `Time.get_unix_time_from_system()` em `TrafficManager.gd:46,63,213,306` — ignora pausa e `Engine.time_scale`; qualquer slider de velocidade dessincroniza semáforos vs. carros.
4. **Ciclo interno concorrente no `TrafficLight.gd`** (`CYCLE_DURATION=37.0`, `:19,128`) competindo com `set_light_state()` externo do TrafficManager.
5. `set_light_state()` reescreve materiais/luzes todo frame; `stats_updated` emitido a 60 Hz.
6. Conflito tecla Espaço: `Analytics` alterna visibilidade com `ui_accept` e Espaço também pausa.
7. Código morto: `UI.gd` (estrutura NÃO bate com `UI.tscn`) e `TextureGenerator.gd` — deletar. **`UI.tscn` + `UIController.gd` batem entre si** (TopPanel/StatsPanel/ControlPanel/SpeedSlider) e viram a base do HUD.

## Fases de implementação (cada uma termina jogável)

Novos diretórios sob `traffic_simulator_3d/`: `scripts/game/`, `scripts/network/`, `scenes/ui/`, `resources/levels/`, `resources/networks/`.

### Fase 0 — Saneamento
Corrigir os 7 itens acima:
- `TrafficLight.gd`: remover `_physics_process`/ciclo interno/consts; nó vira "burro" (geometria + `set_light_state()` com guard `if novo == atual: return`).
- `TrafficManager.gd`: ciclo por acumulador de `delta`; remover `register_car` do SpawnSystem (fica só o do `Car._ready()`); `is_instance_valid` nos loops; `stats_updated` a 4 Hz.
- `Car.gd`: acumular `total_wait_time += delta` quando esperando; reportar ao TrafficManager no `destroy()` → média móvel dos últimos N carros.
- `Analytics.gd`: toggle só com H (ação própria no `project.godot`); remover gráfico de throughput morto (`_draw` em nó errado).
- Deletar `scripts/UI.gd` e `scripts/TextureGenerator.gd`.
**Resultado**: mesma simulação, métricas confiáveis, pausa/velocidade consistentes.

### Fase 1 — Primeiro loop de JOGO (no mapa atual, antes do refactor grande)
- `scripts/game/GameState.gd` (autoload): dinheiro, estrelas, fases desbloqueadas, save/load.
- `scripts/game/LevelData.gd` + `ObjectiveData.gd` (Resources) + 3 níveis `.tres` em `resources/levels/` (variam demanda/duração ~3min/metas; `SPAWN_CONFIG` vira parâmetro do nível).
- `scripts/game/LevelManager.gd`: FSM BRIEFING→RUNNING→RESULT; avalia objetivos via `TrafficManager.get_current_stats()`; calcula estrelas; grava no GameState.
- Controle do jogador em `TrafficManager.gd`: `CYCLE_TIMES` deixa de ser const → `set_green_times(main, cross)` (clamp 5–60s) e `force_green(road)` (override com amarelo + all-red de segurança).
- HUD: `UI.tscn`→`scenes/ui/HUD.tscn` com `UIController.gd`→`HUD.gd` anexado; adicionar sliders de verde, botões de override, objetivos ao vivo, timer. Padronizar pausa via `Engine.time_scale` (ciclo agora é por delta).
- Fluxo de cenas: `MainMenu.tscn`, `LevelSelect.tscn` (grid com estrelas), `ResultScreen.tscn`; `Main.tscn`→`Game.tscn`; `run/main_scene` → menu. Usar assets Kenney de `assets/ui/` (botões, fontes, sons).
- `Analytics.gd` vira overlay de debug (H).
**Resultado**: jogo completo mínimo — menu, 3 fases com metas, estrelas, save.

### Fase 2 — Motor de rede data-driven (o refactor estrutural)
Substituir coordenadas mágicas (ruas ±40 em `Main.gd`, stop lines -7/+7 em `Car.gd`, spawns ±35 em `SpawnSystem.gd`) por um grafo em Resources (`.tres` — editável no Inspector):
- `scripts/network/RoadNetworkData.gd` (nodes, segments, spawn_profiles, zones), `NetNodeData.gd` (TERMINAL/SIGNALIZED/PRIORITY/ROUNDABOUT + phases), `SignalPhaseData.gd`, `RoadSegmentData.gd` (faixas por sentido), `SpawnProfileData.gd` (taxa base, rush Curve, pesos de destino).
- `RoadNetworkBuilder.gd`: constrói a geometria **movendo de `Main.gd`** `create_road_segment()`, calçadas, `create_lane_markings()`, `create_real_zebra_crossing()`, semáforos/labels e (Fase 5) `create_detailed_building()`/`create_building_grid()`. `Main.gd` encolhe para orquestrador (~100 linhas).
- `IntersectionController.gd`: um por nó sinalizado (TrafficManager por-intersecção): fases por acumulador de delta, `get_state(approach)`, `set_green_time()`, `force_override()`; possui os TrafficLight visuais.
- `TrafficNetwork.gd` (registry): lane_key → **Array de carros ordenado por progresso** (líder O(1), substitui varredura O(n) do grupo `cars`); node_id → controller; bloqueadores de incidentes.
- `RoutePlanner.gd`: BFS entre terminais no load; rota → polyline de waypoints por faixa + stop-markers (borda da intersecção − faixa de pedestres − 2m, generalizando -7/+7).
- Refactor `Car.gd` **mantendo o cérebro** (IDM, personalidades, FSM, cache 0.2s, updates escalonados — operam sobre distâncias escalares): muda a fonte — `route_points`/`route_dist`/`stop_markers`/`current_lane_key`; `get_car_ahead()` → `TrafficNetwork.get_leader()`; distâncias → aritmética sobre stop_markers; FSM reseta por intersecção; enum `Direction` morre. **Gancho futuro**: extrair decisão de aceleração para sub-nó `AiDriver.gd` (um futuro `PlayerDriver.gd` habilita o modo volante sem tocar no resto).
- `SpawnSystem.gd`: spawns vêm dos `spawn_profiles`; mantém taxa/rush/min-distance/escolha de faixa/cap de fila, parametrizados por faixa via TrafficNetwork.
- `TrafficManager.gd` → `TrafficDirector.gd`: agrega analytics globais, delega aos IntersectionControllers, **mantém a mesma API de stats** (HUD/LevelManager não quebram).
- `resources/networks/single_cross.tres` replica o mapa atual; **paridade obrigatória** (checklist abaixo) antes de mapas novos.
**Resultado**: idêntico à Fase 1 por fora, motor novo por baixo.

### Fase 3 — Mapas maiores + onda verde
- Networks novos: `corridor_2.tres` (2 semáforos), `grid_2x2.tres`; chão/limites parametrizados no builder; conversões nas intersecções.
- **Offset de ciclo por intersecção** exposto → mecânica de onda verde.
- Seleção de intersecção: `Area3D` clicável → `IntersectionPanel.tscn` (sliders por fase + offset + override); clique-para-focar na câmera orbital.
- 4–6 níveis novos.

### Fase 4 — Incidentes dinâmicos
- `scripts/game/IncidentSystem.gd` + `IncidentData.gd` (tipo, gatilho tempo/aleatório, duração, lane).
- **Acidente**: bloqueador = pseudo-veículo estático na lista ordenada da lane → IDM freia atrás naturalmente (zero IA nova); visual cones + .glb tortos; "despachar guincho" custa $ e tempo.
- **Emergência**: `Car` com flag `is_emergency` (modelo `police.glb` já existente, sirene AudioStreamPlayer3D), rota destacada; jogador abre corredor com overrides; bônus/penalidade.
- **Obra**: bloqueador agendado no LevelData (avisado no briefing).
- HUD: fila de alertas com ações.

### Fase 5 — Economia e expansão urbana
- `scripts/game/EconomyManager.gd`: $ global + orçamento por fase; renda por veículo concluído; custos (guincho, override em excesso).
- Upgrades por intersecção/segmento (loja no IntersectionPanel): faixa extra (rebuild do segmento), semáforo atuado (estende verde se há fila, até teto), rotatória (nó vira prioridade: entra se raio livre).
- Expansão: `ZoneData` — comprar quarteirão → reativa prédios (**reuso de `create_detailed_building()`/`create_building_grid()`/`is_safe_building_position()` de `Main.gd`**, com janelas otimizadas) → `demand_bonus` nos terminais ligados. Modo sandbox "Minha Cidade" persistente.

### Fase 6 — Polimento
Sons Kenney, tutorial na fase 1 (tooltips), balanceamento com os próprios analytics, settings, confirmação do gancho `AiDriver` documentado.

## Progressão e save

- `LevelData`: id, nome, briefing, network, duration_sec, spawn_overrides, max_active_cars (~120), objectives, star_thresholds (Vector3i), budget, allowed_upgrades, incidents, money_reward.
- `ObjectiveData`: metric ("avg_wait", "throughput_total", "max_queue", "gridlock_secs", "emergency_time"), comparator, target, weight, mandatory. Score = 100 × média ponderada; mandatory falho = derrota.
- 1 estrela desbloqueia a próxima fase; total de estrelas destrava distritos; melhor resultado prevalece.
- Save: `ConfigFile` em `user://savegame.cfg` — seções `[meta]` (version), `[progress]` (money, stars, unlocked), `[city]` (zonas, upgrades), `[settings]`. Carrega no boot; salva ao fim de fase e em compras.

## Riscos e performance (manter 60 FPS)

Preservar o que já funciona: GL Compatibility, sem sombras, sem física de colisão, updates escalonados (25%/frame).
1. Lista ordenada por faixa (Fase 2) mata o gargalo O(n²) de busca de líder — a otimização estrutural mais importante.
2. `max_active_cars` por nível (começar 120, medir); cap de fila por faixa (10) já existe.
3. OmniLights dos semáforos (3 por poste) pesam em GL Compatibility com N intersecções: padrão = só emissão no material; OmniLight apenas a <40m da câmera (check 0.5s) ou remover.
4. Janelas de prédios como textura emissiva ou `MultiMeshInstance3D` ANTES de reativar em escala (hoje são dezenas de MeshInstance3D por prédio).
5. Maior risco do projeto = regressão no refactor do `Car.gd` → paridade obrigatória no `single_cross.tres` antes de qualquer mapa novo; API de stats estável.
6. `Engine.time_scale` 5x + física escalonada pode furar stop-line: testar; se furar, limitar a 3x ou clampar delta por passo.

## Verificação (na máquina do usuário; aqui só roda headless)

Smoke test por CLI: `godot --headless --path traffic_simulator_3d --quit` (acusa erros de parse).

- **Fase 0**: 5 min sem flicker de semáforo; "Ativos" bate com contagem visual (antes ~2x); "Esp. Média" > 0 com fila; Espaço pausa sem esconder painel (H alterna); pausar 30s e despausar → ciclo retoma do mesmo ponto; Output limpo.
- **Fase 1**: fluxo menu→fase→resultado→estrelas no LevelSelect; verde da secundária 5s → fila do sul cresce e espera sobe (métricas reagem ao controle); override respeita amarelo+all-red; fechar/reabrir → progresso persiste (`user://savegame.cfg`); derrota trava a fase seguinte; 0.5x–5x sem dessincronizar.
- **Fase 2 (paridade)**: no `single_cross.tres`, 3 min comparados à Fase 1 — spawns nos 3 pontos, stop ~2m antes da zebra, nenhum carro parado DENTRO da intersecção, filas formam/escoam, throughput/espera ±15%, FPS igual ou melhor, curvas suaves sem teleporte.
- **Fase 3**: clique abre painel da intersecção certa; onda verde configurada → carro (modo Follow) pega 2 verdes seguidos; grade 2x2 5 min sem gridlock permanente, FPS ≥ 55.
- **Fase 4**: carros freiam atrás dos cones sem atravessar; guincho limpa e fila escoa; emergência dá bônus/penalidade; obra aparece no minuto certo.
- **Fase 5**: faixa extra usada por carros novos; sensor estende verde com fila; rotatória flui sem travar; quarteirão comprado spawna prédios fora das ruas e sobe demanda; FPS ≥ 55 com cidade cheia; save da cidade persiste.

## Arquivos críticos

- `traffic_simulator_3d/scripts/Car.gd` — coração da simulação; refactor de rotas (Fase 2) + gancho AiDriver
- `traffic_simulator_3d/scripts/TrafficManager.gd` — controle do jogador (Fase 1); vira TrafficDirector (Fase 2); fonte das métricas de score
- `traffic_simulator_3d/scripts/Main.gd` — doador da geometria procedural para o RoadNetworkBuilder
- `traffic_simulator_3d/scripts/SpawnSystem.gd` — spawn data-driven por perfil/rota
- `traffic_simulator_3d/scenes/UI.tscn` + `scripts/UIController.gd` — base real do HUD
- `traffic_simulator_3d/scripts/TrafficLight.gd`, `Analytics.gd` — correções Fase 0
