[Object-assign](http://2ality.com/2014/01/object-assign.html)

Object assign메소드 정리가 잘 되어 있는 Page 

1. Constructor에서 사용 
```javascript
Class Point {
 constructor(x,y){
  this.x = x;
  this.y = y;
  }
}

   class Point {
        constructor(x, y) {
            Object.assign(this, { x, y });
        }
    }
이런 부분을 constructor(Object.assign(this, {x,y})로 할당할 수 있다.
```
2.prototype Pattern 

```javascript
   MyClass.prototype.foo = function (arg1, arg2) {
        ...
    };


   Object.assign(MyClass.prototype, {
        foo(arg1, arg2) {
            ...
        }
    });


```
3. copy obj 

``` javascript
Object.assign({ __proto__: obj.__proto__ }, obj);
Object.assign({}, obj) only ownProperty copy
```