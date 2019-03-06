몇 가지 찾아보긴 했지만, 눈에 잘 들어오지 않는다.

https://gitlab.com/eidheim/Simple-WebSocket-Server

의 구현 내용이 가장 직관적이고, 사용하기 쉬운 것 같아서, 이것을 이용해서 프로그램할 예정이다.

윈도우에서 build 하기 위해서는 boost 라이브러리가 필요하기 때문에 vcpkg를 이용해서 빌드했다.

WsServer 의 endpoint 를 사용하면, 클라이언트에서 요청할 route를 지정할 수 있다.

전송 시에는 WsServer::Connection 을 이용한다. send 의 인자로 string 혹은 OutMessage 를 사용하는데, binary를 전송하기 위해서는 후자를 이용해야 할 듯 하다. 두 번째와 세 번째는 optional이기는 하나, 두 번째는 error 상황에 대한 처리, 세 번째는 어떤 타입의 데이터를 보낼 것인가를 지정한다. 여기에서 binary로 전송하기 위해서는 130 을 설정한다. default는 129 이며, 이는 text 타입이라는 것을 의미한다.

OutMessage와 InMessage는 std::ostream과 std::istream을 각각 상속하고 있기 때문에, 이에 대한 인터페이스를 사용하면 된다. InMesage의 데이터를 OutMessage로 복사하기 위해서는
```CPP
auto out_message = make_shared<WsServer::OutMessage>(); 
*out_message << in_message->rdbuf();
```
와 같이 해주면 된다.
