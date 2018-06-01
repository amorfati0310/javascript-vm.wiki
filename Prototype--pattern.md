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
