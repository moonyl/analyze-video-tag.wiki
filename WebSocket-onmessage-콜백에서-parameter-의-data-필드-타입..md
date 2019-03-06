```
function(evt) {
  evt.data instanceof ArrayBuffer
  evt.data instanceof Blob
  typeof evt.data === "string"
}
```
등의 과정을 통해 어떤 타입인지 알 수 있다.
바이너리 인 경우에는 ArrayBuffer 나 Blob 이 될 것이고, 서버용으로 사용하는 C++단의 Simple-WebSocket-Server 로 부터는 타입 인자로 130으로 보냈을 경우, onmessage 단에서는 Blob 형태로 받는다.

Blob에서 데이터를 읽기 위해서는 FileReader를 사용해야 한다.

https://developer.mozilla.org/ko/docs/Web/API/Blob

FileReader에서 Blob을 읽어 내는 방법은 readAsArrayBuffer를 이용하는 방법이다.

https://developer.mozilla.org/ko/docs/Web/API/FileReader/readAsArrayBuffer

이것은 단지 요청일 뿐이고, 실제 데이터를 읽을 수 있는 시점은 loadend 이벤트가 발생했을 지점이다. 이 때 result 필드를 이용해서 값을 얻을 수 있다.
```
reader.addEventListener("loadend", function() {
// reader.result는 blob에서 가져온 컨텐츠를 typed array로 갖고 있다. 
  var uint8View = new Uint8Array(reader.result);
  console.log(uint8View.length);
    for (const val of uint8View) {
    console.log(val);
  }
});
reader.readAsArrayBuffer(evt.data);
```
그러므로, readAsArrayBuffer 메소드는 loadend 이벤트 콜백을 등록한 뒤에 호출해 줘야 한다.

