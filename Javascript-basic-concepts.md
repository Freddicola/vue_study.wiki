Modern Javascript에서 let, const, class 등을 새로 도입하였다. [link](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html#sec-let-and-const-declarations)

```
const doHello = function () {
  let val = 10;

  $('#some').click(function (ev) {
    console.log("value:", val++);
  });
};
```

-   이 예제는 val을 click event handler function에서 접근이 가능하다.
-   let/const는 block scope 내에서 접근 가능하게 한다.
-   얼마전에 다음 코드 때문에 하루를 삽질한 적이 있다.

```
class SomeFeature {
    constructor () {
        this.mem_value = 10; 
    }

    doFetch() {
        fetch('http://example.com/movies.json')
          .then(function () {
            this.mem_value = 11;
        });
        console.log("value:", this.mem_value);
    }
};
```

-   앞의 코드를 생각하고 있다가, `doFetch()`함수를 구현하면, 꼭 저렇게 코딩한다. 이제 안 그럴때도 되었건만, 답은 10이다.
    -   역시나 javascript에서 제일 어려운 부분은 this 인것 같다. 개념이 어려워서가 아니라, 사용 시 어디를 지칭하게 되는지 인터프리터가 되어 해석해야 정확히 알 수 있다.
-   꼭 누가 불렀던 것인지, 알아야 하기 때문이다.
    -   저렇게 숨겨져 있는 구현에서는 자주 개발자를 골탕 먹인다.
-   반면, javascript는 상상력을 자극시키는 묘한 매력이 있다.
-   내가 정리하는 아주 단순한 원리
    -   객체는 map(`{}`)이다. 객체는 다시, \`필드: 객체\`의 열로 표현된다.
    -   함수 자체도 객체이다. 그리고 객체의 한 필드로 assign될 수 있다.
    -   함수는 this를 가질 수 있는데, 이는 호출한 객체를 지칭한다.
    -   함수는 new를 통하여, 동일한 함수를 생성(복사)시킬 수 있다(instance).
    -   단, 함수에 붙어 있는 `prototype` 객체가 있는데, new를 통한 생성시 그 객체에 속한 필드는 제외되고, instance들 끼리는 공유된다. 이 개념은 class/method로 상호 대체 될 수 있다.
    -   그 외 기본 라이브러리가 붙여진 것이 javascript이다.