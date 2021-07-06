# Pug 

## Pug는 뭐지?

Nodejs Express에서 사용하는 Server Side template Engine이다. 

**Server Side Template Engine?**

서버에서 DB 혹은 API에서 가져온 데이터를 **미리 정의된 Template에 넣어 HTML을 그려서 클라이언트에 정해주는** 역할을 한다. 예를 들어 같은 형태의 페이지에서 데이터만 다른 렌더링을 할 때 유용하다. (ex. 마이페이지)

<br/>

## HTML은 pug가 만들어서준다면, CSS, JS 파일은 어디에 둬야할까?

우리는 처음에 프로젝트 폴더 내에서 FE, BE 폴더로 나누어 진행하려고 했다. 그러다보니 CSS, JS을 FE폴더에 둘지, BE 폴더에 둘지 애매했다. 결론적으로는 pug **서버사이드 렌더링**이기때문에 FE/BE 폴더로 구분하는게 다소 의미없었다.
따라사 하나의 프로젝트 폴더에서 css/js/template(HTML) 폴더로 구분해서 작업하기로 했다.

<br/>

## 참고한 블로그 링크

- [[Template Engine] 템플릿 엔진(Template Engine)이란](https://gmlwjd9405.github.io/2018/12/21/template-engine.html)
- [익스프레스 템플릿(Jade, Pug), Express template](https://www.zerocho.com/category/NodeJS/post/578c64621e3613150037d3b3)
- [Node.js의 템플릿 엔진 PUG](https://jerry901.github.io/2020/03/2020-03-06-01/)
- [[Nodejs] Pug 사용법](https://alencion.tistory.com/43)
