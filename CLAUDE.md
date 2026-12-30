# reduct

@docs/method/agent-guide.md

ガイドの `<MEDのファイル>` は、このリポジトリでは `docs/med.md`。`docs/proposal.md` は過去の企画書で、今の方向としては読まない。

## コマンド

ブランチのコミットを確かめる（コミットしたら実行する）：

```bash
python3 src/reduct.py lint origin/main..HEAD
```

テスト：

```bash
python3 -m unittest discover -s tests
```
