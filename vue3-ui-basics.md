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





![image](https://user-images.githubusercontent.com/1853698/147865498-0bda8cff-c012-472d-a828-613f868411e4.png)





-   `npm run dev`로 개발용 서버를 띄워서 개발 할 수 있다.
-   install 후에는 vite로 만든 project dir에 vue 관련 node\_modules들이 설치된다. 즉 별도의 project dir이 생성되는 것이다.
-   따라서, 앞에서 생성하였던, npm install vue@next 는 별도로 필요 없는 것 같다. 처음부터 Vite를 사용하면 될 듯.
-   최종적으로 `npm run dev`으로 수행해 보면,  

![image](https://user-images.githubusercontent.com/1853698/147865504-9896dde8-86fc-4910-b235-43727cafd6a0.png)


![image](https://user-images.githubusercontent.com/1853698/147865507-812bc6f1-c008-4c13-8813-5dc8a83ba6aa.png)


