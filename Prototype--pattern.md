## Prototype  pattern

프로토타입 기법 클래스로 만들기 전에 function -> new  생성자 함수를 만들었을 때 
같은 메소드를 같은 메모리에 참조해주기 위해서 메소드들은 프로토타입으로 선언하는 기법 
* es6 클래스를 쓰면 자동적으로 메소드는 프로토타입에 담긴다! 

```js

function Health(){
}
Health.prototype.showHealth = fucntion(){

}

```

Prototype 과 new 키워드 
__proto 라는 속성이 있습니다. -> 컨스트럭터와 prototype 메소드들을 속성에서 가지고 있다. 

프로토타입을 찾아보니 프로그래밍에 js만 적용되는 패턴이 아니고 기존에 나와 있던 패턴였다.
* [프로토타입패턴](https://ko.wikipedia.org/wiki/%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85_%ED%8C%A8%ED%84%B4)
* [프로토타입_JS](http://meetup.toast.com/posts/104)