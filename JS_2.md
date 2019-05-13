### constructor 와 instanceof
어느 객체의 인스턴스를 생성하면 기본적으로 그 인스턴스는 `constructor` 속성을 가지게 된다. 이 `constructor` 속성은 해당 인스턴스의 생성자 함수를 가리킨다. 
```javascript
var myNumber = new Number(29);
var myNumberL = 29; 
console.log(myNumber.constructor === Number); // true
console.log(myNumberL.constructor === Number); // true

var myString = new String('jaewoong');
var myStringL = 'jaewoong';
console.log(myString.constructor === String); // true
console.log(myStringL.constructor === String); // true

var myBoolean = new Boolean('false');
var myBooleanL = false;
console.log(myBoolean.constructor === Boolean); // true
console.log(myBooleanL.constructor === Boolean); // true

var myObject = new Object();
var myObjectL = {};
console.log(myObject.constructor === Object); // true
console.log(myObjectL.constructor === Object); // true

var myArray = new Array();
var myArrayL = [];
console.log(myArray.constructor === Array); // true
console.log(myArrayL.constructor === Array); // true

var myFunction = new Function();
var myFunctionL = function() {};
console.log(myFunction.constructor === Function); // true
console.log(myFunctionL.constructor === Function);  // true

var myDate = new Date();
console.log(myDate.constructor === Date ); // true

var myRegExp = new RegExp('\bt[a-z]+\b');
var myRegExpL = /\bt[a-z]+\b/;
console.log(myRegExp.constructor === RegExp); // true
console.log(myRegExpL.constructor === RegExp); // true

var myError = new Error();
console.log(myError.constructor === Error);  // true
```
사용자 정의 객체 또한 constructor 속성을 가진다.
```javascript
var Person = function Person() { return "I'm smith."; };
var smith = new Person();
console.log(smith.constructor === Person); // true
```
- constructor 속성을 통해 사용자 정의 생성자 함수의 이름을 알기 위해서는 생성자 함수를 만들때 실제 이름을 포함 해야한다. ( `var Person = function Person(){};`)

`instanceof`는 주어진 객체가 특정 생성자 함수의 인스턴스인지 확인할 수 있는 연산자이다.
```javascript
var Foo = function() {this.foo = 'bar';};
var foo = new Foo();
console.log(foo instanceof Foo); // true

var array = new Array('foo', 'bar');
console.log(array instanceof Array); // true
```

### 객체 인스턴스에 속성, 메소드 추가하기
객체는 확장할 수 있는 특성이 있다. 사용자 정의 객체 뿐만 아니라 내장 객체 또한 확장 할 수 있다. 원하는 객체 인스턴스에 속성 혹은 메소드를 추가할 수 있다.
```javascript
var Foo = function() {
   this.foo = 'bar';
}
var a = new Foo();
a.num = 30;
a.getNum = function() {return this.num};

console.log(a.num, a.getNum()); // 30 30
```
원시값, 리터럴 값에는 인스턴스 속성,메소드를 추가할 수 없다.
```javascript
var myString = 'string';
var myNumber = 30;
var myBoolean = false;

myString.a = 30;
myNumber.b = 'age';
myBoolean.c = function() { return false };

console.log(myString.a, myNumber.b, myBoolean.c); // undefined undefined undefined
```