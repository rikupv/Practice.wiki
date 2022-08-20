### Typescriptを使用したpropsの引き渡し(関数コンポーネント)
<br>
React.FC VFCは非推奨　

<br>

以下の例をtypescriptでの記述にする<br>
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
function App() {
  return (
    <div>
      <Welcome name="Sara" />
    </div>
  );
}
```

引数で型定義パターン<br>

```
function Welcome(props:{name:string}){
  return <h1>Hello, {props.name}</h1>;
}
```

typeで型定義を行うパターン<br>

```
type Props = {
  name: string;
}
function Welcome(props:Props){
  return <h1>Hello, {props.name}</h1>;
}
```

interfaceで行うパターン<br>

```
interface Props {
  name: string;
}
function Welcome(props:Props){
  return <h1>Hello, {props.name}</h1>;
}
```
<br>

interfaceとtypeの違いに関して<br>
https://zenn.dev/luvmini511/articles/6c6f69481c2d17#%E5%A7%8B%E3%82%81


どちらを使うか議論<br>
https://zenn.dev/zaki_yama/scraps/955a2ce0b12922

<br>

### Typescriptを使用したpropsの引き渡し(クラスコンポーネント)<br>
下記のサイトを参考に<br>
https://ja.reactjs.org/docs/state-and-lifecycle.html#adding-local-state-to-a-class

* JavaScriptの場合<br>
```
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  componentDidMount() {
    this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }

  componentWillUnmount() {
    clearInterval(this.timerID);
  }

  tick() {
    this.setState({
      date: new Date()
    });
  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Clock />);
```

* TypeScriptの場合<br>

```
type State = {
  date:Date
}

class Clock extends React.Component<{},State>{
  private timerID: NodeJS.Timeout |undefined; 
  constructor(props:{}) {
    super(props);
    this.state = {date: new Date()};

  }

  componentDidMount() {
    this.timerID = setInterval(
      () => this.tick(),
      1000
    );
  }
  componentWillUnmount() {
    clearInterval(this.timerID);
  }

  tick() {
    this.setState({
      date: new Date()
    });
  }
  render(){
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>now is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    )
  }
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Clock />);
```

<br>

* Stateの型を定義(コンポーネントの状態)
```
type State = {
  date:Date
}
```

<br>

* React.componentの型指定<br>
```
class Clock extends React.Component<{},State>{
```
第一引数はpropsの型、第二引数は状態(State)の型(今回はDate型)<br>
propsは今回存在しないので空のオブジェクトを指定<br>

<br>

* timerIDの型定義<br>
```
private timerID: NodeJS.Timeout |undefined; 
```
setIntervalは戻り値にインターバルIDを返す。戻り値の型はNodeJS.Timer<br>
※window.setInterval()にすると戻り値の型はnumberになる

参考<br>
https://blog.kubosho.com/entry/setinterval-trap-on-typescript<br>
https://www.konosumi.net/entry/2019/05/26/150656<br>