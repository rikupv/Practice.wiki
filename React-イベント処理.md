### Reactイベント処理<br>
公式のものをTypeScriptに変換
```
type State = {
  isToggleOn:boolean
}
class Toggle extends React.Component <{},State>{
  constructor(props:{}) {
    super(props);
    this.state = {isToggleOn: true};

    // This binding is necessary to make `this` work in the callback
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    this.setState(prevState => ({
      isToggleOn: !prevState.isToggleOn
    }));
  }

  render() {
    return (
      <button onClick={this.handleClick}>
        {this.state.isToggleOn ? 'ON' : 'OFF'}
      </button>
    );
  }
}

function App() {
  return (
    <div>
      <Toggle/>
    </div>
  );
}
```

下記の構文に関して<br>

```
this.handleClick = this.handleClick.bind(this);
```
<br>

* クラス内で書かれたthisはそのクラスのインスタンスを指す。
* コンストラクタで処理するのはインスタンスごとに保持する。<br>

bindメソッドはオブジェクトthisを関数handleClickに紐づけている。this.handleClickというのはToggleインスタンスのメソッドということを表している。<br>
bind(this)を使用することによってhandleClick関数内でsetStateなどを使用できる<br>

this.handleClickに代入することによって、オーバーライドした関数(紐づけた関数)を使用できるようになる<br>
関数コンポーネントなどを使用する方が簡単にできる。

参考<br>
https://numb86-tech.hatenablog.com/entry/2019/12/04/110013<br>
https://blog.junpeko.com/react-bind