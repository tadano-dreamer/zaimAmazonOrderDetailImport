# Amazon → Zaim インポートCSV 変換

Amazon の注文履歴 ZIP から、特定のクレジットカードで購入した注文だけを抽出し、
Zaim インポート用 CSV(`日付,カテゴリ,カテゴリの内訳,メモ,お店,支払元,入金先,品目,支出金額`)を生成する。
列の並びは **Zaim の取込設定画面と同じ順番**にしてあるので、設定は上から順に 1〜9 を選ぶだけ。

**Web アプリ実装済み**(`web/` ― クライアント完結・サーバ不要)。
スマホ(iPhone 等)のブラウザで ZIP を投入すると、その場で Zaim 取込用 CSV を生成できる。

**公開URL(GitHub Pages)**: https://tadano-dreamer.github.io/zaimAmazonOrderDetailImport/
(`main` への push で `.github/workflows/deploy-pages.yml` がテスト通過後に自動デプロイ)
PC 用 CLI(`scripts/amazon_to_zaim.py`)は参照実装(oracle)として維持。
設計・実装手順は `docs/` 参照。

## Web アプリの使い方

1. `web/index.html` をブラウザで開く(ローカルなら `python -m http.server -d web` → `http://localhost:8000`)
2. Amazon「データをリクエスト」で入手した `Your Orders.zip` をそのまま選択
3. **カードを選ぶ(複数選択可・利用期間付きで自動検出)**
   - カードを更新・再発行すると下4桁が変わる。家計簿上は同じ口座なので**旧番号と新番号を両方選ぶ**。
   - 切替を検出すると画面が警告し、ワンタップで後継カードを追加できる。
4. **出力する期間を選ぶ**。プルダウンで「全期間 / 各月」を選ぶと開始日・終了日が自動で入り、
   日付を直接変えれば **1日単位**で切り出せる(取り込み済みの翌日から、など)。
5. **カテゴリの内訳(取り込み先)を選ぶ** ― `ゆうすけAmazon` / `ともかAmazon` の2択。
   **支払元も一緒に切り替わる**(ゆうすけAmazon → `ゆうEPOS` / ともかAmazon → `ともEPOS`)。
   選んだ内訳は出力ファイル名にも入るので、どちらに取り込んだか後から分かる。
   - **支払元は3択**(`ゆうEPOS` / `ともEPOS` / `PayPayカード`)。内訳を選ぶと対応する EPOS に切り替わり、
     `PayPayカード`(個人アカウント用)で払った分だけ選び直す。選んでいる間は内訳を変えても動かない。
6. ギフト券併用の警告が出たら、カード明細の**実請求額を入力して補正**する
   (ギフト券の充当額は注文履歴に含まれないため、そのままだと総額で出る)
7. プレビューで**取り込みたくない行のチェックを外す**(別アカウントの購入や、
   Zaim 側に既にある記録など)。チェックを外した行は CSV に含まれない。
8. 「CSVをダウンロード」(iPhone は共有シート経由の保存も可)
9. 画面の **STEP 4「Zaimに取り込む」** に出る設定どおりに Zaim 側を設定して取り込む
   (列の並びを Zaim の設定画面と揃えてあるので、上から順に 1〜9 を選ぶだけ)

処理はすべてブラウザ内で完結し、注文データ・氏名・住所は外部送信されない。

### テスト

```bash
node --test web/js/core.test.js        # 単体テスト(102件)
REAL_CARD=<下4桁> node scripts/verify_equivalence.js  # 実データ vs ゴールデンCSV(要 data/。実際の番号は環境変数で渡す)
node scripts/verify_dummy.js           # ダミーデータ vs Python参照実装
node scripts/verify_parity_fuzz.js     # JS↔Python 同値性(ランダム生成データ・要python)
cd tests && npm install && npx playwright install chromium webkit
node tests/e2e.cjs                     # E2E(iPhone WebKit + Chromium エミュレーション。REAL_CARD を渡すと実データの場面も流す)
```

ダミーデータ(PIIなし・本番と同一構造)は `node scripts/make_dummy_data.js` で再生成できる。

## フォルダ構成

```
.
├── README.md                # このファイル
├── .gitignore               # data/(PII)をコミット対象外にする
├── docs/                    # 設計・実装手順
│   ├── PLAN.md              #   設計・確定事項(まず読む)
│   ├── IMPLEMENTATION.md    #   実装手順書(データ契約・アルゴリズム・検証値)
│   └── screenshots/         #   iPhoneエミュレーションでの動作スクリーンショット(ダミーデータ)
├── scripts/
│   ├── amazon_to_zaim.py    #   参照実装(oracle): Amazon履歴 → Zaim CSV 変換 CLI
│   ├── verify_equivalence.js#   JS出力と実データゴールデンCSVの等価性検証
│   ├── make_dummy_data.js   #   PIIなしダミー Your Orders.zip 生成
│   ├── make_zaim_probe.js   #   実機で項目の文字数上限を測る探り用CSV生成
│   ├── verify_dummy.js      #   ダミーデータでのJS/Python等価性検証
│   └── verify_parity_fuzz.js#   ランダム生成データでのJS/Python同値性検証
├── reference/               # 参照用データ
│   ├── zaim_import_base_9columns.csv  # 出力ヘッダの正(Zaimの取込設定と同じ並び)
│   └── FileDescriptions.csv           # Amazonの各ファイル説明
├── web/                     # ★Webアプリ本体(静的・ビルド不要)
│   ├── index.html           #   単一画面
│   ├── css/style.css        #   モバイルファーストCSS
│   ├── js/core.js           #   変換ロジック(Python移植・UI非依存)
│   ├── js/core.test.js      #   単体テスト(node --test)
│   ├── js/ui.js             #   DOM操作・イベント
│   └── vendor/jszip.min.js  #   ZIP解凍(ローカル同梱・CDN非依存)
├── testdata/dummy/          # PIIなしダミーデータ(投入用ZIP+期待出力CSV)
├── tests/                   # E2Eテスト(Playwright・iPhoneエミュレーション)
└── data/                    # ★PII含む・gitignore対象(入力と生成物)
    ├── Your Orders.zip      #   Amazonからダウンロードした履歴ZIP
    ├── Your Orders/         #   解凍済み(Order History.csv 等)
    └── output/              #   生成された Zaim 取込用 CSV
        └── zaim_import_<card>.csv
```

## 使い方(CLI)

```bash
# カード下4桁は必須(手元の履歴にある番号を指定)。既定: 生活費・ゆうすけAmazon / 発送日JST / 出荷単位で合算 / 返金差引
python scripts/amazon_to_zaim.py --card 4242

# 別カードで抽出
python scripts/amazon_to_zaim.py --card 9013

# カード更新で下4桁が変わった場合は両方指定(片方だけだと切替以降が丸ごと落ちる)
python scripts/amazon_to_zaim.py --card 4242,8787

# 月次で取り込む
python scripts/amazon_to_zaim.py --card 4242,8787 --month 2026-07

# 日単位で取り込む(取り込み済みの翌日から、など)
python scripts/amazon_to_zaim.py --card 4242,8787 --from 2026-07-19 --to 2026-07-21

# ZIPから解凍込みで実行(data/ に Your Orders.zip がある前提)
python scripts/amazon_to_zaim.py --card 4242 --zip "Your Orders.zip"

# タイムゾーンをUTCに / 支払元を明示指定(既定は内訳から決まる)
python scripts/amazon_to_zaim.py --card 4242 --tz utc --source "楽天カード"

# カテゴリの内訳を切り替える(支払元も ともEPOS に自動で切り替わる)
python scripts/amazon_to_zaim.py --card 4242 --subcategory ともかAmazon

# 同じ支払いでも商品ごとに1行にする(Zaim上は別レコード・合計は変わらない)
python scripts/amazon_to_zaim.py --card 4242 --split-items

# メモを注記と注文IDだけにする(既定は商品名の箇条書き+注記。どの設定でも100文字で切る)
python scripts/amazon_to_zaim.py --card 4242 --memo notes
```

出力は `data/output/zaim_import_<card>.csv`(UTF-8 BOM 付き)に書き出される。

## 変換ルール(実態=カード明細に一致・検証済み)

- **出荷単位で合算**: 同一注文・同一発送日の明細を1件に合計
- **発送日(既定 JST)で計上**: `Ship Date` を日本時間に変換して日付化
- **返金を差引**: `Refund Details.csv` の返金額を該当注文から減算
  (注文内で発送日の新しい順→金額の大きい順に按分。使い切れない分は注記に出す)
- **複数カードを合算**: カード更新で下4桁が変わっても取りこぼさない
- **期間で絞り込み**: 月単位でも1日単位でも切り出して Zaim へ取り込む
- **ギフト券併用は手動補正**: 実請求額を入力するとその額で出力する
- **内訳と支払元は連動**: `ゆうすけAmazon`→`ゆうEPOS` / `ともかAmazon`→`ともEPOS`。
  支払元は `ゆうEPOS` / `ともEPOS` / `PayPayカード`(個人アカウント用)の3択で選び直せる
  (自由入力は廃止。EPOS の口座名は Zaim の実データで実在を確認済み)
- **Zaimの取込設定と同じ列順**: 設定画面で上から順に 1〜9 を選ぶだけ(列番号の取り違え防止)
- **品目は1行に収まる要約**: Zaim の詳細画面で切れない24文字以内に、宣伝ブロック・丸括弧の補足を
  落として単語の区切りで要約する(末尾に … を付けない)。複数商品は入るだけ並べ、残りは「ほかN点」
- **メモは商品名の箇条書き**: 既定は `・商品名`(省略なし)を1行ずつ並べ、注記(返金/ギフト券/分割出荷)
  を続ける(注文IDは入れない)。Zaim の上限(100文字)を必ず守り、注記を先に確保して、
  入りきらない商品名(宣伝表記【…】は落とす)は … で切るか「・ほかN点」にまとめる。注記と注文IDだけ・空欄にも切り替えられる
- **取り込みたくない行は外せる**: プレビューのチェックを外した行はCSVに含まれない
  (別アカウントの購入・Zaim側に既にある記録など)
- **商品ごとに1行にもできる**: 記録の中の品目が商品単位になる(合計は変わらない)

> ⚠️ **Zaim は取り込むとき、同日・同一支払元・同店の行を1つの記録にまとめます**
> (レシート記帳)。CSV の行を増やしても Zaim 上の記録数は増えません(実データでは 39行 → 30記録)。
> **これは許容する方針**です ― 合計は正しく、各注文の金額と注文IDは記録の中の品目として残るため。
> 経緯は `docs/IMPLEMENTATION.md` §11-6。

詳細・根拠・検証値は `docs/IMPLEMENTATION.md` を参照。

## 実機 Zaim での取込テスト(2026-09-12・成功)

ダミー6行を Zaim の「アップロードのテスト」に通し、**メモ・品目・内訳・支払元・金額が
すべて想定どおり**に入ることを確認済み(品目は52文字まで赤字なし)。詳細は
`docs/IMPLEMENTATION.md` §11-10。

> 取込時に **「カテゴリと内訳の追加はプレミアム機能」**と出て全件弾かれたら、
> まず**ログインしているアカウント**を疑うこと(別アカウントのセッションが残っていた実例あり)。
> 次に、CSV の内訳・カテゴリが Zaim に実在するかを確認する
> (無料プランでは CSV から新しい内訳を作れない)。

## Zaim 実績との突合状況(2026-09-06)

Zaim のカード連携実績(2026-02〜07)と1件ずつ突合し、**6か月中5か月が1円まで一致**。
残る差は Zaim 側の記録漏れ 1件(2,569円)だけで、これは本ツールが埋めるべき差分。
検出した3つの欠陥(カード切替での欠落 41,139円 / ギフト券併用の過大 1,669円 /
複数出荷の分割計上)と対策は `docs/IMPLEMENTATION.md` §9 に記載。

> ⚠️ Amazon アカウントが違うと抽出できない: Zaim の「ともEPOS × Amazon」(21件)は
> 別アカウントの購入で、このエクスポートには含まれない。取り込むにはそのアカウントで
> 別途「データをリクエスト」する必要がある。
