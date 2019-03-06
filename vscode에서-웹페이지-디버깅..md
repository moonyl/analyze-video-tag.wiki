Debugger for Chrome 플러그인을 설치만 하면 되는 줄 알았더니, 그렇지 않았다.

launch.js 파일을 살짝 수정해줘야 한다. 즉, 파일까지 명시해줘야 한다.

```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch first.html",
            "type": "chrome",
            "request": "launch",
            "file": "${workspaceFolder}/first.html"
        }
}
```

좀 더 자세한 내용은 다음을 참조한다.

https://github.com/Microsoft/vscode-chrome-debug