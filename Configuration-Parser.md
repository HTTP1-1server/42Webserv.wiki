## 0. Design Sprial

Webserver 설정파일의 파싱 과정이 객체를 통해서 유연하게 동작할 수 있도록 설계를 진행해보겠습니다.

설계는 다음과 같은 과정을 반복해나가며 점차 개선되는 것을 목표로 합니다.

1. [**Parser 모듈의 목표 분석**](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#1-parser-%EB%AA%A8%EB%93%88%EC%9D%98-%EB%AA%A9%ED%91%9C-%EB%B6%84%EC%84%9D):

   해당 모듈을 사용하면 제공되는 서비스가 어떤 것인지 확인해봅니다. 요구사항을 검토하는 것으로 생각해볼 수 있습니다.

2. [**모듈의 사용 예시 정립**](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#2-%EB%AA%A8%EB%93%88%EC%9D%98-%EC%82%AC%EC%9A%A9-%EC%98%88%EC%8B%9C-%EC%A0%95%EB%A6%BD):

   해당 모듈을 사용할 때 시나리오를 예상해보면서 요구사항의 부족한 부분을 점검하고, 추후 확장되거나 다른 서비스와 연계되는 부분을 사전에 고려해봅니다.

3. [**사용 예시에서 확인된 데이터와 프로세스부터 객체화**]():

4. [**각 객체의 상관관계를 주고받는 데이터를 통해서 분석**]():

5. [**객체세분화**]():

6. [**각 객체의 테스트 목표 설정 후 테스트 케이스 작성**]():

7. [**코드 구현**]():

8. [**테스트**]():

9. [**피드백**]():


## 1. [Parser 모듈의 목표 분석](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#design-sprial)

**Parser모듈은 설정파일을 deserialization합니다.** 설정파일로부터 각 서버의 포트, 호스트, 에러코드와 에러페이지, 라우팅(로케이션), 허용 HTTP 메소드와 같은 정보를 내부에서 사용하는 객체(`ServerConfig`)로 만들어내는 기능을 수행합니다.

<p align="center">
  <img alt="deserialization" width=800 src="https://github.com/HTTP1-1server/42Webserv/assets/56729421/d2dbdc44-ce54-40f2-a658-4313e79b52eb" />
</p>

`ServerConfig` 객체에 담기는 데이터가 다양한데, **담길 데이터를 선택하는 과정**이 해당 모듈에 하드코딩 되는 것이 아닌 **사용자 입장에서 선택**할 수 있도록 디자인 해볼 것입니다. 또한 사용 편의성을 고려해 객체가 가지고 있는 **데이터에 접근하는 방식을 통일**할 것입니다.

이를 토대로 `Parser`모듈의 요구사항을 정한다면 아래와 같습니다.

1. **Deserialization(config file -> ServerConfig object)**
2. 파싱 방식 설정가능(**파싱할 데이터 추가하는 함수가 제공**되어야 함)
3. 파싱된 **데이터에 접근하는 방식이 통일**되어야 함
4. [추후 기술적으로 시도해보고 싶은 방법] 최대한 lazy하게 (파싱 원소에 접근할 때 파싱되도록)
5. [후속편에서 작성예정] 타입강제

> TODO: "3. 사용 예시에서 확인된 데이터와 프로세스부터 객체화"으로 내려야 함.

Webserv의 설정파일은 Nginx의 설정파일과 유사합니다. 서버를 생성할 때 필요한 정보가 블록으로 그룹화(괄호) 되어있으며, 각각의 태그가 key-value 페어형태로 구조화 되어있습니다.

Nginx에서 directive인 key의 경우, 문자열 형태로 문장 서두에 위치하며, 한 번이 아닌 여러 번 등장할 수 있습니다. (예시로 error_page는 두 번 등장합니다.)

Value의 경우, (1)자료형도 다양하고, (2)리스트일 수도 있고, 심지어, (3)서로 다른 자료형이 혼재할 수도 있습니다.

> (1) 현재 확인되는 것으로는 정수형(숫자)과 문자열
>
> (2) 예시의 server_name 값 참고
>
> (3) 예시의 error_page 값 참고

예시로 사용될 설정파일을 확인해보겠습니다.

```
# default.conf
server {
  listen           80;
  host             localhost;
  server_name      domain1.com www.domain1.com; # (2) The type of a value can be a list
  client_body_size 256;
  error_page       404 405 html/error/error.html; # (3) A value can consist of a variety of types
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

해당 예시에서 사용되는 구조를 추상화해보면 다음과 같이 표현할 수 있습니다.

```
# <comment>
<server-block> {
  <tag-key> <tag-value>
  <tag-key> <tag-value>
  ...
  <other-titled-block>
  <other-titled-block>
}
```

- `<comment>`: 주석이고 '#'로 시작되는 구문
- `<server-block>`: 'server'로 시작하는 블록이며, 이번 과제에서는 서버마다 이름을 붙여주지 않기 때문에 각 서버에 할당되는 값이 없습니다. (그래서 `<untitled-block>`으로 추상화 될 예정입니다.)
- `<tag>`: 태그는 블록 안에 들어있는 각 문장이며 `<key>`와 `<value>`로 구성됩니다.
   - `<key>`: 문장 서두에 놓이는 문자열입니다.
   - `<value>`: `(int)`, `(string)`, `(list<int>)`, `(list<string>)`, `(list<int>, string)` 등과 같이 여러 자료형과 리스트, 튜플 등이 될 수 있습니다.
- `<other-titled-block>`: 서버블록과 성격이 유사하지만 한 가지 다른 점은 location 키를 보시면 바로 다음 단어로 path가 옵니다. 이것은 location key의 페어값으로 사용될 것이고 블럭당 주어지는 이름으로 생각해볼 수 있습니다. 또한, 로케이션 블록은 하위 태그들도 존재하기 때문에 이들에 대한 접근도 서버블록과 마찬가지로 가능해야합니다. (접근 예시, `std::string value = serverConifgs[0]["location"]["/path"]["auto-index"] // the value should be "on"`)

```
<untitled-block> {
  <tag-key> <tag-value>
  ...
}

<titled-block> <value> {
  <tag-key> <tag-value>
  ...
}
```

## 2. [모듈의 사용 예시 정립](https://github.com/HTTP1-1server/42Webserv/wiki/Configuration-Parser#design-sprial)

```c++
int main() {
	Parser<LocationConfig> locationParser;
	locationParser.setTitledBlock<Parser::String>("location");
	locationParser.setTag<Parser::List<std::string>>("allow_method");

	Parser<ServerConfig> parser;
	parser.setUntitledBlock("server");
	parser.setTag<Parser::Integer>("listen");
	parser.setTag<Parser::List<std::string>>("host");
	parser.setTag<(Parser::List<int>, Parser::String)>("error_page", ("code", "path"));
	parser.setTag(locationParser);
	parser.setCommentPrefix("#");
	parser.setLineEndSuffix(";");
	parser.setBlockBracket("{", "}");
	parser.setDelemiters({" ", "\t"});

	std::string filename("default.conf");
	std::ifstream file(filename);
	ServerConfig serverConfig = parser.parse(file);

	int listen = serverConfig["listen"];
	std::vector<std::string> host = serverConfig["host"];
}
```