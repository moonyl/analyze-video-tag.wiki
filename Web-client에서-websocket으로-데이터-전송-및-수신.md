WebSocket 을 특정 URL로 생성한다.
웹소켓이 오픈되었을 때 발생하는 콜백 : onopen
웹소켓이 닫힐 때 발생하는 콜백 : onclose
에러가 발생할 때 발생하는 콜백 : onerror
메시지를 받았을 때 발생하는 콜백 : onmessage

각 이벤트에 대한 콜백 내용을 구현하면 된다.
특히 open 시에 주로 요청 내용을 구현하고, onmessage 시에 처리 혹은 재요청 등의 작업을 넣어주면 된다.

관련 코드는 websocket_first.html 이다.
