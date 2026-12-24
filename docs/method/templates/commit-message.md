# コミットメッセージの型

Reductingの経緯（なぜ書き換えたか、なぜそのまま採ったか）は、コミットメッセージに書く。何を変えたかは差分に任せ、理由だけを書く。

- 1つの気づきを1コミットにする。
- 人間の言葉は、Realizingにそのまま引く。
- 末尾の決まった行（トレーラー）は、最後の段落にまとめて置く。MEDの箇所は `<層>/<見出し>` で書く。見出しは「：」の前までを使い、「：」がなければ全体を使う（「最初の1周：〜を作る」なら `Deciding/最初の1周`）。箇所が複数なら行を分ける。
- マージはmerge commitで行う。squashすると、行から理由をたどれず、集計も崩れる。

| トレーラー | 意味 | いつ付けるか |
| --- | --- | --- |
| `Reduct-Updated` | 更新：MEDの箇所を書き換えた | MEDを変えたとき。チェックリストの印を付け外ししただけなら、進み具合の更新なので付けない |
| `Reduct-Adopted` | 採用：MEDの箇所を、理由ごとそのまま採った | 人間がその箇所を見て、採った理由を一言書けたとき |
| `Reduct-Guessed` | 推測：MEDの箇所から決まらず、AIが埋めた | AIが推測で埋めて作ったとき |

## 更新

MEDの差分と一緒にコミットする。

```
<何に気づいたかを1文で>

Reflecting: <何が引っかかったか>
Realizing: <何に気づき、何を認めたか。人間の言葉、選ばなかった案>
Redirecting: <影響を確かめて、何を残し何を直すことにしたか>

Reduct-Updated: <層>/<見出し>
```

## 採用

照らしたものがそのコミットに入っていれば、そのコミットに付ける。後から照らしたときは、空のコミット（`git commit --allow-empty`）に書き、照らしたものをパスやcommitで指す。

```
<何を確かめたか>

Reflecting: <何を照らし、なぜそのまま採ったか>

Reduct-Adopted: <層>/<見出し>
```

## 推測

Producingのコミットに付ける。Reflectingの入口になる。

```
<何を作ったか>

Guessed: <どこを、どう埋めたか。MEDに何が足りなかったか>

Reduct-Guessed: <層>/<見出し>
```

## 読み方

この行はなぜこうなったか（出てきたcommitを `git show` で読む）：

```bash
git blame <MEDのファイル>
```

採用・更新・推測の一覧：

```bash
git log --format='%h %as %s | 更新=%(trailers:key=Reduct-Updated,valueonly,separator=%x2C) 採用=%(trailers:key=Reduct-Adopted,valueonly,separator=%x2C) 推測=%(trailers:key=Reduct-Guessed,valueonly,separator=%x2C)'
```

ある箇所を採用したコミット（書き換えの影響をたどるとき）：

```bash
git log --grep='^Reduct-Adopted: <層>/<見出し>'
```
