
	$ yo backbone

하나로 충분하다. 

[yeoman](http://yeoman.io)과 [backbone-generator](https://github.com/yeoman/generator-backbone)가 설치되어있어야한다. 

설정은 requirejs만 한다 (  bootstrap-sass는 에러가 나고, 게다가 우리는 sass가 아니라 less를 사용한다. coffee스크립트도 사용하지 않지만 차후에 넣는걸 고려해봐도 좋을듯 )
알아서 쭉쭉 설치된다.

이는 웹어플리케이션으로 생각되어서 루트폴더는 app이 된다.


### 사용

	yo backbone:model 모델이름 
	yo backbone:collection 컬렉션이름
	yo backbone:router 라우터이름
	yo backbone:all 디폴트와 동일

으로 파일 생성이 가능하다.

yo는 몇가지 명령어를 제공한다. gruntfile.js에 선언되어있다. 
	
	$ grunt

디폴트 명령으로 jshint와 test, build가 들어있다.

	$ grunt serve

9000으로 서버가 열리며 라이브로 수정되는 것이 반영된다.
또한 

	$ grunt serve:test
	$ grunt serve:dist
	
로도 사용 가능하며  디폴트는 app이다. 주로 이 두개를 사용하며 jshint나  test, build만도 사용가능하니 gruntfile.js나 yeoman을 찾아보자.

