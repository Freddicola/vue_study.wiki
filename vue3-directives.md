## v-html

## v-pre

## v-bind

-   단방향(code to view) 데이터 바인딩v-model
-   양방향(to code, to view) 데이터 바인딩

## 수식어

-   lazy: 완전히 값이 변경되었을 때, 변경사항 반영 (on\_changed)
-   number: 값을 Number type으로 간주
-   trim: 값에 trim() 수행
-   examples

```html
<input v-model.lazy="msg" /> 
<input v-model.number="age" type="number" /> 
<input v-model.trim="msg" /> 
```

### v-on:\[이벤트\]

-   event handler 연동
-   [https://v3.ko.vuejs.org/guide/events.html#%E1%84%8B%E1%85%B5%E1%84%87%E1%85%A6%E1%86%AB%E1%84%90%E1%85%B3-%E1%84%92%E1%85%A2%E1%86%AB%E1%84%83%E1%85%B3%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC](https://v3.ko.vuejs.org/guide/events.html#%E1%84%8B%E1%85%B5%E1%84%87%E1%85%A6%E1%86%AB%E1%84%90%E1%85%B3-%E1%84%92%E1%85%A2%E1%86%AB%E1%84%83%E1%85%B3%E1%86%AF%E1%84%85%E1%85%B5%E1%86%BC)
-   복합 event handler

``` javascript
<!-- one()과 two() 둘다 버튼 클릭 이벤트를 실행할 수 있습니다.--> 
<button @click="one($event), two($event)"> Submit </button> 
... 
methods: { 
    one(event) { 
        // 첫번째 핸들러 로직... 
    }, 
    two(event) { 
        // 두번째 핸들러 로직... 
    } 
}`
```