# Part 1. Naver API (for News 검색)

* [뉴스 API](https://developers.naver.com/docs/search/news/)

* [지도 API](https://developers.naver.com/docs/map/overview/)

* 이원하 블로그 참고자료

  * [네이버 데이터 수집하기](https://ericnjennifer.github.io/python_crawling/2018/01/21/PythonCrawling_Chapt9.html)

  * [네이버 지도 API(주소, 좌표변환) 활용 (outdated)](https://ericnjennifer.github.io/python_crawling/2018/01/21/PythonCrawling_Chapt10.html)



# Part 2. Kakao (Daum) API for Geocoding

<a href="https://developers.kakao.com/">Kakao Developer<a>에서 API 키를 발급 받고, REST API 키를 사용

```
import requests
import json

addr="서울시 종로구 성균관로 25-2"
url = 'https://dapi.kakao.com/v2/local/search/address.json?query='+addr
headers = {"Authorization": "KakaoAK 1305118b2161261e4dcf82d17364d87c"}
res=requests.get(url,headers=headers).text
result= json.loads(str(res))
match_first = result['documents'][0]['address']
print(match_first['x'])
print(match_first['y'])
```

[참고한 Kakao Developer 페이지로 이동](https://developers.kakao.com/docs/restapi/local#%EC%A3%BC%EC%86%8C-%EA%B2%80%EC%83%89)


# Part 3. API로 나에게 카카오톡 메세지 보내기

[카카오톡 REST API 사용해서 나에게 메세지 보내기](http://blog.daum.net/_blog/BlogTypeView.do?blogid=0drsH&articleno=79&_bloghome_menu=recenttext&totalcnt=77)

[Kakao Developer 안내 문서](https://developers.kakao.com/docs/restapi/kakaotalk-api)


# Future Topics to Check:

### Google API

* 관련 Library에 대해 알아보기 위해서는 [다음 문서](https://github.com/googlemaps/google-maps-services-python) 참고 

* [구글 지오코딩 API 키 발급 받는 방법 (Geocoding API)](https://blog.cosmosfarm.com/archives/414/%EA%B5%AC%EA%B8%80-%EC%A7%80%EC%98%A4%EC%BD%94%EB%94%A9-api-%ED%82%A4-%EB%B0%9C%EA%B8%89-%EB%B0%9B%EB%8A%94-%EB%B0%A9%EB%B2%95-geocoding-api/)


### API 관련 Fast Campus 샘플 강의
* [API 활용하기 - 공시정보 상세 조건으로 조회하기](https://www.youtube.com/watch?v=BzSCOGsY2xw&t=499s)
* [웹 사이트 기본 - 네이버 검색 결과 수집하기(뉴스 예제)](https://www.youtube.com/watch?v=vQZokF5Ngww)
* [키보드, 마우스 제어하기 - PC 카카오톡으로 메시지 보내기](https://www.youtube.com/watch?v=RAzYZItQVs4&t=181s)
* [웹 사이트 심화 - 인스타그램 예제 XPATH로 변경하기](https://www.youtube.com/watch?v=VwCzB6RqO20)


### 공공데이터 포털 API

### Naver 비로그인 API - 지도


