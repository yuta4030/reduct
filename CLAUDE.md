# reduct

@docs/method/agent-guide.md

ガイドの `<MEDのファイル>` は、このリポジトリでは `docs/proposal.md`。MEDはMotivating・Envisioning・Decidingの3章で、区切り線より後ろはProducingのたたき台と未決事項。

## コマンド

ブランチのコミットを確かめる（コミットしたら実行する）：

```bash
python3 src/reduct.py lint origin/main..HEAD
```

テスト：

```bash
python3 -m unittest discover -s tests
```
