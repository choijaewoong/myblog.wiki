### constructor
어느 객체의 인스턴스를 생성하면 기본적으로 그 인스턴스는 constructor 속성을 가지게 된다. 이 constructor 속성은 해당 인스턴스의 생성자 함수를 가리킨다. 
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
- constructor 속성을 통해 사용자 정의 생성자 함수의 이름을 알기 위해서는 생성자 함수를 만들때 실제 이름을 포함 해야한다. ( `var Person = function **Person**(){};`)



