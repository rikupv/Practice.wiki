### React イベントハンドラに関して onChangeとonSubmit
参考<br>
https://ja.reactjs.org/docs/forms.html#controlled-components<br>

onChangeイベントとonSubmitイベントが発生した際のpropsの型を見ていく
```
handleChange(event:React.ChangeEvent<HTMLInputElement>) {
    this.setState({value: event.target.value});
  }

  handleSubmit(event:React.FormEvent<HTMLFormElement>) {
    alert('A name was submitted: ' + this.state.value);
    event.preventDefault();
  }
```
onChangeイベントを使用する場合、型はReact.ChangeEventインターフェイスを用いHTMLInputElementに型指定をする。型指定をしない場合valueを使用できなくなる
![image](https://user-images.githubusercontent.com/64123382/185792556-98fdc395-aab6-4054-9d10-e8bba300be1f.png)

onSubmitイベントも同様にHTMLFormElementで型指定。<br>


参考<br>
https://zenn.dev/fagai/scraps/39800f747d0423<br>
https://reffect.co.jp/react/react-typescript-event#2MouseEvent<br>


以下のURLの箇所が苦戦中。this.setState({[name]:value})<br>
https://ja.reactjs.org/docs/forms.html#handling-multiple-inputs<br>

↑
ブラケット記法で検索<br>
https://aknow2.hatenablog.com/entry/2018/11/14/143033