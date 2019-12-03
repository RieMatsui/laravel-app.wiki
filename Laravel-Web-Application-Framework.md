![MVC-Web Application Framework](https://user-images.githubusercontent.com/21250406/70012150-ea752b80-15b6-11ea-887c-b0ec58354744.png)

LaravelはPHPで作成されたWEBアプリケーションフレームワークです。

LaravelはMVC モデルを採用している。

1. アプリケーションが HTTP リクエストを受け取る。

2. ルーティングの設定をする。
リクエストの内容（URL + HTTP メソッド）から、あらかじめ紐づけしておいたメソッドが特定される。
紐づけというのは例えば「GET で /profile がリクエストされた時は ProfileController クラスの show メソッドを呼ぶ」という設定のこと。
このリクエストの内容とメソッドの紐づけ設定を「ルーティング」と呼ぶ。
Laravelでは**routes/web.php**に定義される。

`Route::get('foo', function () {`  
`    return 'Hello World';`  
`});`  
URI(Uniform Resource Identifier)とクロージャ(無名関数）で定義されます。

3. ミドルウェアで共通処理を行う
リクエスト URL ごとの処理が実行される前に認証チェック、などの共通処理が実行される。
この処理はたいてい「ミドルウェア」と呼ばれる。
ミドルウェアの処理を通過するとルーティングによって設定されていたメソッドが呼ばれる。
Laravelではapp/Http/Middlewareに格納されている。

4. コントローラーによる制御
このメソッドは特定の意味のまとまりごとにクラスにまとめられることが多く、
この「ルーティング先のメソッドをまとめたクラス」を「コントローラー」と呼ぶ。
Laravelでは**Artisanコマンド**を使えば、このようなコントローラは素早く生成できます。
`php artisan make:controller PhotoController --resource`

5. データベースの操作を直感的に操作できるORM
上記で呼ばれたメソッド内の処理は要件次第だが、データベースを操作する際はたいてい「Object-Relational マッパー（ORM）」が用いられる。
Laravelでは**Eloquent ORM**を使っています。Artisanコマンドを使用することで、モデルとDBのcolumnを簡単にマッピングすることができる。
`php artisan make:model Flight`

6. テンプレートエンジン
レスポンスを返却する際、コンテンツが HTML であれば HTML 生成のために「テンプレート（エンジン）」が用いられる。
Laravelでは、Bladeというテンプレートエンジンを利用している。
