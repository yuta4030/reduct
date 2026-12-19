# セッション記録：Reductingの言葉と形を固める（2026-12-18〜19）

このセッションでは、企画書（`docs/proposal.md`）のMotivatingとEnvisioningを、3つのReを回しながら固めた。後でこのリポジトリ自身のreduct（MEDの更新履歴）に移せるように、やり取りを「Reflecting → Realizing → Redirecting」の単位で残す。

- 対象：`docs/proposal.md`
- 開始時点：`2b56b5f`（Concept: AI chooses on the basis of Reducting; humans review the base）
- 終了時点：`6decb14`
- 進め方：AIが企画書を読んで違和感や食い違いを挙げ、人間が判断し、AIが反映する。反映はすべて同じブランチにcommitし、最後にmainへマージした。

## 結果の要約

| テーマ | 開始時点 | 終了時点 |
| --- | --- | --- |
| 根っこの呼び名 | 根っこ | **MED**（Motivating・Envisioning・Deciding）。人間の意図（intent）を3つに分けてまとめ直したもの |
| 更新の営み | Reflecting → Learning → Steering（SteeringはProducingへ直接） | **3つのRe**：Reflecting → Realizing → Redirecting の一本道 |
| 手法とツール | reductはツール | **Reducting**＝手法であり営み、**reduct**＝その積み重ねの全体、`reduct`＝ツール |
| Reductingの記録 | 別の文書（Reflectingの記録） | ProducingのPRに乗る。変更なしも残す |
| ReductingとProducingのつなぎ目 | はっきりしない | MEDだけ。テストもコードもMEDから生まれる |
| 企画書の構成 | Motivating → コンセプト → 以降が混在 | Motivating → Envisioning（reductとは → Reductingの中身 → 道具の形）→ 区切り線 → たたき台 |

## 3つのReの記録

各項目は、Reflecting（何を見て、何が引っかかったか）、Realizing（何に気づき、何を認めたか）、Redirecting（MEDをどう変えたか）の順に書く。

### 1. Steeringの定義が、Motivatingのインサイトと食い違っていた

- **Reflecting**：インサイト2は「Steeringは、その場の修正指示ではなくDecidingの更新として行う」。一方、フロー図や表では「選択を差し替えてProducingを直す」になっていた。
- **Realizing**：人間の判断は「インサイトのほうが正しい」。Steeringとは、決断を更新し、その影響範囲を確かめて、適用すること。
- **Redirecting**：Steeringを「Decidingを更新 → 影響を確かめる → Producingに適用する」の3段階に定義し直した（`c66e9d5`）。

### 2. LearningはSteeringの代わりではなく、前段だった

- **Reflecting**：1の時点では、LearningとSteeringを「どちらが正しいか」で分けていた（MEDが古いならLearning、選択がずれているならSteering）。
- **Realizing**：人間の指摘は「Steeringするためには、Learningしないといけない。間違いを認めたり、解像度を上げたりするプロセスで、ここがないとアップデートは起こらない」。
- **Redirecting**：Reflecting → Learning → Steering の一本道にした（`cc01e55`）。さらに、Learningは学びをまとめるだけで、MEDのどの層を書き換えるのもSteeringが担う、とした（人間が選択肢Bを選んだ。`bf6bcad`）。

### 3. Reflectingは、チェックしたうえで違和感を拾うもの

- **Reflecting**：Reflectingは「選択がMEDに沿っているかの振り返り」としか書かれておらず、MEDの側がおかしい場合を拾えていなかった。
- **Realizing**：人間の言葉は「チェックしたうえで違和感を拾うんだと思う。なんでそう実装したの？ ここにそう書いてあるので。ああそれは説明が悪いな、修正しよう、という流れ」。
- **Redirecting**：Reflectingの定義に「そのうえで違和感を拾う」を加え、会話と3つの-ingの対応表を足した（`c473355`）。
- **補足**：人間はこの時点で、このセッション自体を振り返った。結果は「今回はずれ無し」。ずれ無しも記録として残す価値がある、という気づきは11につながった。

### 4. MotivatingとEnvisioningが固まりきっていなかった

- **Reflecting**：Decidingの章に進む前に、手前の章を見直した。課題2にLearningにあたるインサイトがない。コンセプトが5つの課題のうち2つにしか答えていない。Envisioningの範囲がはっきりしない。
- **Realizing**：Decidingに進む前に、手前を固める必要がある。
- **Redirecting**：課題2に「向きを変える前に、なぜずれたかに気づく」を足した。Envisioningの見出しと区切り線を入れ、5つの課題に対応させた「道具の形」を書いた（`b3be6e1`）。Decidingの章は保留にした。

### 5. 名前を言い換え、3つのReがそろった

- **Reflecting**：Learningは意味が広く、「認める」「解像度を上げる」が伝わらない。Analyzingも検討したが、「認める」が抜け、AIの仕事に見える。
- **Realizing**：違和感の正体に気づき、認める、という中身には **Realizing** が合う。並べてみると、Steeringも「Re」で始まる言葉にすると、続けていく感じが出る。
- **Redirecting**：Learning → Realizing（`9d1222d`）、Steering → Redirecting（`54316ab`）に言い換えた。偶然にも、Kiroの設定ファイル（`.kiro/steering/`）と名前が重なることも避けられた。

### 6. reductは「MEDと3つのRe」の手法として定義できた

- **Reflecting**：3つのReが並んだことで、手法の全体を一文で言えるようになった。
- **Realizing**：M・E・Dを定義し、3つのReを繰り返してMEDを更新し続けることでプロダクト開発を行う。その手法がreduct。名前の re- とも重なる。
- **Redirecting**：冒頭と「reductとは」の節を、この定義で書き直した。「reductとは」を先に置き、ツールの話を後ろに移した（`fc376b7`、`54316ab`）。

### 7. 「根っこ」をやめ、MEDと呼ぶことにした

- **Reflecting**：「根っこ」とMEDが並んでいた。根っこは比喩で、中身が名前に出ない。
- **Realizing**：Intent、土台、軸、Compass、Anchorなどと比べた。そのうえで、中身が名前に出て、reduct固有の言葉として立つMEDを選んだ。先行事例を調べると、intent debt や intent engineering など、Intentはすでに一般語になりつつあった。
- **Redirecting**：根っこ（55か所）をMEDに置き換え、「MEDは、人間の意図（intent）を3つに具体的に分けてまとめ直したもの」と書いた（`a241be0`）。

### 8. 文書・記録・営みの呼び名を分けた

- **Reflecting**：「Reducting」が、文書・記録・営みのすべてを指していた。
- **Realizing**：人間の整理では、文書はMED、それを行うことがReducting。productが1回のProducingで生まれるものではなく積み重ねの全体であるように、reductも積み重ねの全体になる。1回分に新しい名前は要らない。Reduct Artifact なども検討したが、採らなかった。
- **Redirecting**：言葉の表（MED、Reducting、reduct、`reduct`）を「reductとは」の節に置いた。手法の名前はReductingにした（`d2c50e3`）。

### 9. ReductingはProducingのPRに乗る

- **Reflecting**：Reductingを、Producingとは別にPRで行う形になっていた。
- **Realizing**：人間の言葉は「Reductingは変更なしってこともある。ProducingのPRにReductingの内容も自然と入ってほしい」。
- **Redirecting**：ProducingのPRに、Reflectingの結果、Realizingの気づき、MEDの差分が入る形にした。記録はリポジトリのファイルとして持ち、PRの説明文には要約を出す（`d2c50e3`）。

### 10. テストもコードもMEDから生まれる

- **Reflecting**：人間の気づきは「テストコードは、Producingの成果物でもあり、Reductingの成果物にもなりそう」。いったん「テストは両方にまたがる」と書いた。
- **Realizing**：人間の言葉は「テストもコードもMEDから生まれてほしい。そう考えるとつなぎ目はMED？」。つなぎ目はMEDだけで、テストはMEDを機械で確かめる形に訳したProducingの成果物になる。
- **Redirecting**：「テストもコードもMEDから生まれる」の節に書き換えた。MEDとテストが食い違ったらMEDが正。さらに人間の気づきから「今のMEDからテストを書けないことは、MEDに追加や変更が要るサインで、Reductingのきっかけになる」と書いた（`190f8fb`、`6decb14`）。

### 11. 読み直しで出た細かな食い違い

- **Reflecting**：Envisioningまでを通して読んだ。前提の章が3つのReを含んでいない。「Reducting」を文書の意味で使っている。Reflectingの結果の表が「違和感」を扱っていない。同じことを2回言っている。節の置き場所がおかしい。
- **Realizing**：どれも、このセッションの決定に文章が追いついていなかった。
- **Redirecting**：まとめて直した（`d2c50e3`）。

## 先行事例（調べた範囲）

- **仕様駆動開発**：Spec Kit（constitution）、Kiro（steering）、Tessl。「書いたものを土台にAIが作る」点は同じ。ただし、どれも前へ進む流れが中心で、意図の側を直すループが薄い。
- **Sean Grove「The New Code」**：コードは意図を情報を落として写したものにすぎず、仕様が主役。
- **Intent debt（Storey、Osmani）**：課題3「残らない」とほぼ同じ診断。
- **古典**：ダブルループ学習（Argyris & Schön）が、Realizing → Redirecting に最も近い。ほかに、Kolbの経験学習モデル、OODAループ、任務指揮（指揮官の意図）。

## 残っていること

- reduct自身のDecidingの章（保留中）
- 「ゴールと非ゴール」をどちら側に置くか
- 区切り線より後ろのたたき台を、今日の決定に合わせて見直す
- Reductingの記録の型と置き場所。この文書を、その型を決める試金石にする
