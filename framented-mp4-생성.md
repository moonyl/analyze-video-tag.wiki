video tag 내의 source buffer를 이용해서 mp4 파일을 재생하기 위해서는 mp4 파일이 fragment화 되어 있어야 한다.
일반 mp4는 이 작업이 되어 있지 않아, 재생이 불가능하다.

https://www.bento4.com/downloads/

에서 Bento4 SDK를 다운로드하고, bin 폴더에 있는 여러 툴 중에서 mp4info와 mp4fragment를 이용한다.

mp4info는 fragment화 되어 있는지를 확인하기 위해서 사용하고 mp4fragment는 실제 fragment화 작업을 실행한다.

사용예는 다음과 같다.

```bash
mp4info <input file> --verbose

mp4fragment <input file> <output file>
```
