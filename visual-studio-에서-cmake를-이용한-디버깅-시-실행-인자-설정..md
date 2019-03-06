launch.vs.json 파일에서 "arg" 키에 대해 배열 타입으로 값을 넣어준다.
```
{
  "version": "0.2.1",
  "defaults": {},
  "configurations": [
    {
      "type": "default",
      "project": "CMakeLists.txt",
      "projectTarget": "websocketServerSync.exe",
      "name": "websocketServerSync.exe",
      "args": ["0.0.0.0", "8080"]
    }
  ]
}
```
이 설정을 수정하기 위해서 진입하는 방법은 **CMake->디버그 및 실행 설정-><타겟이름>** 을 선택한다.

자세한 설명은 다음 위치를 참조한다.

https://docs.microsoft.com/ko-kr/visualstudio/ide/customize-build-and-debug-tasks-in-visual-studio?view=vs-2017


