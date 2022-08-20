
### Babelとは
Babelとは様々なコードをブラウザが解釈できるJavaScriptに変換してくれるツール(JavaScriptトランスパイラ)。<br>
例)JSXをBabelを利用しJavascriptのコードに変換する<br>
https://dev-k.hatenablog.com/entry/react-webpack-hatenablog

※参考<br>
BabelはIEなどポンコツなブラウザでも動くようにES2015(ES6)以降の構文をあえて古い物に変換するための物です。そのため最新の環境しか相手にしなくて良いような場合はほぼ不要です。https://blog.katsubemakito.net/quora/must-use-babel<br>
→『Babel』は下位互換性を確保するためにある。


### webpackとは


### React 導入
React 要素をルート DOM ノードにレンダーするには、まず ReactDOM.createRoot()に DOM 要素を渡し、root.render() に React 要素を渡します<br>

```
const root = ReactDOM.createRoot(
  document.getElementById('root')
);
const element = <h1>Hello, world</h1>;
root.render(element);
```

document.getElementById メソッドは、idプロパティが指定された文字列に一致する要素を表すElementオブジェクトを返す。<br>
Elementオブジェクトとは..https://techacademy.jp/magazine/32419<br>

React要素とはReact アプリケーションの最小単位の構成ブロック。
ブラウザの DOM 要素とは異なり、React 要素はプレーンなオブジェクトであり、安価に作成できる。<br>
https://zenn.dev/comcha/scraps/c2beeb2b6e5be9<br>

大抵のReactアプリケーションはroot.renderは一回の読み込み

<br>

