ArrayBuffer를 이용하면 된다.

ArrayBuffer에서는 size만 지정하고, 내부에 들어갈 내용은 원소 타입에 맞는 Array 객체를 생성해서 사용하면 된다.
다음의 예는 uint8 타입의 데이터를 20 바이트 채워 넣는다.

```
var buffer = new ArrayBuffer(20);
var uint8View = new Uint8Array(buffer);
for (var i = 0; i < uint8View.length; i++)  {
  uint8View[i] = (i * 2) % 256;
}
```

웹소켓을 전송할 때 바이너리 데이터는 이 ArrayBuffer 를 이용해서 전송하면 된다.
```
ws_bl.send(buffer);
```