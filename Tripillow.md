# Tripillow 기능 추가 설명

## 💻 뒤집힌 댓글 더보기 <br/>

원하는 것 <br/>
1. 최신 댓글이 아래에 오는 댓글창 <br/>
2. 많은 댓글이 달린 게시물의 경우 최신 댓글 확인시 스크롤을 제일 아래까지 내려야 하는 수고로움을 방지하고자 함 <br/>
<br/>
➡️ 가장 최신 5개의 댓글만 기본으로 화면에 표시하고 오래된 댓글을 더보기로 처리 <br/> <br/>

<img src="https://github.com/FRONTENDSCHOOL5/final-15-Tripillow/assets/81025416/d8e25ae0-a5e7-4337-9b3f-02b99c67ffdb" width="400">

<br/> <br/>
댓글 리스트 API를 통해 현재 포스트의 댓글을 받아온 후, 최신 댓글순으로 담겨있는 배열을 reverse, <br/> 
가장 최신에 작성된 마지막 5개 댓글을 출력 출력해야 할 댓글 배열과 출력할 개수를 상태로 관리하여 <br/>
상단에 배치된 더보기 버튼을 클릭시 댓글리스트 목록의 마지막부터 출력해야하는 개수만큼을 잘라내어 출력할 댓글 상태 배열에 업데이트 시킴

```javascript
  useEffect(() => {
    const initialStartIndex = Math.max(comments.length - 5, 0);
    setStartIndex(initialStartIndex);
    setVisibleComments(comments.slice(initialStartIndex));
    if (comments.length > 5) {
      setShowMore(true);
    }
  }, [comments]);
```

<br/>

## 💻 카테고리 분류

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
<br/>

## 🔍 개선점

### 회원가입/프로필 이미지 등록시 등록된 이미지 삭제 버튼

### 이전 페이지 상태값 & 스크롤 위치 유지
게시물/상품 탐색 중 호기심이 가는 게시물을 눌러 상세 페이지를 보고 다시 뒤로가기를 했을 때 상품 목록 페이지의 스크롤 위치를 고정시켜 사용자 편의성을 높이는 기능

### 대문자, 소문자 구분 없는 검색

### SNS 로그인

### 프로필 페이지 공유

### 게시글 이미지 클릭시 팝업으로 원본 이미지 띄우기

<br/>





