- 주어진 스트링을 암호화하는 라이브러리
- hashSync 메소드로 동기적으로 해당 암호를 암호화한다. slat값으로 얼마나 강한(?) 암호화를 할지 조절 가능
- compareSync로 암호화된 문자열과 복호화 문자열을 비교해서 boolean을 반환한다.

```javascript
const encryptPassword = bcrypt.hashSync(password, SALT_ROUND);
const isValidPassword = bcrypt.compareSync(encryptPassword, password);
```

- [NodeJS 패스워드 암호화 - bcrypt](https://gofnrk.tistory.com/112)