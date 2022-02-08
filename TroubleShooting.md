
## 예제 도메인 모델과 동작 확인에서 발생한 문제
### @ToString 에서 of 가 동작하지 않음
_정확한 이유는 모르겠음, exclude 로 대체함_

### ArrayList collection type not supported for property 에러
MutableList 로 변경해서 수정

### Transaction silently rolled back because it has been marked as rollback-only, A different object with the same identifier value was already associated with the session 에러
..