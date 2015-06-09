이제 시험삼아 그런트를 돌려보면 

	requirejs block no more supported

라는 문구가 나온다. usemin이 버전업을 하면서 requirejs를 지원하지 않는 모양. 몇가지 방법이 있지만 그냥 usemin 버전을 롤백해서 사용하는게 편하다. [https://github.com/yeoman/generator-backbone/issues/296](https://github.com/yeoman/generator-backbone/issues/296)

package.json에서 grunt-usemin 버전을 0.1.13 으로 고쳐쓴다.

	    "grunt-usemin": "0.1.13",

다시 인스톨 하면 완성.

이쯤되면 generator를 하나 새로 만드는것도 좋을 것 같다.

