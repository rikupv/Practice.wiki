### リストとkey (TypeScript)
参考<br>
https://ja.reactjs.org/docs/lists-and-keys.html#keys-must-only-be-unique-among-siblings<br>

配列の中にオブジェクトがあった場合のPropsの定義方法。ほかにも方法あるかも<br>

```
interface post {
  id:number,
  title:string,
  content:String,
}
type Props = {
  posts:post[]
}

const posts:post[]= [
  {id: 1, title: 'Hello World', content: 'Welcome to learning React!'},
  {id: 2, title: 'Installation', content: 'You can install React from npm.'}
];
```
<br>

keyはpropsとして引き渡すことは可能だが画面上には出力されない
![image](https://user-images.githubusercontent.com/64123382/185781243-803af1dc-f9fa-4365-ae8f-d8fab9ced8c9.png)

