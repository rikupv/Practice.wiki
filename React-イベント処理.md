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


### コンポーネントに関数を渡す際　React公式ドキュメントイベントハンドラを参照
```
button = <LogoutButton onClick={this.handleLogoutClick}/>

type LogProps={
  onClick: VoidFunction;
}

function LoginButton(event:LogProps){
  return(
    <button onClick={event.onClick}>
      Login
    </button>
  )
}
function LogoutButton(event:LogProps){
  return(
    <button onClick={event.onClick}>
      Logout
    </button>
  )
}

```
typeでonClickにどのような関数なのか定義しておく<br>
ここに関してはもう少し学習が必要<br>

参考<br>
https://ja.reactjs.org/docs/faq-functions.html<br>
https://ja.reactjs.org/docs/conditional-rendering.html<br>


textareの場合HTMLTextAreaElement
```
handleChange(event:React.ChangeEvent<HTMLTextAreaElement>) {
    this.setState({value: event.target.value});
  }
```

selectの場合
```
handleChange(event:React.ChangeEvent<HTMLSelectElement>) {
    this.setState({value: event.target.value});
  }
```

Reactのselectタグに関して。<br>selected 属性の代わりに React は value 属性を親の select タグで使用します。<br>
→初期化の際に存在するvalueで指定するとその値が選択された状態になる。
```
<select value={this.state.value} onChange={this.handleChange}>
            <option value="grapefruit">Grapefruit</option>
            <option value="lime">Lime</option>
            <option value="coconut">Coconut</option>
            <option value="mango">Mango</option>
          </select>
```