### 자바스크립트 객체

자바스크립트는 거의 모든 것들이 객체이거나 객체처럼 동작한다.

```javascript
var a = new object();

a.name = 'choijaewoong';
a.age = 29;
a.getName = function() {return a.name;};

console.log(a); // {name:'choijaewoong', age:29}
```
- a 는 object() 객체이다. Object() 생성자 함수를 호출하여 a라는 이름의 빈 객체를 생성하였다.

생성자 함수의 역할은 같은 속성과 동작을 공유하는 여러개의 객체를 만드는 것이며, 객체를 만드는 틀이라고 할 수 있다.
하나의 생성자함수로 `new` 키워드를 사용하여 새로운 객체를 만들게 되면, 생성자 함수 내에 있는 this 값은 새로 만들어진 객체를 가리킨다. 새로 만들어진 객체는 생성자 함수의 인스턴스라고도 부른다.
```javascript
var Person = function(name, age) {
    this.name = name;
    this.age = age;
    this.getName = function() {return this.name;};
}
var b = new Person('choijaewoong', 29);
console.log(b); // Person {name:'choijaewoong', age:29}
```
- a, b 객체 속성 자체는 동일하지만, b 객체는 Person() 생성자를 사용해 만들어졌다.

`Array()`, `String()` 등의 네이티브 객체 생성자 또한 사용자 정의 생성자 함수로 새로운 객체를 만드는것과 같은 방식으로 객체를 만든다.
```javascript
var myArray = new Array(); // myArray는 Array의 인스턴스
console.log(typeof myArray); // object
console.log(myArray.constructor); // Array()

var myString = new String('foo');
console.log(myString); // String{"foo"}
```

### 네이티브 객체 (내장 객체)

자바스크립트의 네이티브 객체(내장 객체)는 다음과 같다.
```javascript
// Number()
var myNumber = new Number(29);
var myNumberLiteral = 23;

// String()
var myString = new String('foo');`
var myStringLiteral = 'foo';`

// Boolean()
var myBoolean = new Boolean(true);
var myBooleanLiteral = true;

// Object()
var myObject = new Object();
var myObjectLiteral = {};

// Array()
var myArray = new Array('foo', 'bar');
var myArrayLiteral = ['foo', 'bar'];

// Function()
var myFunction = new Function("x", "y", "return x*y");
var myFunctionLiteral = function(x,y) {return x*y};

// RegExp()
var myRegExp = new RegExp('\bt[a-z]+\b');
var myRegExpLiteral = /\bt[a-z]+\b/;

// Data()
var myDate = new Date();

// Error()
var myError = new Error('Crap!');
```
- 네이티브 생성자 함수와 `new`키워드를 사용하면 해당 네이티브 객체의 인스턴스를 생성할 수 있다.
- `new`키워드를 사용하지 않고 네이티브 객체값을 만들 수 있는 `리터럴` 표현 방식이 있다. 두 방식 모두 동일한 



