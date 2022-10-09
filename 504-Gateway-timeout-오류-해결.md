## 개요

## 해결 과정

flask 서버와의 통신 중에 발생하는 timeout 오류과 관련된 코드를 작성했습니다.
```java
@Bean
    protected HttpComponentsClientHttpRequestFactory httpComponentsClientHttpRequestFactory(HttpClient httpClient) {
        HttpComponentsClientHttpRequestFactory factory = new HttpComponentsClientHttpRequestFactory();
        factory.setConnectTimeout(1000 * 2);
        factory.setReadTimeout(1000 * 5); // 영향을 준 코드
        factory.setHttpClient(httpClient);
        return factory;
    }
```

해당 영상 생성을 요청하는 데 text의 길이는 100~200자가 넘었을 때입니다.
예상 시간은 30초이지만, 5초(1000 * 5)로 설정했을 때 다음과 같은 응답이 나타납니다.

<img width="612" alt="image" src="https://user-images.githubusercontent.com/56334513/194745613-5bdccc2c-4b18-4d7c-872f-e4e9e0ec051d.png">

<br>

다음과 같이 최대 5분으로 늘려주었습니다.
<br>
```java
factory.setReadTimeout(1000 * 60 * 5);
```
<br>

<img width="329" alt="image" src="https://user-images.githubusercontent.com/56334513/194745996-4dba6aaf-d33d-4a99-9a15-d74a2569a13c.png">

<br><br>

### 하지만 여러 요청이 발생한다면?

<img width="228" alt="image" src="https://user-images.githubusercontent.com/56334513/194746178-04ff0d6a-90d3-4a9c-b5e0-1bed022ae9e9.png">

<br><br>

최초의 요청은 성공하고 나머지 두 요청은 모두 실패 <br>
<img width="207" alt="image" src="https://user-images.githubusercontent.com/56334513/194746308-24673223-0fc6-4de1-8b4b-4e23419a836c.png">


flask server log
<img width="855" alt="image" src="https://user-images.githubusercontent.com/56334513/194746267-1376605f-9983-4b42-8aa0-18ec215893ab.png">

파이썬 코드에서 temp.jpeg에 이미지를 입히고 영상에 추가하게 되는데, 첫 번째 요청에서 생성되면서 삭제시킴 -> 두 번째 요청부터 temp.jpeg가 삭제된 것으로 간주하면서 Failed를 보냄.

### temp.jpeg가 아닌 uuid와 결합된 temp.jpeg로 바꾼다면?
```python
temp_image = 'temp_' + uuid.uuid4().hex[:8] + '.jpeg'
```

파이썬 디렉토리와 다음과 같이 요청 당 파일이 생성됨
<img width="166" alt="image" src="https://user-images.githubusercontent.com/56334513/194746646-3272151c-fabd-4f0e-a43f-5954078787ef.png">

### 3가지 요청 모두 성공!
**하지만 3가지 요청에 대해 모두 순차적으로 반환될 뿐만 아니라, 1초 차이로 각각 응답이 날라옴.**

기대사항: 첫 번째 요청 처리 -> 응답 -> 두 번째 요청 처리 -> 응답 -> 세번 째 요청 처리 -> 응답 <br>
결과: 첫 번째 요청 처리, 두 번째 요청 처리, 세 번째 요청 처리 -> (세 번째 요청 처리까지 기다림) -> 첫 번째 요청에 대한 응답 -> 두 번째 요청에 대한 응답 -> 세 번째 요청에 대한 응답

이렇게 되면 파이썬 코드에서 비동기 처리를 해야 하는 것으로 보임

