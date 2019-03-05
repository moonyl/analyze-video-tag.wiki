ubuntu 14.04 에서 기본적으로 설치할 수 있는 ffmpeg의 버전이 낮아서 테스트하고자 하는, 
<p>https://github.com/horgh/videostreamer</p>
의 빌드가 불가능하다. 

ffmpeg 소스 코드를 우선 3.2 이상으로 만들어 놓고 테스트하고자 한다.
ffmpeg 소스 코드는 다음 사이트에서 받을 수 있다.

하단쯤에 **FFmpeg 3.2.13 "Hypatia"** 표시된 것을 이용한다.
<p>https://www.ffmpeg.org/download.html</p>

단순히 configure 및 make를 이용했지만, videostreamer 빌드 시에 링크 에러가 난다.
lavfi 관련 함수들을 사용할 수 없다. configure를 통해서 lavfi 관련 설정이 없음을 확인했다.
다음 사이트에서 기본으로 추천하는 패키지들을 설치하고 다시 configure를 확인하니 lavfi 관련 설정이 나타난다.
<p>https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu</p>

install 시에 불필요한 ffmpeg 실행 파일도 함께 설치가 된다. 개발용 library 와 헤더만 설치하고 싶다.
```bash
sudo make install-libs install-headers
```
를 이용한다.

prefix를 이용하면, 다른 일반 디렉토리에다 어떤 파일들이 설치되는지 따로 떼어서 볼 수 있다.
```bash
make install-libs install-headers prefix=/ext1/moony/ffmpeg-install
```
