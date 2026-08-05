# 公開手順（GitHub Pages）

1. GitHubで新しいリポジトリを作成します。
   - Repository name：`wedding`
   - Publicを選択

2. このフォルダ内の2ファイルをアップロードします。
   - `index.html`
   - `ogp.png`

3. リポジトリの `Settings` → `Pages` を開きます。

4. `Build and deployment` のSourceを `Deploy from a branch` にします。

5. Branchを `main`、フォルダを `/(root)` にして保存します。

6. 数分後、次のURLで公開されます。
   https://na-oki25.github.io/wedding/

7. LINEにはnicositeのURLではなく、上のGitHub PagesのURLを送ります。

## LINEで古いサムネイルが出る場合

公開直後は画像取得に少し時間がかかる場合があります。
まずSafariで公開URLを一度開き、その後LINEのKeepメモなどに貼って確認してください。

## リポジトリ名を変更する場合

`index.html` 内の以下のURLも同じ名前に変更してください。

- `og:url`
- `og:image`
- `og:image:secure_url`
- `twitter:image`
