# Tripillow 기능 추가 설명

## 💻 Custom Hook
API 패치 커스텀 훅을 만들어서 코드 재사용성 및 일관성을 높임 <br/>

```javascript
const UseFetch = ({ url, req }) => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      setLoading(true);
      try {
        const response = await fetch(url, req);
        const data = await response.json();
        setData(data);
      } catch (error) {
        setError(error);
      } finally {
        setLoading(false);
      }
    };
    fetchData();
  }, [url]);

  return { data, loading, error };
};
```

<br/>
사용 예시 <br/> <br/>

```javascript
const {
    data: user,
    loading: userLoading,
    error: userError,
  } = useFetch({
    url: `${URL}/profile/${name}/following/`,
    req: {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-type': 'application/json',
      },
    },
  });
```
비동기 데이터와 상태 관리를 보다 쉽게 활용 <br/>
<br/>

## 💻 비정상적인 접근
미로그인시 url을 이용한 비정상적인 접근을 ProtectRoute로 리다이렉팅 될 수 있게 하였습니다.
```javascript
const ProtectedRoute = ({ children }) => {
  const isUser = useRecoilValue(isLogin);
  const navigate = useNavigate();
  const errorMessage = '로그인을 해주세요!';

  useEffect(() => {
    if (!isUser) {
      navigate('/', { state: errorMessage });
    }
  }, []);

  if (!isUser) {
    return null;
  }

  return children;
};
```
```javascript
<Route
  element={
    <ProtectRoute>
      <Outlet />
    </ProtectRoute>
  }
>
  <Route path='/home' element={<Home />} />
  <Route path='/search' element={<Search />} />
  <Route path='/profile' element={<Profile />} />
  <Route path='/profile/:accountname' element={<Profile />} />
  <Route path='/profile/edit' element={<UserProfileSetting />} />
  <Route path='/profile/followers' element={<Followers />} />
  <Route path='/profile/:accountname/followers' element={<Followers />} />
  <Route path='/profile/followings' element={<Followers />} />
  <Route path='/profile/:accountname/followings' element={<Followers />} />
  <Route path='/profile/setting' element={<Setting />} />
  <Route path='/post' element={<Post />} />
  <Route path='/post/:id' element={<PostDetail />} />
  <Route path='/modifypost' element={<PostModification />} />
  <Route path='/product' element={<Product />} />
  <Route path='/addproduct' element={<AddProduct />} />
  <Route path='/modifyproduct' element={<ProductModification />} />
  <Route path='/product/detail/:id' element={<ProductDetail />} />
  <Route path='/chat' element={<Chat />} />
  <Route path='/chat/:username' element={<ChatDetail />} />
</Route>
``` 

<br/>

## 💻 상품 탭 <br/>
기존 상품 기능을 활용해 상품의 비중을 높임 <br/>
내가 팔로잉하는 사람들의 상품들을 모아서 게시한 `/product` 페이지를 구분했으며 비중이 강해짐에 따라 하단 NavBar에 상품 탭을 추가 <br/>
상품 클릭시 상품 상세 페이지로 이동할 수 있게 상품 디테일 페이지 추가 구현 <br/>
기존 상품의 판매링크란를 상세설명으로 바꾸어서 활용 <br/>
채팅하기 버튼을 통해 판매자에게 바로 채팅을 할 수 있는 기능을 연동 <br/>

<img src="https://github.com/haron-lee/LikeALion/assets/88657261/650e0c6f-2edd-4816-9227-2d4fe32dd107" width="400">

 <br/>

상품 페이지에서는 내 팔로잉들의 상품들을 표시하기 위해서 팔로잉 리스트API를 사용해 리스트를 받아온 후 <br/> accountname을 따로 배열에 저장 후 그 값을 활용해 상품 리스트API의 인자로 넣어서 각 팔로워들의 상품 리스트를 불러옴
 <br/>


```javascript
 useEffect(() => {
    setIsLoading(true);
    if (user) {
      user.map((item) => {
        followingAccounts.push(item.accountname);
      });
      const fetchProducts = async () => {
        const productsData = await Promise.all(
          followingAccounts.map(async (followingAccount) => {
            const response = await fetch(`${URL}/product/${followingAccount}/`, {
              method: 'GET',
              headers: {
                Authorization: `Bearer ${token}`,
                'Content-type': 'application/json',
              },
            });
            const responseData = await response.json();

            return responseData.product;
          }),
        );

        const mergedProducts = productsData.flat();
        setProducts(mergedProducts);
        setIsLoading(false);
      };

      fetchProducts();
    } else {
      setProducts([]);
    }
  }, [user]);
```


<br/>

## 💻 검색 더보기, 댓글 더보기 기능 <br/>
검색 결과가 많을 경우 더보기 기능을 추가

<img src="https://github.com/FRONTENDSCHOOL5/final-15-Tripillow/assets/81025416/990aec46-4a5b-4d31-b4da-4507d268eb7b" width="400">


댓글 더보기에서 추가로 원한 것 <br/>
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

- 회원가입/프로필 이미지 등록시 등록된 이미지 삭제 버튼
- 이전 페이지 상태값 & 스크롤 위치 유지
- 상품 카테고리 여행용품/외화 분류 기능 추가
- 커스텀 훅을 이용한 전체 API 리팩토링
- 대문자, 소문자 구분 없는 검색
- 게시글 이미지 클릭시 팝업으로 원본 이미지 띄우기

<br/>





