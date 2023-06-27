# 기능

### 카테고리 분류

여행 게시물의 **국내**와 **해외** 카테고리 분류 <br/> 
게시글 업로드 페이지 상단에 토글 버튼을 만들어서 원하는 카테고리를 입력받음 <br/> <br/>
<img width="391" alt="스크린샷 2023-06-28 오전 1 59 00" src="https://github.com/FRONTENDSCHOOL5/final-15-Tripillow/assets/81025416/6412f130-a3a0-427d-8071-d9ebfec0f802"> <br/> <br/>
User가 입력한 컨텐츠 인풋값에 저희측에서 카테고리로 식별할 수 있는 문자를 합쳐서 게시글을 POST <br/> <br/>
<img width="611" alt="스크린샷 2023-06-28 오전 2 13 10" src="https://github.com/FRONTENDSCHOOL5/final-15-Tripillow/assets/81025416/4411603a-f38c-41b4-a82a-18dfafa277c0"> <br/> <br/>
게시글 데이터를 받아서 화면에 띄우는 과정에서는 컨텐츠를 파싱한 후 식별자를 분리한 뒤 해당하는 카테고리에 맞게 화면에 출력 <br/> <br/>
```javascript
const trimContent = (content) => {
  const match = content.match(/^\[(K|G)\]/);
  if (match) {
    if (match[0] === '[G]') {
      setRightOn(true);
    }
    return content.slice(3);
  }
  return content;
}
```


## 개선점

### 스크롤 저장 기능


### 카테고리 토글 저장 기능





