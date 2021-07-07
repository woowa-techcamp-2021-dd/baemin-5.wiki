## express-session 

- 세션 미들웨어를 생성해서 사용 
- 각종 프로퍼티
  - secret: [randomkeygen](https://randomkeygen.com/) 같은 사이트에서 랜덤값을 넣으면 좋음. 아무거나 넣어도 된다.
  - cookie에 secure를 ture로하면 cookie값이 의도한 대로 넘어오지 않는거 같다. 원인을 아직 제대로 파악하진 못했다.. 
  - genid : <code>uid-safe</code>를 default로 사용하는데, uuid를 반환하는 함수를 직접 작성해도 된다. uuidv4를 자주 사용하는 듯


## 참고할 만한 링크

- [express session 정리](https://skout90.github.io/2017/10/24/Node.js/express-session/)
- [Node.js 와 Cookie/Session으로 사용자 정보 저장 — Part 1](https://berkbach.com/node-js-%EC%99%80-cookie-session%EC%9C%BC%EB%A1%9C-%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EC%A0%95%EB%B3%B4-%EC%A0%80%EC%9E%A5-part-1-b66d8b35a6e6)
- [Nodejs : Express , 세션(session)으로 로그인/아웃 처리](https://3dmpengines.tistory.com/1870)
- [Node.js에서 세션 사용하는 방법](https://ithub.tistory.com/39)
- [[Node.js] express-session 다뤄보기](https://dev-dain.tistory.com/68)
- [쿠키(Cookie), 세션(Session) 특징 및 차이](https://hahahoho5915.tistory.com/32)