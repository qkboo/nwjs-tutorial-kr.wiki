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
nw.exe 명령으로 'hello-app' 을 다음 같이 실행할 수 있다.
```bash
$ nwjs-v0.12.0-win-ia32/nw.exe NWjs-tutorial/nwjs-tutorial-kr/hello-app/
```



#참조
 - [nwJS로 데스크탑 앱 작성하기](https://strongloop.com/strongblog/creating-desktop-applications-with-node-webkit/)