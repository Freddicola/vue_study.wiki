# Basic
![image](https://user-images.githubusercontent.com/1853698/147865460-12b4f32f-5d28-4034-975e-1379e8b91303.png)

## 일반적인 개발 환경 구축

-   `npm install vue@next`

## vite를 이용한 개발 환경 구축

-   별도의 번들 생성 없이 ES Module을 바로 브라우져에서 렌더링 할 수 있도록 만든 출
-   Webpack이나 Rollup의 대체

```
    C:\ProjectDir\vue3_study>npm init @vitejs/app vite_project
    Need to install the following packages:
    @vitejs/create-app
    Ok to proceed? (y)

    @vitejs/create-app is deprecated, use npm init vite instead

    √ Select a framework: » vue  
    √ Select a variant: » vue

    Scaffolding project in C:\\ProjectDir\\vue3\_study\\vite\_project...

    Done. Now run:

    cd vite\_project  
    npm install  
    npm run dev

    \------> 시키는 대로 해본다.  
    C:\\ProjectDir\\vue3\_study>cd vite\_project

    C:\\ProjectDir\\vue3\_study\\vite\_project>npm install

    added 31 packages, and audited 32 packages in 6s

    3 packages are looking for funding  
    run `npm fund` for details

    found 0 vulnerabilities

    C:\\ProjectDir\\vue3\_study\\vite\_project>
```

-   `npm init @vitejs/app project_name`
-   수행 후 별도 개발 프로젝트가 생성된다.