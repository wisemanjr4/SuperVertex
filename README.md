# SuperVertex

**SuperVertex** は [PlazmaMC](https://github.com/PlazmaMC/PlazmaBukkit) をベースとした高性能 Minecraft 1.19.4 サーバーソフトウェアです。
低クロック・多コア CPU での大人数・重量級プラグイン環境を想定し、メインスレッドの負荷分散と GC 削減を中心とした独自最適化を積んでいます。

```
Vanilla → CraftBukkit → Spigot → Paper → Purpur → Plazma → SuperVertex
```

---

## 特徴

### Regionized Chunk Ticking (RCT)
プレイヤーが離れた位置にいる場合、それぞれのチャンク領域（リージョン）を複数スレッドで並列 tick します。

- **Union-Find** によるリージョン分割（隣接チャンクを同一リージョンにまとめることでスレッド間の競合を排除）
- **Block Safety Cache** — unsafe ブロックの判定を `instanceof × 22` → `配列アクセス × 1` に削減
- **Deferred キュー** — Bukkit イベントを発火するブロック（作物・火・葉等）はメインスレッドで安全に実行
- **Phase 1 / Phase 2 分離** — 雷・氷雪形成（Bukkit イベント含む）はメインスレッドで先行実行し、randomTick のみ並列化
- **リージョンキャッシュ** — XOR フィンガープリントでチャンクセットの変化を O(N) で検出し、プレイヤー静止中は Union-Find 再計算をスキップ
- **動的スケジューリング** — `AtomicInteger` カウンタでワーカーが空き次第次のリージョンを取得（小リージョン担当スレッドのアイドルを排除）。メインスレッドも余剰リージョンを横取りするワークスティーリングに参加
- 小リージョン・単一リージョン時は自動的にシリアル実行に切り替えてオーバーヘッドを排除

### Async Entity Tracker
エンティティ追跡パケットの生成（`sendChanges`）を専用 ForkJoinPool で並列実行します。
`updatePlayers`（AsyncCatcher 要件）はメインスレッドを維持しつつ、Netty スレッドセーフな部分のみを並列化。

### Dynamic Random Tick Speed
プレイヤーから遠いチャンクの `randomTickSpeed` を動的に削減します。
広い view-distance 環境でのメインスレッド負荷削減に有効です（デフォルト無効）。

- チャンク距離の計算結果をキャッシュ — プレイヤー静止中は全チャンク分の距離計算をスキップ
- RCT 使用時はワーカー起動前にメインスレッドが一括プリコンピュート（ワーカーはキャッシュ参照のみ）

### その他の最適化

| 最適化 | 内容 |
|---|---|
| Async Player Save | NBT・統計・進捗の内容をメインスレッドで固定し、書き込みだけを専用キューで非同期化。同じプレイヤーの保存は必ず順番に実行し、終わるまで再ログインを待たせる。停止時は全件の完了を待つ |
| Mob Spawn Throttle | スポーン抽選をチャンクごとに分散。抽選間隔が周期以上のカテゴリ（動物など）は間引かない |
| Chunk Tick Spread | チャンク tick を複数 tick に分散してラグスパイクを平滑化 |
| Skip Empty World Tick | プレイヤー不在ワールドの chunk tick を完全スキップ |
| Per-Tick Permission Cache | 同一 tick 内のパーミッション判定をキャッシュして LuckPerms 負荷を削減 |
| Entity Tracker Buffer Reuse | `processTrackQueue` の `ArrayList` を再利用バッファ化して GC 削減 |
| Entity Deep Sleep | 長時間非アクティブエンティティの `inactiveTick()` 自体を 4 tick に 1 回に削減。EAR/DAB がゴールセレクターを間引くのに対し、fire tick・移動・属性更新等のエントリコストも削減 |
| RCT Region Cache | ワールドごとに分割結果を保持し、対象チャンクが前 tick と同じなら Union-Find 再計算をスキップ |
| RCT Dynamic Scheduling | AtomicInteger カウンタによる動的リージョン割り当て + メインスレッドによるワークスティーリング |
| Dynamic Speed Cache | チャンクごとの速度計算をキャッシュ。プレイヤー位置・ゲームルール・設定のどれかが変わると作り直す |
| BE/Hopper Batch Tick | 遠方の設備は飛ばした tick 数を覚えておき、当番の tick か近づいた時にその分だけ実行。合計の処理回数は毎 tick 処理と同じ。まとめて実行する間に隣の装置やプラグインの処理は挟まらないため、厳密なタイミングが必要なら無効にする |
| Tick Phase Coordination | mob spawn・BE throttle・chunk tick・deep sleep の周期をずらし、同一 tick への集中を排除してスパイクを平滑化 |
| O(1) BE Near-Player Check | tickBlockEntities() 冒頭で近傍チャンクの `LongOpenHashSet` を構築。per-BE の O(N_players) ループを O(1) ハッシュルックアップに置換 |
| Item Entity Throttle | プレイヤーから遠いドロップアイテムの tick / inactiveTick を N tick に 1 回に削減。wall time 補正により despawn・pickupDelay はバニラ互換のまま |
| Per-Tick EntitySelector Cache | セレクタの候補一覧を種類ごとに 1 tick 再利用。タグやスコアなどの条件は毎回評価する |
| Async Tracker Teleport Fix | 乗客降車 teleport をメインスレッドへ遅延させ、非同期 tracker の AsyncCatcher 違反を解消 |
| Attribute Map CME Fix | `dirtyAttributes` を `ConcurrentHashMap.KeySet` に変更し、非同期プラグイン起因の CME を防止 |
| broadcastChanges Null Guard | RCT 環境下での non-full chunk への NPE をガード |

---

## 設定 (supervertex.yml)

```yaml
performance:
  # 非同期スレッドプールのスレッド数 (0 = CPU コア数を自動検出)
  async-thread-pool-size: 0

  # エンティティ追跡の sendChanges を並列実行するか
  async-entity-tracker: true

  # モブスポーン処理を何 tick に 1 回実行するか (1 = 毎 tick)
  # 値を大きくするとスポーン遅延が増えるが、メインスレッド負荷が減る
  mob-spawn-throttle-ticks: 1

  # チャンク tick を何 tick に分散させるか (1 = バニラ動作)
  chunk-tick-spread-factor: 1

  # Regionized Chunk Ticking を有効にするか
  # 低クロック多コア CPU + 多人数サーバーで効果的
  regionized-chunk-ticking: false

  # RCT: Union-Find をスキップしてシリアル実行する最大チャンク数
  rct-serial-threshold: 4

  # RCT: ワーカーに割り当てる最小リージョンサイズ (チャンク数)
  rct-min-region-size: 4

  # プレイヤーデータ保存を非同期化するか
  async-player-save: true

  # プレイヤー不在ワールドのチャンク tick をスキップするか
  # ネザー・エンドが空の場合に大きな効果がある
  skip-empty-world-chunk-tick: true

  # パーミッション判定結果を 1 tick キャッシュするか
  permission-cache: true

  # プレイヤーから遠いチャンクの randomTickSpeed を削減するか
  dynamic-random-tick-speed: false

  # dynamic-random-tick-speed: フルスピードを維持するプレイヤーからの半径 (チャンク数)
  dynamic-random-tick-speed-near-chunks: 5

  # dynamic-random-tick-speed: 遠方チャンクに適用する速度の最小係数 (0.0〜1.0)
  dynamic-random-tick-speed-min-factor: 0.25

  # 長時間非アクティブなエンティティの inactiveTick() 自体をスロットルするか
  # Spigot EAR / Pufferfish DAB に追加で機能し、RPG サーバーで特に効果的
  entity-deep-sleep: true

  # Deep Sleep に入るまでの連続非アクティブ tick 数 (デフォルト: 100 = 5秒)
  entity-deep-sleep-min-inactive-ticks: 100

  # Deep Sleep 中のエンティティが inactiveTick() を呼ぶ間隔 (デフォルト: 4 tick に 1 回)
  entity-deep-sleep-tick-rate: 4

  # Block Entity (furnace, brewing_stand, campfire 等) の throttle を有効にするか
  # プレイヤーから遠い BE を間引いて tick し、近くなったら通常に戻す
  block-entity-throttle: true

  # BE throttle: 通常 tick するプレイヤー周辺の半径 (チャンク数)
  block-entity-throttle-near-chunks: 4

  # BE throttle: 遠方 BE を何 tick に 1 回 tick するか
  block-entity-throttle-tick-rate: 4

  # Hopper throttle を有効にするか (block-entity-throttle と独立して設定可)
  # false にすると距離に関係なく毎 tick 処理する。/sv reload で反映される
  hopper-throttle: true

  # Hopper throttle: 通常 tick するプレイヤー周辺の半径 (チャンク数)
  hopper-throttle-near-chunks: 4

  # Hopper throttle: 遠方 hopper を何 tick に 1 回 tick するか
  hopper-throttle-tick-rate: 2

  # ドロップアイテム (ItemEntity) の throttle を有効にするか
  # プレイヤーから遠い地面アイテムの tick / inactiveTick を間引く
  # wall time 補正により despawn・pickupDelay はバニラ互換のまま
  item-entity-throttle: true

  # Item throttle: 通常 tick するプレイヤー周辺の半径 (チャンク数)
  item-entity-throttle-near-chunks: 4

  # Item throttle: 遠方アイテムを何 tick に 1 回 tick するか
  item-entity-throttle-tick-rate: 10

  # 同一 tick 内でセレクタの候補一覧を再利用するか
  # タグやスコアなどの条件は毎回評価する
  entity-selector-cache: false
```

`async-thread-pool-size` 以外は `/sv reload` で反映されます。近傍半径（`block-entity-` / `hopper-` / `item-entity-throttle-near-chunks`）の上限は 32 です。

## コマンド

権限は `supervertex.command`（または OP レベル 4）です。

| コマンド | 内容 |
|---|---|
| `/sv reload` | 設定の再読み込み。ファイルが壊れている場合は現在の設定を維持する |
| `/sv health` | 直近約 5 分の MSPT（p50・p95・p99・最大）、保存待ち、失敗件数 |
| `/sv slow [件数]` | 25 ms 以上の同期タスクと 50 ms 以上の tick を、遅い順に表示 |
| `/sv diagnostics` | 実際に使われている主な設定とスレッド数 |

---

## ビルド方法

**必要環境:** JDK 17+, Git

```bash
# 1. リポジトリをクローン
git clone https://github.com/wisemanjr4/SuperVertex.git
cd SuperVertex

# 2. パッチを適用してソースを展開
./gradlew applyPatches

# 3. JAR をビルド (Paperclip 形式)
./gradlew createReobfPaperclipJar
# 出力先: build/libs/SuperVertex-paperclip-1.19.4-R0.1-SNAPSHOT-reobf.jar
```

### パッチの開発ワークフロー

```bash
# ソースを編集後、内側の git にコミット
cd SuperVertex-Server
git add <files>
git commit -m "SuperVertex: your change description"
cd ..

# パッチファイルに変換して外側の git にコミット
./gradlew rebuildServerPatches
git add patches/
git commit -m "Add patch XXXX: your change description"
git push origin main
```

---

## パッチ一覧

| No. | 内容 |
|---|---|
| 0001 | SuperVertex へのリブランド |
| 0002 | 設定システム (supervertex.yml) の追加 |
| 0003 | Async Entity Tracker |
| 0004 | Mob Spawn Throttle |
| 0005 | Chunk Tick Spread Factor |
| 0006 | ビルド設定修正 |
| 0007 | Regionized Chunk Ticking (RCT) 基盤 |
| 0008 | Async Player Save + プラグイン互換性修正 |
| 0009 | getBukkitVersion 修正 |
| 0010 | Skip Empty World Chunk Tick |
| 0011 | Per-Tick Permission Cache |
| 0012 | `/sv` コマンド追加 |
| 0013 | RCT デッドロック修正・専用スレッドプール分離 |
| 0014 | RCT デフォルト無効化 |
| 0015 | RCT Phase 1: 天候・氷雪をメインスレッドに分離 |
| 0016 | RCT Phase 2: unsafe ブロックの Deferred キュー実装 |
| 0017 | Permission Cache の CME 修正 |
| 0018 | バージョン文字列修正 (MythicMobs 互換) |
| 0019 | AttributeMap CME 修正 (ConcurrentHashMap.KeySet) |
| 0020 | broadcastChanges NPE 修正 (non-full chunk guard) |
| 0021 | RCT: 未対応 unsafe ブロック追加・Block Safety Cache 最適化 |
| 0022 | RCT: リージョン負荷分散・per-tick アロケーション削減 |
| 0023 | Dynamic Random Tick Speed・Entity Tracker バッファ再利用・Mob Spawn Throttle 完全化 |
| 0024 | Entity Deep Sleep（長時間非アクティブエンティティの `inactiveTick()` スロットル） |
| 0025 | RCT リージョンキャッシュ（XOR フィンガープリントで Union-Find 再計算をスキップ） |
| 0026 | RCT 動的スケジューリング（AtomicInteger カウンタ + メインスレッドワークスティーリング） |
| 0027 | Dynamic Random Tick Speed キャッシュ（プレイヤー静止中の距離計算を完全スキップ） |
| 0028 | Block Entity / Hopper Throttle（遠方 BE の tick を間引き） |
| 0029 | BE/Hopper Batch Tick（N tick 分を 1 tick で処理） |
| 0030 | Tick Phase Coordination（mob spawn・BE throttle・deep sleep の周期ずらしでスパイク平滑化） |
| 0031 | tickCustomSpawners ホットフィックス（毎 tick 実行になっていたバグを修正） |
| 0032 | O(1) BE 近接プレイヤーチェック（LongOpenHashSet 事前構築でループを排除） |
| 0033 | Per-tick EntitySelector キャッシュ（dirty flag で無効化） |
| 0034 | 非同期 tracker の teleport 修正（乗客降車をメインスレッドへ遅延し AsyncCatcher 違反を解消） |
| 0035 | Item Entity Throttle（遠方ドロップアイテムの tick を間引き・wall time 補正でバニラ互換 despawn） |
| 0036 | プレイヤー保存の順序保証・専用キュー・停止時の完了待ち |
| 0037 | 非同期 tracker の失敗を対象ごとに分離し、全件の再実行を廃止 |
| 0038 | アイテムの二重間引き修正・設備の追い付き処理・当番計算の桁あふれ修正 |
| 0039 | RCT・動的速度・スポーン・セレクタ・設定再読み込みの修正、スコア参照の軽量化、`/sv health` `/sv slow` `/sv diagnostics` の追加 |

---

## アップストリーム

| プロジェクト | リポジトリ |
|---|---|
| PlazmaMC | https://github.com/PlazmaMC/PlazmaBukkit |
| Purpur | https://github.com/PurpurMC/Purpur |
| Paper | https://github.com/PaperMC/Paper |
| Pufferfish | https://github.com/pufferfish-gg/Pufferfish |
| Spigot | https://hub.spigotmc.org/stash/projects/SPIGOT |

---

## ライセンス

[LICENSE](LICENSE) を参照してください。
アップストリームプロジェクトのライセンス条項に従います。
