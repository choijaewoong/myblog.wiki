### constructor
어느 객체의 인스턴스를 생성하면 기본적으로 그 인스턴스는 constructor 속성을 가지게 된다. 이 constructor 속성은 해당 인스턴스의 생성자 함수를 가리킨다. 
```javascript
var myNumber = new Number(29);
var myNumberL = 29; 
console.log(myNumber.constructor === Number, myNumberL.constructor === Number); // true true

var myString = new String('jaewoong');
var myStringL = 'jaewoong';
console.log(myString.constructor === String, myStringL.constructor === String); // true true

var myBoolean = new Boolean('false');
var myBooleanL = false;
console.log(myBoolean.constructor === Boolean, myBooleanL.constructor === Boolean); // true true

var myObject = new Object();
var myObjectL = {};
console.log(myObject.constructor === Object, myObjectL.constructor === Object); // true true

var myArray = new Array();
var myArrayL = [];
console.log(myArray.constructor === Array, myArrayL.constructor === Array); // true true

var myFunction = new Function();
var myFunctionL = function() {};
console.log(myFunction.constructor === Function, myFunctionL.constructor === Function); // true true

var myDate = new Date();
console.log(myDate.constructor === Date ); // true

var myRegExp = new RegExp('\bt[a-z]+\b');
var myRegExpL = /\bt[a-z]+\b/;
console.log(myRegExp.constructor === RegExp, myRegExpL.constructor === RegExp); // true true

var myError = new Error();
console.log(myError.constructor === Error);  // true
```