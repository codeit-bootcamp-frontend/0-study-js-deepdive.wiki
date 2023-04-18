# [10.9] ES6에서 추가된 객체 리터럴의 확장 기능

> ES6에서는 객체 리터럴을 표현하는 방법이 ES5에 비해 쉬워졌습니다. 더욱 간편하고 표현력이 있는 기능을 다음과 같이 제공합니다. 

## 프로퍼티 축약 표현
객체 리터럴의 프로퍼티 값을 변수로 사용하는 경우 변수 이름과 프로퍼티 키가 동일한 이름일 때 포로퍼티 키를 생략할 수 있습니다. 
이를 property shorthand(프로퍼티 축약표현)라고 말합니다. 
```js
let name = "Kenny";
let age = 27;

//ES5 문법
const person = {
  name:name,
  age: age,
};

// 위와 같은 식을 ES6에서는 다음과 같이 축약해서 표현 가능
const shorthand_person = {
  name,
  age,
}
```

## 계산된 프로퍼티 이름
프로퍼티 키에 변수나 표현식을 넣어서 동적으로 생성할 수 있습니다. 이 때 프로퍼티 키에 들어가는 표현식은 평가된 뒤 문자열로 타입 변환할 수 있어야 합니다. 또한 표현식을 대괄호 표기법으로 묶어 사용해야 프로퍼티를 생성할 수 있습니다.
<br><br>
ES5에서는 객체 이와 같은 동적 생성을 객체 리터럴 밖에서만 허용했습니다. 따라서 다음과 같이 해야 했습니다. 
```js
var prefix;
var i = 0;

var obj = {};

obj[prefix + '-' + ++i] = i;
obj[prefix + '-' + ++i] = i;
obj[prefix + '-' + ++i] = i;

// obj: { prop-1: 1, prop-2: 2, prop-3: 3 }
```
<br>
이제 ES6에서는 편하게 객체 리터럴 안에서 키를 템플릿 리터럴을 사용하여 대괄호에 묶어 생성할 수 있습니다.

```js
const prefix;
let i = 0;

const obj = {
  [`${prefix}-${++i}`]: i,
  [`${prefix}-${++i}`]: i,
  [`${prefix}-${++i}`]: i,
};

// obj: { prop-1: 1, prop-2: 2, prop-3: 3 }
```

## 메서드 축약 표현

프로퍼티값에 함수를 할당하려면 ES5에서는 function 키워드를 사용해야 합니다.

```js
var obj = {
  sayHi: function () {
    console.log('Hi');
  }
};  
```
이제 ES6에서는 다음과 같이 function 키워드를 생략하고 축약된 표현으로 메서드를 정의할 수 있습니다.
```js
const obj = {
  sayHi () {
    console.log('Hi');
  }
};  
```