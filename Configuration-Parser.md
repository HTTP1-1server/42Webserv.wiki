## Design Sprial

Webserver 설정파일의 파싱 과정이 객체를 통해서 유연하게 동작할 수 있도록 설계를 진행해보겠습니다.

설계는 다음과 같은 과정을 반복해나가며 점차 개선되는 것을 목표로 합니다.

1. [**Parser 모듈의 목표 분석**](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#1-parser-%EB%AA%A8%EB%93%88%EC%9D%98-%EB%AA%A9%ED%91%9C-%EB%B6%84%EC%84%9D):

   해당 모듈을 사용하면 제공되는 서비스가 어떤 것인지 확인해봅니다. 요구사항을 검토하는 것으로 생각해볼 수 있습니다.

2. [**모듈의 사용 예시 정립**](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#2-parser-%EB%AA%A8%EB%93%88%EC%9D%98-%EC%82%AC%EC%9A%A9-%EC%98%88%EC%8B%9C-%EC%A0%95%EB%A6%BD):

   해당 모듈을 사용할 때 시나리오를 예상해보면서 요구사항의 부족한 부분을 점검하고, 추후 확장되거나 다른 서비스와 연계되는 부분을 사전에 고려해봅니다.

3. [**사용 예시에서 확인된 데이터와 프로세스부터 객체화**]():

4. [**각 객체의 상관관계를 주고받는 데이터를 통해서 분석**]():

5. [**객체세분화**]():

6. [**각 객체의 테스트 목표 설정 후 테스트 케이스 작성**]():

7. [**코드 구현**]():

8. [**테스트**]():

9. [**피드백**]():


### 1. [Parser 모듈의 목표 분석](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#design-sprial)

예시로 사용될 설정파일을 확인해보겠습니다.

```
# default.conf
server {
  listen           80;
  host             localhost;
  server_name      domain1.com www.domain1.com;
  client_body_size 256;
  error_page       404 405 html/error/error.html;
  error_page       500 html/error/error2.html;
  root             html;
  index            index.html;

  # cgi
  location /cgi {
    allow_methods     GET POST;
    cgi_bin           /cgi/cgi_bin;
  }

  # serve static files
  location /static  {
    autoindex         on;
    default_autoindex list.html;
    allow_methods     GET POST DELETE;
    root              /static;
  }
}
```

### 2. [모듈의 사용 예시 정립](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#design-sprial)