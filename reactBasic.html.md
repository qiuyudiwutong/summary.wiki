
[1.组件](#组件)

[2.状态](#状态)

[3.处理事件](#处理事件)

[4.条件渲染](#条件渲染)

[5.列表(Lists) 和 键(Keys)](#列表(Lists)和键(Keys))

[6.表单Forms](#表单Forms)


<i id="组件"/>

[组件](http://www.css88.com/react/docs/components-and-props.html)
-
*组件名称总是以大写字母开始。<br/>
*组件必须返回一个单独的根元素。<br/>
*不要害怕把一个组件分为多个更小的组件。<br/>
*所有 React 组件都必须是纯函数，并禁止修改其自身 props 。
 
*props - 父组件传入的值 只读  
*state - 组件内部参数 构造函数中赋值 更改会触发整个组件重新渲染


*使用props组合组件

函数式组件
```
 function Welcome(props){
    return <h1>Hello, {props.name}</h1>
 }
```
类组件
```
  class Welcome extends React.Component{
    render(){
      return <h1>Hello,{this.props.name}</h1>
    }
  }
```
用户自定义元素组件
```
    function Welcome(props){
      return <h1>Hello,{props.name}</h1>;
    }
    const element = <Welcome name="Sara"/>;
    ReactDOM.render(
      element,
      document.getElementById('root')
    );
```
组件内调用其他组件
```
    function Welcome(props){
      return <h1>Hello,{props.name}</h1>
    }
    
    function App(){
      return (
        <div>
          <Welcome name="Sara" />
          <Welcome name="Cahal" />
          <Welcome name="Edite" />
        </div>
      )
    }
    
    ReactDOM.render(
      <App />,
      document.getElementById('root')
    );

```

<i id="状态"/>

[状态(state)](http://www.css88.com/react/docs/state-and-lifecycle.html)
-
*state 和 props 类似，但是它是私有的，并且由组件本身完全控制。<br/>
*本地状态(state)和生命周期钩子只能在类组件中使用。<br/> 

|知识点：[Classes](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Classes/constructor)
        /[constructor](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Classes/constructor)
        /[super](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/super)

在类组件中添加本地状态(state)
```
    class Clock extends React.Component{
      constructor(props){ 
        super(props);
        this.state = {date: new Date()};
      }
      render() {
        return (
          <div>
            <h1>Hello,world!</h1>
            <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
          </div>
        )
      }
    }
```

修改state<br/>
*不能直接修改state 要通过 setState() 方法修改。
```
    // 错误
    this.state.comment = 'Hello';
    
    // 正确
    this.setState({comment:'Hello'});
```

state更新可能是异步的
*  this.props和this.state可能是异步更新的，不能依赖他们的值去计算下一个state
```
   // 错误
   this.setState({
     counter:this.state.counter + this.props.increment,
   })
   
   // 正确
   // setState 可以接收函数
   this.setState((preState, props)=>({
     counter: prevState.counter + props.increment,
   }))
```

<i id="处理事件"/>

[处理事件](http://www.css88.com/react/docs/handling-events.html)
-

采用{事件名称}形式绑定
```
    <button onClick={activateLasers}>
      Activate Lasers
    </button>
```

阻止默认行为必须用 preventDefault
```
    function ActionLink(){
      function handleClick(e){
        e.preventDefault();
        console.log('The link was clicked.');
      }
      
      return (
        <a href="#" onClick={handleClick}>
          Click me
        </a>
      )
    }
```

JSX回调中需注意this指向。在类中必须要绑定this，如果忘记绑定this会指向undefined。
```
    class Toggle extends React.Component {
      constructor(props) {
        super(props);
        this.state = {isToggleOn:true};
        
        // 这个绑定是必要的，但`this`在回调中起作用
        this.handleClick = this.handleClick.bind(this);
      }
      handleClick(){
        this.setState(prevState => ({
          isToggleOn: !prevState.isToggleOn
        }));
      }
      render() {
        return(
          <button onClick={this.handleClick}>
            {this.state.isToggleOn ? 'ON' : 'OFF'}
          </button>
        )
      }
    }
    ReactDOM.render(
      <Toggle />
      document.getElementById('root')
    );
```
另通过使用 ES7 支持的类属性初始化方式可以简化组件的定义，类属性初始化是在类构造器阶段中执行，此时 this 指向的是实例本身，
```
    constructor(props) {
      super(props);
      this.state = {isToggleOn: true};
    }
    handleClick = (e) => {
      this.setState(prevState => ({
        isToggleOn: !prevState.isToggleOn
      }));
    }
```

<i id="条件渲染"/>

[条件渲染](http://www.css88.com/react/docs/conditional-rendering.html)
-
if else 一样的使用
```
    function UserGreeting(){
      return <h1>Welcome back!</h1>;
    }
    
    function GuestGreeting(props){
       return <h1>Please sign up.</h1>;
    }
    
    function Greeting(props) {
      const isLoggedIn = props.isLoggedIn;
      if(isLoggedIn){
        return <UserGreeting />;
      }else{
        return <GuestGreeting />;
      }
    }
    ReactDOM.render(
      <Greeting isLoggedIn={true} />,
      document.getElementById('root')
    );
```

在JSX中可以嵌入任何表达式 所以可以用&&等符号
```
    function Mailbox(props){
      const unreadMessages = props.unreadMessages;
      return (
        <div>
          <h1>Hello!</h1>
          {unreadMessages.length>0&&
          <h2>
            You have {unreadMessages.length} unread messages.
          </h2>}
        </div>
      )
    }
    
    const messages = ['React','Re: React','Re:Re:React'];
    ReactDOM.render(
      <Mailbox unreadMessages={messages}/>,
      document.getElementById('root')
    );
```

防止组件渲染 返回null而不是渲染输出
```
    function WarningBanner(props){
      if(!props.warn){
        return null;
      }
      return (
        <div className="warning">
          Warning!
        </div>
      )
    }
```

<i id="列表(Lists)和键(Keys)">

[列表(Lists) 和 键(Keys)](http://www.css88.com/react/docs/lists-and-keys.html)
-
多组件渲染 map函数
```
    const numbers = [1, 2, 3, 4, 5];
    const listItems = numbers.map((number) =>
      <li>{number}</li>
    );
    ReactDOM.render(
      <ul>{listItems}</ul>,
      document.getElementById('root')
    );
```

键(key)很重要 , 调用 map() 需要 keys <br/>
*keys不需要全局唯一，但需要在同辈之间唯一
*keys是内部映射，不会显示在dom上，需要使用相同的值要再起个名
```
    function ListItem(props) {
      // 正确！这里不需要指定 key ：
      return <li>{props.value}</li>;
    }
    
    function NumberList(props) {
      const numbers = props.numbers;
      const listItems = numbers.map((number,index) =>
        // 正确！key 应该在这里被指定
        <ListItem key={number.toString()} id={index}
                  value={number} />
    
      );
      return (
        <ul>
          {listItems}
        </ul>
      );
    }
    
    const numbers = [1, 2, 3, 4, 5];
    ReactDOM.render(
      <NumberList numbers={numbers} />,
      document.getElementById('root')
    );
```

<i id="表单Forms"/>

[表单Forms](http://www.css88.com/react/docs/forms.html)
-
受控组件<br/>
*通过使 React 的 state 成为 “单一数据源原则” ，控制在用户输入之后的行为。其值由 React 控制的输入表单元素称为“受控组件”。
```
    class NameForm extends React.Component {
      constructor(props) {
        super(props);
        this.state = {value: ''};
    
        this.handleChange = this.handleChange.bind(this);
        this.handleSubmit = this.handleSubmit.bind(this);
      }
    
      handleChange(event) {
        this.setState({value: event.target.value});
      }
    
      handleSubmit(event) {
        alert('A name was submitted: ' + this.state.value);
        event.preventDefault();
      }
    
      render() {
        return (
          <form onSubmit={this.handleSubmit}>
            <label>
              Name:
              <input type="text" value={this.state.value} onChange={this.handleChange} />
            </label>
            <input type="submit" value="Submit" />
          </form>
        );
      }
    }
```

selected不能用selected属性判断选中了，要在根select标签中使用value属性<br/>
*select标签可以选择多个选项
```
    class FlavorForm extends React.Component {
      constructor(props) {
        super(props);
        this.state = {
          value: 'coconut'
        };
      }
    
      handleChange = (e) => {
        console.log(e.target.value);
        this.setState({value: e.target.value});
      }
    
      handleSubmit = (e) => {
        console.log('submit');
        console.log('Your favorite flavor is:' + this.state.value);
        e.preventDefault();
      }
    
      render() {
        return (
          <form onSubmit={this.handleSubmit}>
            <label>
              Picker your favorite La Croix flavor;
              <select value={this.state.value} onChange={this.handleChange}>
                <option value="grapefruit">Grapefruit</option>
                <option value="lime">Lime</option>
                <option value="coconut">Coconut</option>
                <option value="mango">Mango</option>
              </select>
            </label>
            <input type="submit" value="Submit" />
          </form>
        );
      }
    }
    
    ReactDOM.render(
      <FlavorForm />,
      document.getElementById('root')
    );

```
处理多个输入元素<br/>
 主要注意handleInputChange方法
```
    
class Reaservation extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      isGoing: true,
      numberOfGuests: 2
    };
  }

  handleInputChange = (e) => {
    const target = e.target;
    const value = target.type === 'checkbox' ? target.checked : target.value;
    const name = target.name;
    this.setState({
      [name]:value
    });
  }

  handleSubmit = (e)=>{
    console.log(this.state.isGoing+'/'+this.state.numberOfGuests);
    e.preventDefault();
  }
  render(){
    return(
      <form onSubmit={this.handleSubmit}>
        <label>
          Is going:
          <input
            name="isGoing"
            type="checkbox"
            checked={this.state.isGoing}
            onChange={this.handleInputChange}
          />
        </label>
        <br/>
        <label>
          Number of Guests:
          <input
            name="numberOfGuests"
            type="number"
            value={this.state.numberOfGuests}
            onChange={this.handleInputChange}
          />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
};

ReactDOM.render(
  <Reaservation />,
  document.getElementById('root')
);

```
受控input组件制定非{null}prop值，则input不可输入
```
    ReactDOM.render(<input value="hi" />, mountNode);
    
    setTimeout(function() {
      ReactDOM.render(<input value={null} />, mountNode);
    }, 1000);
```