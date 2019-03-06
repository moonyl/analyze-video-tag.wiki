형식에 맞는 - 재생이 안 되는 것도 있다. fragmentation을 시켜줘야 재생할 수 있다. - mp4 파일은 video tag src 에,
<p>"blob:http://localhost/289efe28-1f21-4da8-9afc-261709dcc8d6"</p>
형태로 설정이 되어서 재생할 수 있다.

fragmentation이 필요하다는 내용은 다음 링크에서 확인할 수 있다.

https://github.com/nickdesaulniers/netfix/issues/3

Bento4 SDK 내의 mp4fragment 툴을 이용해서 변환할 수 있다.

MDN 에 기본적인 설명을 찾을 수 있다.
https://developer.mozilla.org/en-US/docs/Web/API/MediaSource/addSourceBuffer

를 통해 관련 내용 및 예제를 찾아볼 수 있다.

google developers 에 좀 더 잘 설명된 내용과 예제를 확인할 수 있다.

https://developers.google.com/web/fundamentals/media/mse/basics

일반적인 과정은 다음과 같다.

* main
1. MediaSource 생성
2. URL.createObjectURL()을 통한 video.src 구하기
3. 생성한 MediaSource 에 대해 sourceopen 이벤트에 대한 콜백 등록

* source open 시
1. mime 타입으로 MediaSource에 addSourceBuffer() 로 buffer 추가
2. fetch 요청

* fetch promise 처리 과정
아직 promise 가 눈에 잘 들어오지 않아 분석이 잘 되지 않는다. 결과적으로 arrayBuffer를 append 해주는 과정이 있다.
