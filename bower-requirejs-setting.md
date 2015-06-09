bower를 사용할 경우 자동으로 html 하단에 < script >로 의존성을 추가해주지만 requirejs를 사용할 경우 오토매틱하게 추가되지 않는다.  이 설정을 [bower-requirejs](https://github.com/yeoman/bower-requirejs)가 해준다. (얘도 yeoman이 만들었다.)

	$npm install bower-requirejs -g 
	
글로벌 설치 후에 .bowerrc 파일에서 bower hoking을 설정한다.
```
{
  "scripts": {
    "postinstall": "bower-requirejs -c path/to/config.js"
  }
}
```

언인스톨은 자동으로 해주지않는다. 또 bower 설정에 main이 제대로 없는 library같은 경우도 자동으로 추가되지 않는듯하다.

링크참조.




라고 생각했는데 bower-requirejs 를 글로벌로 설치하는과정을 빼자. 이미 [grunt-bower-requirejs](https://github.com/yeoman/grunt-bower-requirejs)가 설치되어있었는데 이것이 bower-requriejs를 grunt로 돌릴 수 있게 해주는 아이였다. 사이트와 설정이 다르다. 사이트에는 bowerRequirejs로 되어있어서 grunt bowerRequirejs가 명령어지만 우리 파일에는 bower 로 생성되어있어서 grunt bower가 명령어 이다.

.bowerrc 를 다음과 같이 설정하자

```
{
    "directory": "app/bower_components",
    "scripts": {
        "postinstall": "grunt bower"
    }    
}
```