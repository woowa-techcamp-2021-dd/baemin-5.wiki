

## nedb 사용법

```
// nedb 로드
const Datastore = require('nedb');
// 자동 로드 및 데이터베이스 파일 생성
const db = new Datastore({filename: 'mydb.db', autoload: true});

// 테스트 데이터
let user1 = {
    id: 'user1',
    pwd: '1234'
};

let user2 = {
    id: 'user2',
    pwd: '1234'
};

// 비동기적으로 동작
// 삽입
db.insert([user1, user2], function(err, savedData){
    console.log('레코드 삽입 결과: ' + savedData);
});

// 레코드 전체 개수
db.count({}, function(err, count){
    console.log('테이블 레코드 전체 개수: ' + count);
});

// 레코드 조건 검색
db.find({id: 'user1'}, function(err, savedData){
    console.log('레코드 검색 결과: ' + savedData);
})

// 레코드 수정 테스트
db.update({id:'user1'}, {$set:{pwd: '1234'}}, function(err, numDocs){
    console.log('레코드 수정 반영 수: ' + numDocs)
});

// 레코드 삭제 테스트
db.remove({id:'user1'}, function(err, numDocs){
    console.log('레코드 삭제 반영 수: ' + numDocs)
});
```

## 참조 링크

- [Embedded DB(nedb) 및 암호화](https://velog.io/@jangky000/Embedded-DB-%EC%97%B0%EA%B2%B0-%EB%B0%8F-%EC%95%94%ED%98%B8%ED%99%94)
- [[javascript] 자바스크립트 기반의 NeDB 사용하기](https://sub0709.tistory.com/51)


