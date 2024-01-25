# HTTP 정리<br>
+ 정의 : 애플리케이션 계츨 프로토콜이며 웹 브라우저와 웹 서버의 간의 데이터를 주고 받기 위한 프로토콜
+ 특징
  + Stateless - 세션과 쿠키를 이용하여 사용자와 서버 간의 상태 정보를 유지
  + Connectionless
  + Self-descriptive
  + Uniformed

## Request Header

ex. GET <br>
~~~
GET /home.html HTTP/1.1
Host: developer.mozilla.org
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.9; rv:50.0) Gecko/20100101 Firefox/50.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/ *;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Referer: https://developer.mozilla.org/testpage.html
Connection: keep-alive
Upgrade-Insecure-Requests: 1
If-Modified-Since: Mon, 18 Jul 2016 02:36:04 GMT
If-None-Match: "c561c68d0ba92bbeb8b0fff2a9199f722e3a621a"
Cache-Control: max-age=0
~~~

ex. POST <br>
~~~
POST /api/endpoint HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer YourAccessToken
User-Agent: YourApp/1.0
Accept: application/json

{
  "key1": "value1",
  "key2": "value2"
}
~~~

## Reponse Header
ex
~~~
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 1234
Date: Wed, 19 Jan 2024 12:00:00 GMT
Server: Apache/2.4.38 (Unix)
Cache-Control: max-age=3600, public
~~~

~~~
HTTP/1.1 302 Found
Location: /index.html
Set-Cookie: sid=65973b01-ae0c-402e-a10f-40d8c63bf7d1; Expires=2024-01-25T07:59:08.000Z; Path=/
~~~

## HTTP 상태 코드

|상태코드|설명|
|------|---|
|1xx|요청을 받았으며 프로세스를 계속 진행|
|2xx|요청을 성공적으로 받았으며 인식했고 수용하였음|
|3xx|요청을 위해 추가 작업 조치가 필요함|
|4xx|클라이언트 오류로 요청의 문법이 잘못되어 처리할 수 없음|
|5xx|서버 오류로 요청에 대한 충족을 실패|

## REST, REST API, RESTful

1. REST
+ 정의 : 클라이언트와 서버 사이의 통신 방법으로 웹의 잠정을 최대한 활용하는 아키텍처로 자원의 상태와 자원의 표현에 의한 전달
+ 구체적인 개념 : HTTP URL를 통해 자원을 명시하고 HTTP Method를 통해 해당 자원에 대한 CRUD 기능을 적용함<br>

|METHOD|설명|CRUD|
|---|--------|-----------|
|GET|자원을 받아오기만 함|Read|
|POST|새로운 자원을 추가|Create|
|PUT|존재하는 자원을 변경|Update|
|DELETE|자원을 삭제|Delete|
|PATCH|한 자원의 데이터를 부분적으로 변경|Update|

2. REST API
 +  REST 기반으로 서비스 API를 구현한 것
 +  설계 기본 규칙도 존재

3. RESTful
 + REST라는 아키텍쳐를 구현하는 웹 서비슬 나타내기 위해 사용 => REST API를 제공하는 웹사이트는 'RESTful'
