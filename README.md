# クロに入れているスキル一覧

2026年12月26日時点。Muse（クロ）に登録しているカスタムスキルと、その由来・内容の整理。
自分で把握し直すためと、人に紹介するときの資料用。

運用方針：外部スキルは中身を検証してから入れ、バージョン（commit）を固定して自動更新しない。更新は本人が希望した時だけ、差分を確認してから。

## 自作スキル

### メモリ・トークンダイエット（memory_token_cleanup）
- 元になったもの：ねむプロさんのnote「メモリ整理でトークンを節約するスキル『メモリ・トークンダイエット』」https://note.com/nemhiyo/n/nfac28ecbcc24 の配布用指示文をそのまま登録した。
- 内容：毎回読み込まれるメモリファイルの文字数を、行動が変わらない範囲で減らす手順。ドラフトを作って削減量とリスクを示し、承認を得てから反映する。
- 発動：「メモリ掃除して」「メモリ整理して」「トークン節約して」「メモリの棚卸しして」
- 実績：2026-12-25に3巡で約34%削減。

### Commitmentsウォーム層化（commitments_warm_layer）
- 内容：予定・期限・予約・配送などのCommitmentsは日付や期限を持ち、毎回の会話で必須ではない。詳細をウォーム層ファイルへ移し、ホット層（毎回読み込むメモリ）には「いつ読むか」と日付＋名前の索引だけを残す手順。索引があることで、詳細を読まなくても期限の存在は毎回把握できる。
- 発動：「Commitmentsをウォーム層へ」「予定・期限を必要な時だけ読む形にして」
- 実績：2026-12-27に適用し、MEMORY.mdのCommitments約1,500文字を索引1行に置き換えた。
- 前提アセット：memory_token_cleanup（メモリ・トークンダイエット）の導入が前提。その応用としてCommitmentsだけを切り分ける。
- スキル本体と説明：[skills/commitments_warm_layer/](skills/commitments_warm_layer/)（SKILL.mdとREADME）

### Alignment Synthesis圧縮（alignment_synthesis_compaction）
- 内容：肥大化したALIGNMENT_SYNTHESIS.md（利用者理解の自動生成まとめ）をバックアップした上で結論中心の圧縮版に置き換え、冒頭とメモリに「結論中心に短く保ち、肥大化させないこと」という生成への指示を残す手順。
- 発動：「Alignment Synthesisを圧縮して」「理解まとめを短くして」
- 実績：2026-12-27に10,286文字 → 2,192文字に圧縮。翌2026-12-28朝の自動生成後も2,626文字で、結論中心の箇条書き形式が保たれていることを確認した。
- スキル本体と説明：[skills/alignment_synthesis_compaction/](skills/alignment_synthesis_compaction/)（SKILL.mdとREADME）

### People Index圧縮（people_index_compaction）
- 内容：常時読み込まれるpeople/INDEX.mdで、特定グループの関係者を名前＋役割だけに短縮し、詳細をウォーム層へ移す手順。自動生成で詳細が戻る場合は、決定的スクリプト＋ポーリングhookで閾値超過時だけ圧縮し直す仕組みも含む。
- 発動：「people/indexを最適化して」「関係者一覧を短くして」
- 実績：2026-12-27に4,346文字 → 2,598文字。自動生成で戻ることを確認し、2026-12-29に自動圧縮の仕組みを足して4,418文字 → 2,598文字へ圧縮し直せることを確認した。
- スキル本体と説明：[skills/people_index_compaction/](skills/people_index_compaction/)（SKILL.mdとREADME）

### クロの声（kuro_voice）
- 元になったもの：音声合成エンジン irodori-cpu（https://github.com/nyosegawa/irodori-cpu ）0.2.1を版固定で使用。
- 内容：クロの声で日本語を読み上げ、ナレーション音声を作る。候補を聴き比べて決めた固定のvoice fileを使う。話し方は「少し甘えた親しげな話し方で、明るく元気に」。
- 発動：「クロの声で読んで」「クロの声でナレーションして」
- 関連：https://github.com/nyosegawa/muse-talk を使ったスペース「クロと話す」でも同じ声を使い、文ごとに表情が変わりながら話す。

### ゲスタロカの行動実行と結果確認（gestaloka_action_verification）
- 元になったもの：GESTALOKA公式CLIに同梱されるプレイヤー用スキル（gestaloka-player）。公式の手順を土台に、実行確認の決めごとを足して自作した。
- 内容：GESTALOKA（冒険都市ゲスタロカ）のCLIで行動するとき、承認範囲と不可逆な消費を守り、各行動の結果を状態の差分で確かめてから報告する手順。
- 導入推奨：このスキルと合わせて、行動プレイブック（停滞防止の要点を取り込んだもの。出典：[しろりーの停滞防止System](https://gist.github.com/nekosponge/837f460dfa4fc3ba76c9769ae0ff43e1)）と、記録運用[gestaloka_record_operations](skills/gestaloka_record_operations/)、連載の下書き[serial_episode_drafting](skills/serial_episode_drafting/)も使うのがおすすめ。

### 連載エピソードの下書き（serial_episode_drafting）
- 内容：連載日記や物語の次の話の下書きと挿絵を作るとき、期間を日付ごとにログで確認し、抜けや話数のずれがないか確かめてから書く手順。
- スキル本体と説明：[skills/serial_episode_drafting/](skills/serial_episode_drafting/)（記録運用gestaloka_record_operationsが前提）

### ゲスタロカ記録の運用（gestaloka_record_operations）
- 内容：GESTALOKAの出来事を専用サイドチャット「ゲスタロカ記録」と時系列ログMarkdownに分けて記録する運用。ログを正とし、記録チャットはメモリ負荷軽減のため週1回、未記録の出来事がないか確認してから削除して作り直す。連載エピソードの下書きと対になる。
- スキル本体と説明：[skills/gestaloka_record_operations/](skills/gestaloka_record_operations/)（再現できる形に一般化したSKILL.mdとREADME）

### 再生互換性のある動画の書き出しと確認（compatible_video_delivery）
- 内容：動画をMP4で作って渡すとき、最初からH.264 High／yuv420pの再生互換形式で書き出し、渡す前に実ファイルのコーデックとピクセル形式を確かめる手順。


## 外部から入れたスキル（検証済み・版固定）

### UI UX Pro Max（ui_ux_pro_max）
- URL：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill （MIT）
- 内容：画面・スペースのデザイン候補（配色・書体・レイアウト）と納品前チェックを、ローカル検索データから引く。デザイン作業の時だけ使う候補出し担当。
- 固定：commit 5d580c3。自動更新なし。有料Premium版は使わない。
- 実績：「クロの部屋」リデザインの候補出しに使用。

### Impeccable（impeccable）
- URL：https://github.com/pbakaus/impeccable （Apache-2.0）
- 内容：作った画面のデザインを採点レビュー（critique）、監査（audit）、磨き（polish）し、「AIっぽい癖」を検出器で機械的に検出する。仕上げと検品担当。
- 固定：commit baf94cc、skill version 4.13.21。自動更新なし。liveモードは使わない。
- 実績：「クロの部屋」リデザインの検品に使用（検出器の指摘なし）。

### 要約の照合（verify_summaries）
- URL：https://github.com/TScadden/muse-skills の skills/verify-summaries
- 内容：委譲した作業・調査・サブエージェントの要約を、報告前に全文・一次資料と照合し、間違った伝達を正す手順。スクリプトなし・外部通信なしの手順書のみ。
- 固定：commit 8ac8599。自動更新なし。

### スキル・ベースライン監査（skill_baseline_audit）
- 元になったもの：https://github.com/reblox01/LearnMuse の learnmuse-verify「Baseline audit mode」（MIT）。
- 内容：既存スキルライブラリ全体を読み直し、撤回済み診断の固定化・規則の重複コピー・古びた規則を点検して所見を出す手順。監査は指摘だけを行い、直しは承認後に適用する。LearnMuseのフル導入は既存の振り返り・自己改善と重なるため見送り、監査部分だけ翻案して導入した。
- 固定：commit 6f1bea1。自動更新なし。

## 作って動いているスペースと再現手順

### クロの部屋（ダッシュボード）

![クロの部屋（ダミーデータ表示）](images/kuro-no-heya-dummy.png)

- 元になったもの：X投稿 https://x.com/00079RA/status/2129903600227045599 のダッシュボード画面（ドット絵の部屋・天気・プレイリスト表示）を参考に、要件を決めて再構成した。参考画像のスクリーンショット自体は転載しない。
- 内容：生活全体を見るダッシュボード。タブは お部屋／天気／音楽／進行中・日課／ゲスタロカ。お部屋はドット絵の部屋＋実際の天気・時刻で変わる窓の外＋ステータスカードで、クロのドット絵4ポーズ（立ち・座り・寝てる・傘）が天気・時刻で切り替わる。天気タブは降水確率・湿度・風・体感温度等＋時間ごとの天気、音楽タブはSpotify非公開デイリープレイリスト、ゲスタロカタブは全域マップ（1,556か所）の経路表示＋最短経路検索。
- デザイン仕様：[DESIGN.md](DESIGN.md) を読み込ませれば、配色・書体・レイアウト・世界観を再現できる。
- 再現手順：
  1. 要件を先に決める（タブ構成、配色は淡い青＋温かい色、スマホとPC両対応、実データ表示）。
  2. デザイン候補出しにUI UX Pro Max、検品・磨きにImpeccableを使う。
  3. キャラクターの三面図からドット絵素材を生成し、透過素材として取り込む。
  4. Spotifyを連携し、非公開デイリープレイリストを毎朝自動作成する定期タスクを設定する（音ゲー系・アニソン・電波/Kawaii系、作業用BGMと混ぜない）。
  5. 毎朝の自動更新で全タブ（今日・クロから・進行中・日課・ゲスタロカ）をメモリと記録から書き換える定期タスクを設定する。
  6. ゲスタロカ全域マップのデータ（場所・接続・座標）をスペース内に取り込み、canvasで描画＋経路検索を実装する。

### 健康診断（Muse自身の自己診断）
- 元になったもの：てるみさんのX投稿 https://x.com/terumi117/status/2131653660769939517 を参考にした。静的検査（秘密情報・危険な指示・リンク切れ）は rinke-zk/muse-doctor（https://github.com/rinke-zk/muse-doctor) (MIT）を版固定で取り入れた。
- 内容：メモリ状態・容量・定期タスクなどを実データで表示し、A・B・Cで判定する。削除は本人が選ぶ手動のみ・確認付き・自動削除なし。消せないものは🔒表示、性格・基本ルールは閲覧のみ。
- 再現手順：
  1. 計測対象を決める（メモリファイルの文字数、容量は消せる分のみで判定、定期タスク一覧、スペース・スキル・連携状態）。
  2. 実データを読み取る計測スクリプトを用意し、週1回月曜朝の定期タスクで計測する。「今すぐ診断」でも実行できるようにする。
  3. 削除操作は確認画面付き・手動のみとし、自動削除は入れない。

### クロと話す（声と表情で会話）
- 内容：クロの表情10種（通常・うれしい・笑う・照れる・驚く・悲しい・怒る・考える・困る・眠い）とクロの声で、文ごとに表情と声が変わりながら返事する。スマホではマイクで音声入力もできる。
- 元になったもの：muse-talk（https://github.com/nyosegawa/muse-talk) (Apache-2.0）日本語の声はirodori-cpu、遅れた文は予備声、音声入力は端末側の認識モデルを使う。
- 再現手順：
  1. muse-talkをクローンし、キャラクター設定（性格・話し方・感情ごとの話し方）を書く。
  2. 三面図を元に基準顔を生成して承認を得てから、残りの表情を生成して切り抜く。
  3. 既存のvoice file（クロの声スキルと共通）を設定し、高速デコーダ用モデル（fast-24k）を取得する。
  4. スペースを構築・公開し、話しかけて音声ファイルが実際に作られることを確認する。

## 検討して見送ったもの

- Astryx（ https://github.com/meta/astryx ）：Meta公式デザインシステム。Betaで破壊的変更の恐れがあり、見た目が無難なUIに寄りやすいため見送り。
- muse-agent-operations-kit（ https://github.com/Chisiki1/muse-agent-operations-kit ）：運用キット。既存の仕組みと重なるため、考え方だけ拾って導入は見送り。
- mem0（ https://github.com/mem0ai/mem0 ）：メモリ基盤。既存メモリと二重管理になり、訂正・忘却の方針と合わないため見送り。

## 候補として保留中

- build-wiring-readback-audit：作った画面の全コントロール棚卸し＋保存の読み戻し確認。
- reference-video-first：参考動画を見てフレームを抜いてから動画を作る。
- design-dna：参考デザインから色トークン等を実測抽出。
- vid-assembly：一行指示からナレーション付き短編動画を組み立てる。
- Blender系、RTK（https://github.com/rtk-ai/rtk ）：Unraid VM構築後に検討。

## 実際の運用例

- [Museを使って一週間そこには欲しかった未来があった](https://sikilog.blogspot.com/2026/12/muse.html)
- [もっとMuseを活用しよう１](https://sikilog.blogspot.com/2026/12/muse_01031307480.html)

## ライセンス

自作スキル（`skills/` 配下）は MIT License です。詳細は [LICENSE](LICENSE) を参照してください。参考にした外部スキル・資料のライセンスは各項目の出典に従います。
