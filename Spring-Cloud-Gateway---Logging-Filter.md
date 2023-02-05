## Logging Filter 구현
![image](https://user-images.githubusercontent.com/86584999/216828956-62aebc1d-d7ce-4805-aad3-1bef573b79ef.png)   
   
- yml에 Logging Filter 추가   
![image](https://user-images.githubusercontent.com/86584999/216829002-069e568c-bf16-45a0-8f2f-f93f8b40118e.png)   
**first-service에는 Custom Filter만 적용하고 second-service에는 Logging Filter도 함께 적용한다.**      
   
- 실행결과   
![image](https://user-images.githubusercontent.com/86584999/216829180-d270d021-6451-41b9-98bd-8db47ca55306.png)
   
- 실행 순서가 Logging -> Global -> Custom -> Logging인 이유   
OrderedGatewayFilter를 구현할때 두번째 인자값으로 Ordered.HIGHEST_PRECEDENCE를 설정해둠   
즉, 필터의 우선순위가 변경 가능하다.   
   
- 필터 우선순위를 최하로 변경   
![image](https://user-images.githubusercontent.com/86584999/216829370-1e8580af-0bdf-482d-a157-ec7c7c852193.png)


