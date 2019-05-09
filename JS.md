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

### 내장 객체 (Native Object)

자바스크립트의 내장 객체는 다음과 같다.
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
- 네이티브 생성자 함수와 `new`키워드를 사용하면 해당 내장 객체의 인스턴스를 생성할 수 있다.
- `new`키워드를 사용하지 않고 `리터럴` 표현 방식을 사용해 내장 객체값을 만들 수도 있다.


### 원시값 (primitive value)

숫자, 문자열, 불리언 값, null, undefined 같은 더 이상 단순화 할 수 없는 값들을 원시값이라 한다.
```javascript
// 원시값
var myString = 'string';
var myNumber = 10;
var myBoolean = false;
var myNull = null;
var myUndefined = undefined;

console.log(typeof myString); // string
console.log(typeof myNumber); // number
console.log(typeof myBoolean); // boolean
console.log(typeof myNull); // object
console.log(typeof myUndefined); // undefined
console.log(typeof myObject); // object

myString.toString(); // "string"
myNumber.toString(); // "10"
myBoolean.toString(); // "false"
```
- 원시값들은 객체가 아님을 알 수 있다.
- `typeof null` 의 결과가 `object` 이지만 null은 객체가 아니라 원시값이며, 수정될 수 없는 이유로 `object`를 출력하는 것 뿐이다. 비어있는 객체를 표현하기 위함이라 생각하면 쉽다.
- 문자열, 숫자, 불리언 원시값을 객체처럼 다루면 객체로 변환되어 동작한 뒤 다시 원시값으로 돌아온다.

원시값은 값 그대로를 저장하고 조작된다. 원시값을 저장하고 있는 변수를 다른 변수에 복사할 경우, 그 변수를 참조하는 것이 아닌 값을 복사해 가져오게 된다. 또한 원시값은 값 자체를 비교한다. 
```javascript
// 값 복사
var myString = 'foo';
var myStringCopy = myString;

var myString = 'bar';

console.log(myString, myStringCopy); // bar foo

// 값 비교
var a = 10;
var b = 10;
var c = new Number(10);
var d = new Number(10);
var e = d;

console.log(a === b); // true
console.log(a === c); // false
console.log(c === d); // false
console.log(d === e); // true
```

### 복합 객체 
Object(),  Array(), Function(), Date(), Error(), RegExp() 같은 내장 객체들은 한 개 이상의 원시값이나 복합 객체를 저장할 수 있다.
```javascript
// 복합 객체
var myObject = {
    myString: 'string',
    myNumber: 10,
    myBoolean: false,
    myNull: null,
    myUndefined: undefined
}

var myArray = ['string', 10, false, null, undefined];
```

복합 객체는 참조에 의해 저장되고 조작된다. 
복합 객체를 저장하고 있는 변수를 다른 변수가 복사할 경우, 객체 자체를 복사하는 것이 아닌 객체의 주소를 복사하게 된다.
또한 복합객체를 비교할 때 같은 객체를 참조하고 있는 지를 비교한다.
```javascript
var myObject = {};
var myObjectCopy = myObject;
myObject.foo = 'bar';
console.log(myObject, myObjectCopy); // {foo: "bar"} {foo: "bar"}

var myArray = [1, 2, 3];
var arrayPointer = myArray;
var arrayPointer2 = arrayPointer;
myArray[1] = 0;
console.log(myArray, arrayPointer, arrayPointer2); // [1, 0, 3] [1, 0, 3] [1, 0, 3]

//복합 객체 비교
var a = {foo: 'bar'};
var b = {foo: 'bar'};
var c = b;
console.log(a === b); // false
console.log(b === c); // true
```