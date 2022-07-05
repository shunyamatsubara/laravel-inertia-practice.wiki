# 背景
API化することなくFEでReactを使いたい

## init時(移行時)やったこと

### サーバ側の設定
`composer require inertiajs/inertia-laravel`
- `app/Http/Middleware/HandleInertiaRequests`で使用するライブラリをcomposerに追加
- こいつがshareとかversion(アセットの差分検知)とかX-Inertia-Request:trueの時だけSPAのビューを表示するとか、よしなにやってくれる

Root Template(app.blade.php)を作成
- FEのエントリーポイント。inertiaリクエストに対応したページの初回描画で使用される

`php artisan inertia:middleware`
- HandleInertiaRequestsを作成してくれる

`\App\Http\Middleware\HandleInertiaRequests::class,`をapp/http/kernelのweb middlewareGroupに追加
- web.phpに登録されたルート宛のリクエストが処理されるミドルウェアっぽい
- おそらく内部でversionを比較してjsonレスポンスを返すかフルページリロードにするか判定してる

### クライアント側の設定
`npm install @inertiajs/inertia @inertiajs/inertia-react`

`resources/js/app.js`に<InertiaApp>を挿入
- 公式HPに記載されていたcreateInertiaAppは最新のinertia-reactライブラリではexportされていなかったので[こちら](https://github.dev/Landish/pingcrm-react)を参照した
- 自動的にX-Inertiaヘッダをつける〜あたりのクライアント側のミドルウェア的な扱いだろうか


`app.blade.php`を追加
- inertiaを扱う上で必要
- mixがそのままだと解決できないので(mixはpublic配下のassetしか見れないので)バンドルする必要がある

`npm run dev`を実行
- public配下にバンドルされるのでmixが解決できる(Reactのコンポーネントが描画できるようになる)

`resources/js/Pages/Users/Profile.js`を追加
- ここは通常のReactの書き方でok

そのままだとjsx記法を理解してくれないので`.babelrc`とpreset追加

[このサンプル](https://github.dev/Landish/pingcrm-react)のreact-useは依存性の衝突を引き起こしていたっぽいので`react-use`を削除

### 参考
https://inertiajs.com/server-side-setup
https://github.dev/Landish/pingcrm-react