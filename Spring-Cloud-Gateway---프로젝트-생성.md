## Gateway application.yml 설정
<img width="365" alt="image" src="https://user-images.githubusercontent.com/86584999/215661848-67b0b821-2cb6-4f97-ac45-eba8d8e2bd5c.png">   
   
- Console을 통해 Tomcat이 아닌 Netty로 실행되는것을 확인할 수 있다.   
<img width="877" alt="image" src="https://user-images.githubusercontent.com/86584999/215661944-856effa1-9e50-454e-9def-23f537dcc9fb.png">
   
## first-service, second-service, apigateway-service 실행 후 접속
- 위의 Gateway application.yml 파일에 설정된 값으로 접속후 라우팅 확인   
`http://localhost:8080/first-service/welcome`   
`http://localhost:8080/second-service/welcome`   
   
- 실행결과   
![image](https://user-images.githubusercontent.com/86584999/215668445-61d3aad2-982e-4708-bc58-71736db843d9.png)   
![image](https://user-images.githubusercontent.com/86584999/215668493-a5a2a34c-47d6-4ebb-8afe-5350848271ba.png)
