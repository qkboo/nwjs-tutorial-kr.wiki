HTML5는 최신브라우저에 파일을 읽고 쓰는 것 같은 저수준 기능을 제공하고 있다. 즉 브라우저를 플랫폼으로 오프라인, 싱글페이지 자바스크립트 앱을 작성할 수 있다. 그러나 다양한 가능성에도 제한점이 있다.
 - UI가 제한적이다.
   - 드롭다운 메뉴를 커스터마이즈 못한다.
   - 브라우저 주소입력바를 프로그램으로 숨기지 못한다.
 - 브라우저 버전의 차이
 - 보안 문제
   - same origin policy


# NW.js

## Node-Webkit
2011년 인텔은 node-webkit 오픈소스 프로젝트로 공개했다.이것은 오프라인 single-page app.을 만들려는 목적이었다. 

## NW.js
NW.js는 DOM에서 node.js 모듈을 제어할 수 있고 웹 기술을 이용해 애플리케이션을 작성할 수 있도록 한다.

## 설치
http://nwjs.io/ 에서 필요한 바이너리를 다운로드 받아 사용할 수 있다. zip형태로 배포하므로 압축을 풀어 적절한 위치에 놓고 실행 파일을 실행한다.

### 윈도우즈 NW.js
압축을 해제하고 다음 그림같이 폴더의 ![nw.exe icon](https://github.com/qkboo/nwjs-tutorial-kr/blob/master/images/nwjs-exe.jpg) 를 실행한다

다음은 nw.exe의 메인 화면과 오른쪽 상단의 도구 메뉴를 클릭하면 콘솔 화면이다.
![nw.exe main page](https://github.com/qkboo/nwjs-tutorial-kr/blob/master/images/nwjs-main.jpg)
![nw.exe console](https://github.com/qkboo/nwjs-tutorial-kr/blob/master/images/nwjs-console.jpg)

## 첫번째 앱 작성
nw.js는 node.js, io.js용 앱을 작성한다.

### 'hello-app' 폴더
node.js 앱과 마찬가지로 앱용 폴더, 'hello-app' 폴더를 작성한다.

#### package.json
'package.json'에 다음 같이 앱의 특성을 명세화 한다.
```javascript
{
  "name": "hello",
  "main": "index.html",
  "window": {
    "toolbar": false,
    "width": 800,
    "height": 600
  }
}
```

#### markdown 모듈 사용
HTML DOM에서 node.js modules를 사용하기 위해서 다음 같이 package.json에 필요한 모듈에 대한 의존성을 추가하자;
```bash
npm install markdown --save-dev
```

npm의 '--save-dev' 옵션을 사용하면 개발시 사용한 모듈을 'package.json' 의존성에 추가할 수 있다.
```javascript
  "devDependencies": {
    "markdown": "^0.5.0"
  }
}
```

### 'hello-app' 실행
nw.exe 명령으로 'hello-app' 을 다음 같이 실행한다.
```bash
$ nw.exe ./hello-app
```



## 'hello-app' 패키징
네이티브 앱으로 패키징을 하려면 웹 앱 콘텐츠를, 여기서 'hello-app' 폴더와 package.json에 관련된 모듈이 포함된 폴더를 'zip'으로 압축해서 NW.js로 네이티브 앱으로 생성할 수 있다.

### 압축하기
압축 유틸리티를 이용해서 'hello-app' 폴더를 압축하는데 확장자는 '.nw' 로 만든다.
#### Windows 압축
윈도우 자체의 압축유틸리티나 3rd party 압축유틸리리를 이용해서 'hello-app' 폴더를 'hello-app.nw' 확장자로 압축한다.


#### Linux/MacOSX
zip 유틸리티로 서브디렉토리를 포함해 다음 같이 'hello-app.nw'로 압축한다.
```bash
$ls hello-app/
$zip -r hello-app.nw *
```

### 패키징 하기
'hello-app.nw' 압축 파일을 'nw.exe' 실행 파일이 있는 폴더로 옮긴다;
```bash
$mv hello-app.nw ~/nwjs-v0.12.0
```
다음 복사 명령을 이용해서 네이티브 실행 파일로 merge한다.


#### Windows
다음 'copy' 명령은 바이너리복사로 nw.js 네이티브와 웹 앱을 하나의 실행 파일로 만들어 준다.
```
copy /b nw.exe+hello-app.nw hello-app.exe 
```


#### Linux 
리눅스와 맥은 'cat'을 이용해서 하나의 실행파일로 생성할 수 있다.

```bash
$cat /usr/bin/nw hello-app.nw > hello-app && chmod +x hello-app 
```

#### Mac OSX


#참조
 - [How to package ...](https://github.com/nwjs/nw.js/wiki/How-to-package-and-distribute-your-apps)
 - [nwJS로 데스크탑 앱 작성하기](https://strongloop.com/strongblog/creating-desktop-applications-with-node-webkit/)