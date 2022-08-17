
### Babelとは
Babelとは様々なコードをブラウザが解釈できるJavaScriptに変換してくれるツール(JavaScriptトランスパイラ)。<br>
例)JSXをBabelを利用しJavascriptのコードに変換する<br>
https://dev-k.hatenablog.com/entry/react-webpack-hatenablog

※参考<br>
BabelはIEなどポンコツなブラウザでも動くようにES2015(ES6)以降の構文をあえて古い物に変換するための物です。そのため最新の環境しか相手にしなくて良いような場合はほぼ不要です。https://blog.katsubemakito.net/quora/must-use-babel<br>
→『Babel』は下位互換性を確保するためにある。


### webpackとは


### React 基礎構文
```
const root = ReactDOM.createRoot(
  document.getElementById('root')
);
const element = <h1>Hello, world</h1>;
root.render(element);
```

document.getElementById メソッドは、idプロパティが指定された文字列に一致する要素を表すElementオブジェクトを返す。<br>
Elementオブジェクトとは..https://techacademy.jp/magazine/32419

