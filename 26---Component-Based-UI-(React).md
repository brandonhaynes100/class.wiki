## Hello World
The smallest React example:
```javascript
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

## Introducing JSX
```javascript
const element = <h1>Hello, world!</h1>;
```
The variable 'element' contains neither a string nor HTML
'element' contains JSX

### Embedding Expressions in JSX
One may reference a variable or call in JSX, using {}:
```javascript
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
### Elements may be returned:
```javascript
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```
### Specifying Attributes and Children with JSX
Attributes:
```javascript
const element = <div tabIndex="0"></div>;

const element = <img src={user.avatarUrl}></img>;
```
Children:
```javascript
const element = (
  <div>
    <h1>Hello!</h1>
    <h2>Good to see you here.</h2>
  </div>
);
```
### JSX Prevents Injection Attacks
```javascript
const title = response.potentiallyMaliciousInput;
// This is safe:
const element = <h1>{title}</h1>;
```
### JSX represents objects
The following two snippets are equivalent:
```javascript
const element = (
  <h1 className="greeting">
    Hello, world!
  </h1>
);
```
```javascript
const element = React.createElement(
  'h1',
  {className: 'greeting'},
  'Hello, world!'
);
```
Either of the above will result in the below:
```javascript
// Note: this structure is simplified
const element = {
  type: 'h1',
  props: {
    className: 'greeting',
    children: 'Hello, world!'
  }
};
```
## Rendering Elements

## Sass Overview

#### Sources
* https://reactjs.org/docs/hello-world.html
* https://reactjs.org/docs/introducing-jsx.html
* https://reactjs.org/docs/rendering-elements.html
* https://sass-lang.com/
