# Architecture — Legend of Window Ninja

設計判断の正本。モジュール責務・データフロー・主要設計判断（物理／衝突／定数の根拠）を、コード内コメントから集約したもの。

個別の数値や挙動を変えるときは、まず該当モジュールのコメントと本書の根拠を確認し、両方を同じ変更で更新する。本書に無い設計は実装されていないものとして扱う（存在しないモジュールを前提にしない）。

## 概要

- ブラウザベースの忍者アクションゲーム。手裏剣を投げて敵を倒す。
- 影の伝説（NES, 1985）の実機計測値に基づく物理挙動の再現を目指す（`README.md`、`src/game/constants.ts`）。
- 技術スタック: TypeScript 5 / Vite 6 / PixiJS v8（描画は WebGPU 前提の PixiJS。React は使わない）/ Vitest 4（`package.json`、`CLAUDE.md`）。
- 論理解像度は固定で 800×600（`STAGE_WIDTH` / `STAGE_HEIGHT`、`src/game/constants.ts`）。
- 設定ファイルは 1 つに寄せる方針で、Vitest の設定も `vite.config.ts` に統合し、別途 `vitest.config.ts` は持たない（`vite.config.ts`）。

## モジュール責務

| ファイル                           | 責務                                                                                               | 備考                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `index.html`                       | `#game` ホストと `#loading`（プログレスバー）の静的シェル、canvas のアスペクト比固定の CSS         | 読み込み表示の更新は `src/main.ts` 側                |
| `src/main.ts`                      | PixiJS `Application` の起動、canvas のリサイズ追従、ローディング表示の進捗・除去、`App` の開始     | 詳細は「表示サイズ」参照                             |
| `src/game/App.ts`                  | SceneManager。Title ↔ Game ↔ GameOver の遷移、ticker の単一駆動、入力の `tick()` 呼び出し          | Issue #10                                            |
| `src/game/Scene.ts`                | 全シーン共通の基底（PixiJS `Container` 継承）。`exit` ハンドラと `update` / `destroyScene` の枠    |                                                      |
| `src/game/types.ts`                | `GameState` / `PlayerState` 等の純粋データ型と初期状態ファクトリ、`initWithState`                  | Issue #3                                             |
| `src/game/constants.ts`            | 影の伝説の物理定数・ステージ寸法・プレイヤー／手裏剣／敵／タッチの全定数                           | Issue #5〜#9 の数値の置き場                          |
| `src/game/input.ts`                | キーボード＋タッチ入力を `InputState` に正規化する `InputManager`                                  | Issue #9。バーチャルパッドは使わない                 |
| `src/game/physics.ts`              | プレイヤー速度の 1 フレーム分の更新（`stepPlayerPhysics`）と位置の積分（`integratePosition`）      | Issue #5。位置の確定はしない                         |
| `src/game/collision.ts`            | 自前 AABB 衝突判定（`aabbOverlaps`）と X→Y 分離解決（`resolveCollisions`）                         | Issue #6                                             |
| `src/game/terrain.ts`              | プラットフォーム矩形（`CollisionRect`）のハードコード配置と、その描画（`renderTerrain`）           | Issue #4 / #6 用の地形ソース                         |
| `src/game/shuriken.ts`             | 手裏剣のオブジェクトプール・発射レート・移動／回収・敵とのヒット収集（`ShurikenSystem`）           | Issue #7                                             |
| `src/game/enemy.ts`                | 敵のスポーンと挙動（walker / faller）、画面外回収、プレイヤーとの重なり問い合わせ（`EnemySystem`） | Issue #8。倒す／GameOver の判定自体は `GameScene` 側 |
| `src/game/scenes/TitleScene.ts`    | タイトル表示、前回スコア表示、開始入力で Game へ遷移                                               | Issue #10                                            |
| `src/game/scenes/GameScene.ts`     | 本編の統合。地形・プレイヤー・物理・衝突・手裏剣・敵・スコア・GameOver 遷移を 1 フレームに束ねる   | Issue #4〜#8 統合                                    |
| `src/game/scenes/GameOverScene.ts` | スコア表示、誤遷移防止の入力ディレイ、Title へ戻る遷移                                             | Issue #10                                            |

テストは対象モジュールと同居する（`src/game/physics.test.ts`、`src/game/collision.test.ts`、`src/game/input.test.ts`、`src/game/shuriken.test.ts`、`src/game/enemy.test.ts`）。

## データフロー

### 起動

```text
index.html (#loading / #game)
  -> src/main.ts: PixiJS Application を 800x600 で init
  -> canvas を #game に追加し、resize ハンドラを登録
  -> new App(pixiApp)            (InputManager を生成)
  -> app.startTitle()            (TitleScene を動的 import して配置)
  -> ローディング表示を除去
```

根拠: `src/main.ts`、`src/game/App.ts`。

### フレーム駆動（全シーン共通）

```text
PixiJS ticker (App のコンストラクタで 1 本だけ登録)
  -> input.tick()                                  入力の edge フラグを確定
  -> deltaMs = min(ticker.deltaMS, 33)             頭打ち (下記「フレーム時間の頭打ち」)
  -> currentScene?.update(deltaMs)
```

根拠: `src/game/App.ts`。

### 本編 1 フレーム（GameScene.update）

```text
state.elapsedMs += deltaMs
  -> backJustPressed なら Title へ exit (finalScore を渡して return)
InputState (input.ts)
  -> stepPlayerPhysics(player, input, deltaMs)     速度だけを進める (physics.ts)
  -> integratePosition(player, deltaMs)            次フレーム候補位置 nextX / nextY (physics.ts)
  -> resolveCollisions(player, nextX, nextY, rects) 確定位置 + isOnGround / hitCeiling / hitWall (collision.ts)
  -> プレイヤー位置へ反映、画面左右クランプ、落下フェイルセーフ
  -> fireJustPressed なら ShurikenSystem.tryFire()、ShurikenSystem.update()
  -> EnemySystem.update(deltaMs, { random: Math.random, rects })
  -> 手裏剣 vs 敵: collectHits() -> 敵 1 体あたり先頭 1 件だけ recycle + EnemySystem.kill() -> スコア加算
  -> プレイヤー vs 敵: EnemySystem.collidesWithPlayer() -> 当たれば GameOver へ exit
  -> Graphics へ位置・向き (facing で scale.x 反転) を反映
```

根拠: `src/game/scenes/GameScene.ts`。順序が意味を持つ箇所は、物理→積分→衝突解決の分離（`src/game/physics.ts`）と、衝突解決内部の X→Y の順序（`src/game/collision.ts`）である。

### 状態（State）

- `GameState` / `PlayerState` はシーン外でも引き回せる純粋データとして定義する。描画オブジェクトを持たない（`src/game/types.ts`）。
- 初期化は `createInitialState` / `createInitialPlayerState` に一本化し、`initWithState(state, factory)` は「既存 state があればそれを使い、無ければ factory で作る」。テストでの state 注入とシーンリスタートの初期化を同じ経路に揃えるため（`src/game/types.ts`）。
- `GameScene` はコンストラクタ引数の `initialState` を `initWithState` 経由で受ける（`src/game/scenes/GameScene.ts`）。

### シーン遷移

```text
Scene.exit({ mode, finalScore? })   (Scene.ts の exit ハンドラ)
  -> App.handleExit(param)
       mode: 'game'     -> startGame()
       mode: 'gameover' -> startGameOver(finalScore ?? 0)
       それ以外 (title)  -> startTitle(finalScore)
  -> replaceScene(): 旧シーンを stage から外して destroyScene()、新シーンに exit ハンドラを設定して追加
```

- シーンは動的 `import()` で読み込む。遷移中フラグ `isTransitioning` でガードし、動的 import 中に別遷移が走って `replaceScene` が二重に実行されることを防ぐ（`src/game/App.ts`）。
- `GameOverScene` からは直接ゲームに戻らず Title を経由する。Title が `finalScore` を受けて前回スコアを表示する（`finalScore` が定義済みかつ >0 のときだけ表示する）（`src/game/scenes/GameOverScene.ts`、`src/game/scenes/TitleScene.ts`）。
- `GameOverScene` には 400ms の入力ディレイがあり、直前の入力で即座に遷移してしまうことを防ぐ（`src/game/scenes/GameOverScene.ts`）。

## 主要設計判断

### 定数の根拠: 実機計測値の換算（constants.ts）

根拠ファイル: `src/game/constants.ts`（計測サマリの出典として同ファイル内に `freeza/tools/nes-analysis/dumps/kage/SUMMARY.txt` 由来と明記）。

- 換算ルール: 60fps 基準で `1 px/F = 60 px/sec`、`1 px/F² = 3600 px/sec²` とし、全定数を px/sec・px/sec² で表す。
- 実機計測サマリ（同ファイル冒頭）:
  - 走行 max は 2 px/F = 120 px/sec、ダッシュなし・固定。
  - 実機の加速は 1F で max 到達（瞬時加速）。
  - ジャンプ短押し（約 5F）は高さ 34〜38px／滞空 50〜54F、長押し（20F+）は高さ約 125px。
  - 頂点で 12〜13F 停滞する（マリオ3 の約 4 倍）ことが「宙浮き感」の正体。
  - 下降速度は上昇速度の 1.5 倍（重力非対称）。
  - 空中制御なし（airControl = 0）。離陸方向で軌跡が確定する。
  - 走り中に上ボタンのみ（横入力なし）なら垂直ジャンプ。
- マリオ3 物理（endroll-jumpers）の `skidAccel` / `dashAccel` / `airControl` の概念は使わない。影の伝説の計測と合わないため（`src/game/constants.ts`、`src/game/physics.ts`）。

### 物理: 3 段階重力で短／長ジャンプと頂点停滞を作る（physics.ts / constants.ts）

根拠ファイル: `src/game/physics.ts`、`src/game/constants.ts`。

- 重力を 3 つに分ける: 上昇中・押下継続中は `ASCENT_GRAVITY_HELD = 480`、上昇中・解放後（または hold 上限超過後）は `ASCENT_GRAVITY_RELEASED = 1700`、下降中は `GRAVITY = 720`。
- 下降重力 720 は HELD の 1.5 倍であり、実機の「下降は上昇の 1.5 倍」ルールをそのまま定数関係として表す。
- 短／長ジャンプの高度差は、HELD と RELEASED の切替で作る。頂点停滞は専用の処理で作らず、上昇 RELEASED と下降 GRAVITY の境目で速度が小さい時間が伸びることで自然発生させる。
- 採用値: ジャンプ初速 `-360 px/sec`（= -6 px/F）、hold とみなす上限 `maxJumpHoldMs = 600ms`（36F）。NES の 20F 切替より長めだが、初速と重力の組合せで実測の約 125px に収束する上限として選ばれている。
- 数値解析上の割り切り（同ファイルに明記され、テストでも範囲で検証される）:
  - 36F（600ms）長押し: 高さ約 128px。実機 125±10px の範囲内で合格。
  - 20F（333ms）: 高さ約 102px。
  - 1F 短押し: 高さ約 44px。実機 22〜38px の上限近傍で、近似として許容。
  - 5F 短押し: 高さ約 56px。実機 34px とは差がある。NES 側に 10F→20F の不連続があり、連続物理では完全再現が困難なため近似として許容。
- 最大落下速度 `maxFallSpeed = 400 px/sec`: 下降重力 720 で終端到達まで約 0.56s、その間の落下距離は約 113px で、ジャンプ最大高度（約 128px）より少し短い。したがって通常ジャンプでは効きにくく、長距離落下で支配的になる値として置かれている。

### 物理: 横移動と空中制御（physics.ts / constants.ts）

根拠ファイル: `src/game/physics.ts`、`src/game/constants.ts`。

- 横速度の上限は `walkMaxSpeed = 120 px/sec` 固定で、ダッシュ概念はない。
- 加速は実機の瞬時加速をそのまま再現せず、`walkAccel = 1200 px/sec²` で 100ms かけて max に到達させる。急発進感を避けるための意図的な丸めである（即時 max にする実装との選択肢のうち後者を採用、と `constants.ts` に明記）。
- 地上摩擦は `groundFriction = 0.7` を「1F（60fps）あたりの減衰率」として `Math.pow(groundFriction, dt * 60)` でフレームレート非依存に適用し、`|vx| < 1` で 0 に丸める。
- 空中では `velocity.x` を一切変えない。`airFriction = 1.0`（慣性維持）であり、これが「空中制御なし」ルールの実装である。空中の left/right 入力は無視される。
- ジャンプ開始時に横入力が無ければ `velocity.x = 0` にして垂直ジャンプとし、横入力中ならその時点の `velocity.x` を保持して斜めジャンプにする（「走り中に上ボタンのみ = 垂直ジャンプ」）。
- ジャンプ開始は `jumpJustPressed && isOnGround` のときだけ。`isOnGround` は前フレームの衝突解決結果として渡される前提であり、空中での二段ジャンプは成立しない。
- `stepPlayerPhysics` は速度だけを進め、位置反映は `integratePosition` に分ける。衝突解決をその間に挟めるようにするための分離である。
- 天井ヒット時の `velocity.y = 0` リセットは物理側ではなく衝突解決側の責務である（`src/game/physics.ts` 冒頭コメント、`src/game/collision.ts`）。

### 衝突: X→Y 分離解決と、押し戻し方向の決め方（collision.ts）

根拠ファイル: `src/game/collision.ts`。

- 自前 AABB を使う。`aabbOverlaps` は厳密な不等号（`<` / `>`）で判定するため、辺が完全に一致するだけでは重なりとみなさない（`src/game/collision.test.ts` で境界を検証）。
- 解決は X 軸を先に、Y 軸を後に分離して行う。すり抜けと壁ずりを防ぐためである。X 解決中は Y を現位置に固定し、X が確定してから Y を解く。
- プレイヤー AABB は中心座標基準で、`PLAYER.width / 2`、`PLAYER.height / 2` を引いて左上を求める。
- 押し戻し方向は「速度の符号を優先し、速度が 0 のときはめり込み深さの浅い方向」で決める。これが本モジュールで最も重要な判断である:
  - 速度の符号だけで決めると、1 つ目の矩形で `velocity.x = 0` にした後、隣接する 2 つ目の矩形では if/else のどちらにも入らず押し戻されずに残るバグになる。
  - めり込み深さ判定なら `velocity = 0` でも常に最短距離方向へ押し戻せる。
  - 実装は両者を組み合わせる: 符号が 0 でなければ進行方向基準、0 なら深さ基準。Y 軸も同じ規則で、深さ基準で上に乗れば `isOnGround`、下へ押し出せば `hitCeiling` を立てる。
- 押し戻した軸の速度は 0 にし、解決のたびに AABB の座標フィールドだけを更新して次の矩形との判定に使う。戻り値は確定位置と `isOnGround` / `hitCeiling` / `hitWall` で、接地フラグは翌フレームの物理（ジャンプ可否・横移動可否）の入力になる。

### 入力: edge トリガの確定とタッチ仕様（input.ts）

根拠ファイル: `src/game/input.ts`、`src/game/constants.ts`（`TOUCH`）。

- `InputManager` が `InputState` を保持し、`tick()` をフレーム頭で呼んで edge 系フラグ（`jumpJustPressed` / `backJustPressed` / `fireJustPressed`）を確定する。前フレーム値との比較で edge を作り、`firePending` は次フレームに 1 回だけ `fireJustPressed` として出す。
- キーボード: ←→／A・D が移動、↑／Space／W がジャンプ、Z／X／Enter が手裏剣、Esc が戻る。ジャンプ系キーは `preventDefault()` する。
- タッチはバーチャルパッド（丸い十字キー UI）を使わない（Issue #9 で禁止）。画面そのものを入力面にする:
  - 左半分長押し = 左移動、右半分長押し = 右移動。タッチ開始時点で left/right が有効になる（「半分タッチ」最優先）。
  - 両半分同時タッチ、または上スワイプ（開始位置から y が -30px 以上）= ジャンプ。
  - 短タップ（200ms 以内かつ移動量 10px 以下）= 手裏剣。ただしジャンプが発火したタッチは短タップとして扱わない（`jumpFired` で除外）。
  - しきい値は `TOUCH.tapMaxMs = 200`、`TOUCH.tapMaxMoveDist = 10`、`TOUCH.swipeUpThresholdPx = 30`。
- 複数指の扱い: 同じ side を 2 本で押して片方を離しても、残りの指がその side を維持する。ジャンプ解除も「この指が `jumpFired` を立てていて、残りの指のいずれも立てていない」ときだけ行う。
- 座標は canvas の表示矩形から論理座標へ換算する（`STAGE_WIDTH / rect.width`）。左右の判定は論理座標の半分（400）で行う。
- リスナは Pixi の `eventMode` ではなく window レベルで受ける。シーン切替時のリスナ残留を避けるためである。入力リスナの対象判定（`ev.target !== canvas`）は `onPointerDown` のみであり、canvas 上のイベントだけに反応するのはその判定による。`destroy()` で全リスナを解除する。

### 手裏剣: オブジェクトプールと貫通なし（shuriken.ts）

根拠ファイル: `src/game/shuriken.ts`、`src/game/constants.ts`（`SHURIKEN`）。

- 生成・破棄を繰り返さず、最大 `poolSize = 20` のプールを先に作り、空きスロットを再利用する。空きが無ければ発射は失敗（`false`）として扱う。
- 発射レートは `fireRateMs = 300ms`。時刻は引数で渡されるアプリ時計の累積 `elapsedMs`（モノトーン増加）で判定し、実時間 API に依存しない。
- 速度は `speed = 500 px/sec`、向きは `player.facing`。発射位置はプレイヤー中心から facing 方向へ 20px。
- 回転は `rotationPerFrame = 0.3` が 60fps 基準の値なので、`deltaMs / (1000/60)` でスケールしてフレームレート非依存にする。
- 画面外（左右に 50px の余裕を持たせた範囲）に出たら回収する。
- ヒットは `collectHits(enemyAabb)` がインデックス一覧を返すだけにとどめ、回収は呼び出し側が行う。`GameScene` 側の判断として、同一フレームで複数当たっても敵 1 体あたり先頭 1 件だけを回収する（貫通なし。「1 撃滅 = 1 手裏剣消費」の方が予期しやすいため。`src/game/scenes/GameScene.ts`）。

### 敵: 累積タイマによるスポーンと 2 種の挙動（enemy.ts）

根拠ファイル: `src/game/enemy.ts`、`src/game/constants.ts`（`ENEMY`）。

- スポーンは `setTimeout` を使わず、ticker 経由の累積 ms（`spawnTimerMs`）で `spawnIntervalMs = 2000ms` ごとに 1 体。フレーム駆動に揃えることで一時停止やフレーム頭打ちと整合させる。
- 種別は乱数で決める: `random() < 0.5` で walker、それ以外で faller。乱数は `SpawnContext.random` として注入し、テストで決定的にできるようにする（本編では `Math.random` を渡す）。
- walker: 地面上を `walkerSpeed = 60 px/sec` で歩き、足元（中心の 2px 下）に地面が無くなったら方向を反転し、1 フレーム分戻して張り出さないようにする。スポーン位置は「ステージ全幅を覆う矩形の最も上の top」を地面とみなしてその上に置く。中段プラットフォームへのスポーンは現状未対応である（`findGroundY` のコメント）。
- faller: 画面上から `fallerSpeedMin = 100`〜`fallerSpeedMax = 200 px/sec` のランダムな初速で落下し、下降重力の半分（`GRAVITY * 0.5`）で加速して上限でクランプする。プラットフォームに当たったらその場で消滅し、歩行敵には化けない（シンプルに保つ判断）。
- 画面外（下 80px／左右 80px の余裕）に出た敵は回収し、配列が 64 を超えたら dead な要素を圧縮する。
- スコア加算とプレイヤー接触時の GameOver は `EnemySystem` の責務ではなく `GameScene` 側の責務である。スコア加算は `GameScene` 側で 10 がハードコードされており、`ENEMY.scoreOnKill` 定数（= 10）とは連動していない。`EnemySystem` は `collidesWithPlayer` / `forEachAlive` / `kill` の問い合わせと操作だけを提供する。
- `stopSpawning()` は `spawnTimerMs = -Infinity` にして以降のスポーンを止める（GameOver 時）。

### 地形: ハードコード配置（terrain.ts）

根拠ファイル: `src/game/terrain.ts`。

- 地形は矩形のハードコード配置である。endroll-jumpers の `detectTerrain`（Canvas 輪郭・輝度認識）は使わない。このゲームには不要なため。
- 構成は地面（y=560 から 40px）と段状の足場で、旧 Phaser 版（MainScene）の構成（地面 y=560、歩ける足場）を踏襲する。
- 衝突用矩形と描画は同じ `CollisionRect[]` を源泉とし、`renderTerrain` が `PIXI.Graphics` で描く。色は矩形ごとの任意指定で、未指定なら茶色にフォールバックする。

### フレーム時間の頭打ち（App.ts）

根拠ファイル: `src/game/App.ts`。

- ticker の `deltaMS` は 33ms（30fps 相当）で頭打ちにする。タブが非アクティブから戻ったときに `deltaMS` が数百〜数千 ms になり、一発で画面外まで飛ぶ／すり抜ける問題を防ぐため。

### 表示サイズ: renderer.resize と stage.scale（main.ts）

根拠ファイル: `src/main.ts`、`README.md`、`index.html`。

- canvas は CSS で拡大しない。`renderer.resize()` で実 canvas サイズを viewport に収まるサイズへ合わせ、`stage.scale` を `displayW / STAGE_WIDTH` に設定して論理座標 800×600 を保つ。
- 表示サイズはアスペクト比（4:3）を維持して決める: ウィンドウが横長なら高さ基準、縦長なら幅基準。
- `antialias: false`、`autoDensity: true`、解像度は `devicePixelRatio` の上限 2 で PixiJS を初期化する。
- `index.html` 側の CSS でも canvas に `aspect-ratio: 4 / 3` と幅・高さの `min()` を指定し、縦横独立に縮められて歪まないようにしている。

### GameScene の安全策（GameScene.ts）

根拠ファイル: `src/game/scenes/GameScene.ts`。

- 左右の画面外は地形衝突とは別にクランプし、端で `velocity.x = 0` にする。
- `STAGE_HEIGHT + 100` より下に落ちたらスポーン位置へ戻す落下フェイルセーフがある（通常は地面で止まるため保険）。
- Esc（`backJustPressed`）で Title へ戻り、その際のスコアを `finalScore` として渡す。

## 採用しなかったもの

| 採用しなかったもの                                  | 理由                                                                | 根拠                                           |
| --------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------- |
| マリオ3 の `skidAccel` / `dashAccel` / `airControl` | 影の伝説の実機計測（固定速・空中制御なし）と合わない                | `src/game/constants.ts`、`src/game/physics.ts` |
| 実機どおりの瞬時加速                                | 急発進感が出るため、1200 px/sec² で 100ms かけて到達させる方を採用  | `src/game/constants.ts`                        |
| バーチャルパッド（丸い十字キー UI）                 | Issue #9 で禁止。画面半分タッチ等で代替する                         | `src/game/input.ts`、`CLAUDE.md`               |
| `detectTerrain`（画像認識による地形検出）           | このゲームには不要。矩形のハードコードで足りる                      | `src/game/terrain.ts`                          |
| React                                               | 描画とゲームループは PixiJS に寄せ、UI フレームワークを持ち込まない | `CLAUDE.md`                                    |
| 頂点停滞の専用処理                                  | 重力分岐の境目で自然発生させる設計で足りる                          | `src/game/constants.ts`                        |
| faller の着地後の歩行敵化                           | シンプルに保つため、床到達で消滅させる                              | `src/game/enemy.ts`                            |
| 手裏剣の貫通                                        | 「1 撃滅 = 1 手裏剣消費」の方が予期しやすい                         | `src/game/scenes/GameScene.ts`                 |
| `vitest.config.ts` の分離                           | 設定ファイルを 1 つに寄せる方針                                     | `vite.config.ts`                               |

## 関連ドキュメント

- `README.md` — 操作方法・セットアップ・スクリプト一覧
- `CLAUDE.md` — 開発者向けの要約（プロジェクト構造・物理ルール・運用）
- 本書 — 設計判断とその根拠の正本
