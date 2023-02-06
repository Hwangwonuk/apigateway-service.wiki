## Eureka 서버에 first, second, api gateway 서비스 세가지를 등록   
<img width="1272" alt="image" src="https://user-images.githubusercontent.com/86584999/216830050-16bbab2e-e293-4a4b-a53b-0b48fe17ecae.png">
   
   
- 기존 yml의 uri에 lb://서비스이름 을 추가   
![image](https://user-images.githubusercontent.com/86584999/216830208-e8d9d936-761a-4a03-877e-cfc6adc3c63d.png)   
   

- 8000포트로 api 호출 실행결과   
<img width="411" alt="image" src="https://user-images.githubusercontent.com/86584999/216830182-d3158462-ac12-4a23-8177-51ca22595f68.png">   
   
## Eureka 서버에 first, second 서비스의 인스턴스를 두개씩 실행
<img width="1491" alt="image" src="https://user-images.githubusercontent.com/86584999/216994079-89ae9c2e-d0a4-4774-b90f-857183f4bc9d.png">   
   
- first service의 yml 파일에 port번호를 0으로 설정하여 랜덤포트 사용   
   
**port를 0으로 설정하면 Eureka 서버에서 인스턴스가 하나인것으로 표기됨**   
   
![image](https://user-images.githubusercontent.com/86584999/216995175-97091d6e-1eaa-4202-9adf-00a918608f78.png)   
   
<img width="1528" alt="image" src="https://user-images.githubusercontent.com/86584999/216996702-dd520582-876b-428c-a335-2776870eb0e6.png">     
   
- 랜덤포트로 설정된 first-service 인스턴스 2개 실행   
<img width="1557" alt="image" src="https://user-images.githubusercontent.com/86584999/216997285-049f3c56-312c-4e29-bcdd-a6919c9dd300.png">   
   
- first-service Controller에 /check 메소드 포트번호 출력하도록 수정      
![image](https://user-images.githubusercontent.com/86584999/216998453-827ad44f-d545-4e1c-972a-f5250d21af00.png)   
   
- POSTman 실행결과   
<img width="378" alt="image" src="https://user-images.githubusercontent.com/86584999/216998715-c03eaad2-17f2-443a-ae47-1dfccb9425d6.png">   
   
- 2번 실행시 번갈아가며 한번씩 호출되는것을 확인할 수 있다.   


 

