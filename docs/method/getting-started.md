# 段階ごとの始め方

Reductingは、上の段階から1つずつ足していける。どこで止めてもよい。それぞれの段階で得られることは、[手引き](README.md) の「試し方とやめ方」にある。

ここでは、MEDを `docs/med.md` に置き、エージェントが最初に読む場所を `CLAUDE.md` として書く。ほかの場所なら読み替える（`AGENTS.md` など）。

## 1. MED

1. [templates/med.md](templates/med.md) を、自分のリポジトリの `docs/med.md` にコピーして埋める。粗くてよい。空の節は空のまま残してよい。
2. 次の文を `CLAUDE.md` に貼る。

```markdown
作業を始める前に、docs/med.md を読む。なぜ作るか・なにを作るか・どう作るかが書いてある。

- 書いてあることに沿って選び、止まらずに作る。
- 書いてあることから決まらないところは、推測で埋めて作り、どこをどう埋めたかを報告する。
- 当てはまらない依頼や、食い違う依頼は、作る前に人間に返す。
- docs/med.md を書き換えるのは、人間が決めたときだけ。
```

**始まったかを確かめる**：エージェントに小さな依頼を1つ頼む。報告に、推測で埋めたところが挙がっていればよい。

## 2. 3つのRe

ファイルは増やさない。区切りで、次の3つを行う。

1. **Reflecting**：エージェントに下ごしらえを頼み、あやしいものから見る。

   > 今回の選択を、docs/med.md までたどれる・たどれない・矛盾していそうに仕分けて、あやしい順に並べて。推測で埋めたところも挙げて。

2. **Realizing**：違和感があれば、選択が間違っていたのか、MEDが粗かったのかを考える。
3. **Redirecting**：コードへの修正を頼む前に、MEDを書き換える。文はエージェントに書かせてよい。そのあと、書き換えたMEDに合わせて直してもらう。

ずれも違和感もなければ、何も書き換えずに終わってよい。

## 3. コミットメッセージの型

1. [agent-guide.md](agent-guide.md) と [templates/commit-message.md](templates/commit-message.md) を、自分のリポジトリの `docs/method/` に、同じ並びでコピーする。
2. コピーした `agent-guide.md` の `<MEDのファイル>` を、`docs/med.md` に書き換える。
3. 1で `CLAUDE.md` に貼った文を、次の1行に置き換える。同じことはガイドに書いてある。

```markdown
作業を始める前に、docs/method/agent-guide.md を読む。
```

4. マージはmerge commitで行う。squashすると、理由をたどれなくなる。

## 4. Linter

Python 3とGitだけで動く。

1. reduct-toolsの [src/reduct.py](https://github.com/yuta4030/reduct-tools/blob/main/src/reduct.py) を、自分のリポジトリの `tools/reduct.py` に置く。
2. ブランチのコミットを確かめる。

```bash
python3 tools/reduct.py lint origin/main..HEAD --med docs/med.md
```

3. エージェントにも確かめさせるなら、次の文を `CLAUDE.md` に足す。

```markdown
コミットしたら、`python3 tools/reduct.py lint origin/main..HEAD --med docs/med.md` を実行し、指摘を報告する。
```

指摘があっても、既定では知らせるだけで失敗しない。

## やめるとき

`CLAUDE.md` に足した文と、コピーしたファイルを消す。MEDとコミットメッセージは、普通の文書と履歴としてそのまま読める。
