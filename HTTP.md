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