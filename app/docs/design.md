# 設計書 — ワンタップ実データ診断

対象プロダクト: 新電力「ワンタップ実データ診断」新規顧客獲得ファネル（構想は [../one-pager.md](../one-pager.md)）。

本書は one-pager を実装可能な設計へ落とすもの。MVP（開発1日）を軸に、本番へ拡張する境界まで含めて定義する。

---

## 1. スコープと MVP 線引き

「何を本物で作り、何を mock で済ませ、何を設計のみに留めるか」を最初に固定する。以降の全設計はこの線引きに従う。

| 領域 | MVP | 本番（設計のみ記述） |
|---|---|---|
| web（診断 UI・5画面） | ✅ 本物 | — |
| api（HTTP・診断オーケストレーション） | ✅ 本物 | — |
| core（診断エンジン・ドメイン） | ✅ 本物 | — |
| 外部3連携（power-data / SMS / JEPX） | 🔶 mock 実装（sample 30分値 seed） | live 実装（stub のみ用意） |
| 同意レコード永続 | 🔶 ログ出力のみ | DynamoDB 永続 + 撤回削除 |
| セッション | 🔶 in-memory（TTL） | DynamoDB（TTL 属性） |
| infra（ECS/ALB/S3/CloudFront） | 📝 CDK コード化 + `cdk synth` 検証のみ | 実デプロイ |
| CI/CD | 🔶 GHA build + test | ECR push + ECS rolling deploy |

MVP のランタイムはローカル `docker-compose`（web + api の2サービス）。**外部サービスには一切接続しない**。

---

## 2. アーキテクチャ全体

### 2.1 monorepo 構成（5パッケージ）

```
app/
  packages/
    core/    ドメイン層（isomorphic・依存ゼロ）: 型 / port IF / 診断エンジン
    api/     HTTP サーバ（Hono）+ port の live 実装 + composition root
    mock/    port の mock 実装 + sample fixtures（ライブラリ）
    web/     React + Vite（SPA・5画面）
    infra/   AWS CDK（TypeScript）
  docs/
    design.md   本書
  package.json    pnpm workspaces root
  turbo.json      Turborepo（build/test のタスクグラフ）
```

- **ツール**: pnpm workspaces + Turborepo / テスト = Vitest / core build = tsup / 全パッケージ TypeScript
- **依存方向**（一方向・循環禁止）:

```
web ──import type──▶ core ◀──import── api ──import── mock
                       ▲                              │
                       └──────────port IF を実装───────┘
infra は独立（他パッケージを import しない）
```

### 2.2 MVP ランタイムトポロジ

```
[ブラウザ] web(SPA)
    │ HTTP (fetch, cookie: session)
    ▼
[api] Hono on Node
    │ composition root で ADAPTER_MODE=mock を見て mock port を注入
    ▼
[core] 診断エンジン engine(adapters, input)
    │ port IF 経由で外部データを要求
    ▼
[mock] power-data / SMS / JEPX の port 実装（fixtures から返す）
```

本番は mock を live 実装（api/adapters/live）に差し替え、ECS Fargate 上で稼働（§8）。

---

## 3. 型共有の方針

型共有は **`packages/core` を単一の真実とし、web/api が import する**。6個目の共有パッケージは作らない。

- **core は isomorphic**（ブラウザ/Node 両方で安全）。Node 専用 API（`fs`・`crypto` 等）を core に持ち込まない。これにより web が core を安全に import できる。
- **web は型のみ引く**: `import type { ... } from '@app/core'`。`import type` は実行コードを生成せず、bundler の tree-shake で core の実装は web バンドルに載らない。
- **API の request/response 型は core 型から導出**（別途 DTO を手書きしない）。
- **アダプタ IF（port）も core に置く**。実装は api（live）/ mock に置く（ports & adapters）。

```
core/src/
  domain/     ドメイン型（ConsentState / DiagnosisInput / DiagnosisResult / TariffConfig ...）
  ports/      外部連携の interface（PowerDataPort / SmsPort / JepxPort）
  engine/     診断計算（純関数）
  index.ts    公開 API（型と engine を re-export）
```

---

## 4. 外部連携アダプタ（ports & adapters）

### 4.1 port インターフェース（core/ports） — /a2a-review 対象(a)

```ts
// core/src/ports/index.ts

/** スマートメーター30分値・契約情報の取得（協会 power-data 制度経由） */
export interface PowerDataPort {
  /** 30分値を期間指定で取得。48コマ/日 × 日数。 */
  fetchIntervals(input: {
    contractId: string;
    from: string; // ISO date
    to: string;   // ISO date
  }): Promise<IntervalReading[]>;
  /** 契約マスタ（現行料金プラン推定・申込プレフィル用） */
  fetchContract(input: { contractId: string }): Promise<ContractMaster>;
}

/** SMS 認証（本人確認） */
export interface SmsPort {
  sendCode(input: { phone: string }): Promise<{ challengeId: string }>;
  verifyCode(input: { challengeId: string; code: string }): Promise<{ verified: boolean }>;
}

/** JEPX スポット価格（市場連動バックテスト用） */
export interface JepxPort {
  /** エリア・期間の30分スポット価格（円/kWh に換算前の JEPX 生値: 円/kWh*1000 相当） */
  fetchAreaPrices(input: {
    area: AreaCode;
    from: string;
    to: string;
  }): Promise<IntervalPrice[]>;
}

export interface IntervalReading { at: string; kwh: number; } // 30分ごと
export interface IntervalPrice   { at: string; jpyPerMwh: number; }
export interface ContractMaster {
  contractId: string;
  area: AreaCode;
  contractAmpere: number;      // 契約電流/契約電力
  currentPlan: CurrentPlanRef; // 現行プラン参照（従量電灯B相当等）
  holderName: string;          // 契約名義（申込プレフィル用・PII）
}
export type AreaCode = 'hokkaido'|'tohoku'|'tokyo'|'chubu'|'hokuriku'|'kansai'|'chugoku'|'shikoku'|'kyushu'|'okinawa';
```

### 4.2 同期/非同期・差し替え・エラー/リトライ

- **同期 req/res**（MVP はキューなし）。core の engine はアダプタを同期的に await する。
- **差し替え = composition root で env による port 注入**:

```ts
// api/src/composition.ts
const adapters: Adapters =
  process.env.ADAPTER_MODE === 'live'
    ? { powerData: new LivePowerData(cfg), sms: new LiveSms(cfg), jepx: new LiveJepx(cfg) }
    : { powerData: mockPowerData, sms: mockSms, jepx: mockJepx }; // from @app/mock
```

- **MVP**: 3つとも mock。live 実装は `throw new Error('TODO: live adapter')` の stub。
- **error/retry（port 契約として定義）**:
  - 本番 live: 指数バックオフ（初回200ms・最大3回・timeout 5s）、`AdapterError`（`retryable` フラグ付き）で正規化。
  - MVP mock: 成功固定。ただし **デモ用 error 注入フラグ**を持ち、「高騰月」「30分値の欠落」「SMS 検証失敗」を意図的に再現できる（fixtures のシナリオ切替）。
- **本番の非同期化は課題として記述のみ**: 実 power-data の30分値は当日速報〜月次確定でポーリング取得が要る。本番では取得ジョブ（SQS + worker）へ切り出す想定（MVP 範囲外）。

---

## 5. 診断エンジン計算仕様（core/engine）

### 5.1 入出力型 — /a2a-review 対象(a)

```ts
// core/src/domain/diagnosis.ts
export interface DiagnosisInput {
  readings: IntervalReading[];   // 実30分値（mock は sample）
  prices: IntervalPrice[];       // JEPX 30分価格（readings と時刻整合）
  currentPlan: CurrentPlanRef;   // 現行プラン（段階単価）
  tariff: TariffConfig;          // 市場連動プランの係数
}
export interface DiagnosisResult {
  months: MonthlyComparison[];   // 12ヶ月分
  totalCurrentJpy: number;
  totalMarketJpy: number;
  diffJpy: number;               // + = 市場連動が安い
}
export interface MonthlyComparison {
  month: string;                 // 'YYYY-MM'
  kwh: number;
  currentJpy: number;
  marketJpy: number;
  peakSlot?: { at: string; jpyPerKwh: number }; // その月の高騰スパイク（訴求用に隠さない）
}
export interface TariffConfig {
  alphaJpyPerKwh: number;        // 託送+小売マージン込みの固定調整
  basicJpyPerMonth: number;      // 基本料金
  renewableLevyJpyPerKwh: number;// 再エネ賦課金
}
```

### 5.2 計算式（30分粒度を維持）

高騰スパイクを潰さないため、日次や月次への丸めを**計算前に行わない**。30分コマ単位で積算する。

```
各30分コマ i について:
  marketJpy_i = kwh_i × ( jpyPerMwh_i / 1000 + alphaJpyPerKwh + renewableLevyJpyPerKwh )

月次:
  marketJpy(月) = Σ_i marketJpy_i + basicJpyPerMonth
  currentJpy(月) = 段階単価(Σ_i kwh_i) + basicJpyPerMonth   // 現行=従量電灯B相当の段階制
  peakSlot(月)   = argmax_i (jpyPerMwh_i)                    // 高騰の可視化
```

- **粒度**: 30分（48コマ/日）× 12ヶ月。
- **係数（alpha / basic / 賦課金 / 段階単価表）は `TariffConfig` で config 外出し**。MVP はサンプルで妥当な値を置き、本番で実料金に差し替える。
- **engine は純関数**（`diagnose(input: DiagnosisInput): DiagnosisResult`）。外部 I/O を持たず、テスト容易。

---

## 6. 同意フロー（core の状態機械 + api 駆動）

### 6.1 状態機械 — /a2a-review 対象(b)

```ts
// core/src/domain/consent.ts
export type ConsentState =
  | 'phone'      // 電話番号入力待ち
  | 'sms_sent'   // SMS コード送信済み・検証待ち
  | 'verified'   // 本人確認完了
  | 'consented'  // データ提供に同意（提供先/目的/期間を確認）
  | 'fetched'    // 30分値・契約情報 取得済み
  | 'diagnosed'  // 診断結果 算出済み
  | 'apply';     // 申込フォームへ（プレフィル）

/** 許可される遷移のみを定義（不正遷移を型と実行時で弾く） */
export const CONSENT_TRANSITIONS: Record<ConsentState, ConsentState[]> = {
  phone:     ['sms_sent'],
  sms_sent:  ['verified', 'phone'],   // 検証失敗は phone へ戻す
  verified:  ['consented'],
  consented: ['fetched'],
  fetched:   ['diagnosed'],
  diagnosed: ['apply'],
  apply:     [],
};
```

- 状態機械は core に置き、api が遷移を駆動（`canTransition(from, to)` で保護）。
- **同意レコード**（提供先・利用目的・期間・同意時刻）の型は core に定義。**MVP はログ出力のみ**、本番は永続（監査）。

### 6.2 セッションとデータ保持/削除

- **セッション**: opaque な session id を `httpOnly` + `Secure` + `SameSite=Lax` cookie で保持。状態は
  - MVP: api プロセス内 in-memory Map（TTL 30分で破棄）
  - 本番: DynamoDB（TTL 属性で自動失効）
- **PII 非永続（MVP）**: 30分値・契約名義・診断結果はセッション TTL でのみ生存し、**恒久ストアに書かない**。診断表示後に破棄。
- **削除（本番要件）**: 同意撤回 API → 同意レコードと取得データを削除。保持は同意した利用目的・期間に拘束。

---

## 7. API 契約（api / Hono）

セッション cookie で状態を持ち回り、各エンドポイントは `CONSENT_TRANSITIONS` を尊重する。request/response 型は core 由来。

| method | path | 遷移 | 概要 |
|---|---|---|---|
| POST | `/api/session` | → `phone` | セッション発行（cookie set） |
| POST | `/api/sms/send` | `phone` → `sms_sent` | SMS コード送信（SmsPort） |
| POST | `/api/sms/verify` | `sms_sent` → `verified` | コード検証 |
| POST | `/api/consent` | `verified` → `consented` | データ提供同意を記録 |
| POST | `/api/diagnose` | `consented` → `fetched` → `diagnosed` | power-data + JEPX 取得 → engine 実行 |
| GET | `/api/result` | （`diagnosed`） | 診断結果を返す（グラフ描画用） |
| GET | `/api/apply-prefill` | `diagnosed` → `apply` | 契約情報プレフィル値 |

エラーは `{ error: { code, message, retryable } }` に正規化。不正遷移は 409。

---

## 8. AWS 構成（infra / CDK）

### 8.1 構成図

```
[ユーザー]
   │
   ▼
CloudFront ──▶ S3（web の静的アセット）
   │
   └─(/api/*)─▶ ALB ──▶ ECS Fargate（api タスク）
                            │
                            ├─ SSM Parameter Store（協会/SMS/JEPX の cred・エンドポイント）
                            ├─ DynamoDB（session / consent_records）※本番
                            └─ CloudWatch Logs（構造化 JSON）
```

- **ECS Fargate**: api を1タスク定義でホスト。ALB がヘルスチェック（`/api/health`）。
- **S3 + CloudFront**: web の SPA を配信。`/api/*` は CloudFront から ALB へオリジンルーティング。
- **infra = CDK(TS)**: ECS/ALB/S3/CloudFront/SSM/DynamoDB をコード化。MVP は **`cdk synth` が通ることを検証**（実 deploy はしない）。

### 8.2 環境分離・secrets・CI/CD・可観測性

- **環境分離**: MVP は単一環境。本番で `dev` / `prod` を CDK の stage（context）で分離（設計に明記）。
- **secrets**: SSM Parameter Store（`SecureString`）に外部連携 cred を格納。api は実行ロールで読む。**MVP は mock ゆえ実 cred 不要**、境界（どのパラメータ名を読むか）だけ定義。
- **CI/CD（GitHub Actions）**:
  - MVP: `pnpm install` → `turbo build` → `turbo test` → `cdk synth`（配線検証）まで。
  - 本番: ECR push → ECS rolling deploy / web → S3 sync + CloudFront invalidation（設計のみ）。
- **可観測性**: api は構造化 JSON ログ（request id・consent state 遷移・診断メトリクス）を CloudWatch Logs へ。ALB/ECS の基本メトリクス。本番でアラーム（5xx 率・レイテンシ）。

---

## 9. web（React + Vite・5画面）

SPA。api を fetch で叩き、cookie セッションで状態を進める。画面と状態機械の対応:

| 画面 | 状態 | 要点 |
|---|---|---|
| ① 電話番号入力 | `phone` | 番号入力 → SMS 送信 |
| ② SMS 認証 | `sms_sent` | コード入力・検証 |
| ③ 同意提示 | `verified` | 提供先/目的/期間を明示しタップ同意 |
| ④ **診断結果** | `diagnosed` | **料金差サマリ + 12ヶ月バックテスト月次グラフ（高騰月を強調）** ←最重要 |
| ⑤ 申込プレフィル | `apply` | 取得済み契約情報で申込フォームを充填 |

モックは Artifact で先に可視化（本設計と並行）。④が訴求の核。

---

## 10. 未決事項・本番課題（MVP 範囲外）

- 実 power-data の非同期取得（ポーリング / SQS + worker）
- 協会加入・審査（ISMS 等の第三者認証、利用目的登録）
- 現行プラン段階単価の実データ化（TSO・プラン別）
- スイッチング前データ欠落・旧型計器の fallback（スクショ/CSV 簡易診断）
- 同意撤回削除フロー・監査ログの永続
- dev/prod 環境分離の実デプロイ・証明書（ACM）・ドメイン（Route53）

---

## 付録: /a2a-review にかける2点

本設計のうち codex に second opinion を求める箇所:

- **(a) core の port IF と診断 I/O 型**（§4.1・§5.1）— 境界の型が web〜core を貫けるか、isomorphic 制約を破っていないか
- **(b) 同意フロー state machine**（§6.1）— 遷移の網羅性・不正遷移の防止・規制観点の抜け
