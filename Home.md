# Covi VAST 서버 가이드

- VAST 3.0을 지원하는 미디어 플레이어를 위한 가이드입니다.

- Covi SDK를 사용하지 않는 VAST 서버와 직접 연동하는 방식입니다.

## <i><b><u>연동시 주의사항</u></b></i>

```html
- 같은 영역에 적용할때는 1회만 Request만 합니다. 다만 같은 영역에 대한 정의는 매체사 마다 다를 수 있습니다.
- 실제 전송될 광고를 받기 위해 연결을 여러번 시도하지 않아야 합니다. 그렇지 않으면 DDOS로 간주될 수 있습니다.
```

## 1. 요청 방향

- 매체사 -> Covi VAST 서버



## 2. 요청 주소

| Url                                                  | 요청방식 |
| ---------------------------------------------------- | -------- |
| http://covi-plat-vast.beta.covi.co.kr/vast/vast.covi | GET      |



## 3. 요청 변수

| 이름     | 타입    | 설명                                                         | 필수여부              |
| -------- | ------- | ------------------------------------------------------------ | --------------------- |
| type     | String  | 2가지 타입을 지원합니다.<br><font color="blue">dev</font> - 개발버전<br><font color="blue">prod</font> - 운영버전. 개발버전 테스트 완료 후 승인 절차를 걸쳐 승인 완료 후 사용해야 합니다. | <strong>필수</strong> |
| pcode    | String  | 매체사 코드 값을 지정합니다.<br>매체사 코드 값은 담당자에게 문의하세요. | <strong>필수</strong> |
| category | String  | 매체사의 카테고리 코드 값을 지정합니다.                      | <strong>필수</strong> |
| dty      | String  | 디바이스 타입을 지정합니다. (a - Android, i - iOS, w - Web)  | <strong>필수</strong> |
| browser  | Integer | OS 타겟팅을 위한 값을 지정합니다.<br>1 - PC<br>2 - Android<br>3 - iOS | <strong>필수</strong> |
| age      | Integer | 연령을 지정. 정보가 있을시 사용합니다.                       | 선택                  |
| gender   | String  | 성별을 지정. 정보가 있을시 사용합니다.                       | 선택                  |
| adid     | String  | Android(또는 iOS) 모바일 광고 ID 값을 지정합니다.            | 선택                  |
| playtype | String  | 비디오 재생 방법에 따른 Start Tracking Event Url 지정합니다.<br>atp - 자동재생 (Default)<br>ctp - 클릭투플레이 | 선택                  |



## 4. 응답 데이터 포맷

- XML (VAST 3.0)

- 추가 속성 설명

```xml
<VAST version="3.0" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <Ad>
        <InLine>
            ...
            <!-- 1. 네이티브 아이템 -->
            <Extensions>
                <Extension type="native_item">
                    <NativeItem attr="logo"></NativeItem>
                    <NativeItem attr="name"></NativeItem>
                    <NativeItem attr="title"></NativeItem>
                    <NativeItem attr="ad_channel"></NativeItem>
                    <NativeItem attr="ad_identity"></NativeItem>
                    <NativeItem attr="body_copy"></NativeItem>
                    <NativeItem attr="thumbnail"></NativeItem>
                    <NativeItem attr="sub_copy"></NativeItem>
                    <NativeItem attr="landing_button"></NativeItem>
                    <NativeItem attr="landing_title"></NativeItem>
  	            <NativeItem attr="end_card"></NativeItem>
                </Extension>
            
                <!-- 2. 비디오 재생 방법에 따른 URL -->
                <Extension type="play_type">
                    <Tracking event="atp"></Tracking>
                    <Tracking event="ctp"></Tracking>
                </Extension>

                <!-- 3. Viewable Rate -->
                <Extension type="viewable_rate">
                    <Rate>100</Rate>
                </Extension>

                <!-- 4. Video Aspect Ratio -->
                <Extension type="video_aspect_ratio">
                    <VideoAspectRatio>16:9</VideoAspectRatio>
                </Extension>

              	<!-- 5. 캐시슬라이드용 -->
              	<Extension type="cashslide">
                    <ClickThrough></ClickThrough>
                    <ClickTracking></ClickTracking>
                </Extension>
            </Extensions>
        </InLine>
    </Ad>
</VAST>
```

1. 네이티브 아이템

| 이름           | 타입   | 설명                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| logo           | String | 광고주(브랜드) 및 IP사업자 등의 로고 URL                     |
| name           | String | 광고주 및 IP사업자 등의 명칭                                 |
| title          | String | 콘텐츠 제목                                                  |
| ad_channel     | String | 네이티브 광고 상품 지면에 포스팅 되었음을 표기하는 요소. 사용 여부 (Y, N) |
| ad_identity    | String | logo와 name이 광고임을 표기하는 요소. 사용 여부 (Y, N)       |
| body_copy      | String | 콘텐츠에 대한 포스팅 내용                                    |
| thumbnail      | String | 동영상 재생 전 포스터                                        |
| sub_copy       | String | 콘텐츠 제목의 부제 또는 포스팅 내용외 추가 코멘트            |
| landing_button | String | 랜딩 요소 사용 여부 (Y, N)                                   |
| landing_title  | String | 랜딩 제목 (ex: 더알아보기, 이동하기,...)                     |
| end_card       | String | 비디오 재생 완료후 보여주는 Image URL                        |

2. 비디오 재생 방법에 따른 Url

| 이름 | 타입   | 설명                     |
| ---- | ------ | ------------------------ |
| atp  | String | 오토 플레이 트랙킹 URL   |
| ctp  | String | Click To Play 트랙킹 URL |

3. Viewable Rate

| 타입    | 설명                                                         |
| ------- | ------------------------------------------------------------ |
| Integer | 화면 노출 비율 설정<br>(비디오 플레이어가 화면에 해당 비율이상 노출되었을때 Impression 로그 전송 및 재생 가능 조건 설정) |

4. Video Aspect Ratio (비디오 가로세로비)

| 타입   | 설명                                      |
| ------ | ----------------------------------------- |
| String | 비디오 가로세로비 (16:9, 9:16, 4:5, 1:1) |

5. CashSlide용 확장

| 이름          | 타입   | 설명                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| ClickThrough  | String | 사용자가 광고를 클릭할 때 표시할 리소스에 대한 URI를 지정    |
| ClickTracking | String | 사용자가 광고를 클릭할 때 플레이어에서 요청할 추적 리소스를 지정 |


## 5. 호출 샘플

```
http://covi-plat-vast.beta.covi.co.kr/vast/vast.covi?type=dev&pcode=매체사 코드&category=매체사 카테고리 코드&dty=a&playtype=atp&browser=2
```



## 6. 오류 코드 목록

#### E001

| message  | type 값이 정의되지 않았습니다. |
| -------- | ------------------------------ |
| 원인     | type에 대한 정보가 누락된 경우 |
| 해결방법 | type 정보 추가                 |



#### E002

| message  | pcode 값이 정의되지 않았습니다. |
| -------- | ------------------------------- |
| 원인     | pcode에 대한 정보가 누락된 경우 |
| 해결방법 | pcode 정보 추가                 |



#### E003

| message  | 매체사 정보가 올바르지 않습니다. 담당자에게 문의해 보세요. |
| -------- | ---------------------------------------------------------- |
| 원인     | 컨텐츠 서버에 매체사 정보가 등록되지 않았을 경우           |
| 해결방법 | 담당자에게 문의해서 매체사 코드 확인 후 pcode에 적용       |



#### E004

| message  | category 값이 정의되지 않았습니다.        |
| -------- | ----------------------------------------- |
| 원인     | 매체사 category에 대한 정보가 누락된 경우 |
| 해결방법 | 매체사 category 정보 추가                 |



#### E100

| message  | 현재 진행중인 컨텐츠가 없습니다.      |
| -------- | ------------------------------------- |
| 원인     | 현재 진행중인 컨텐츠 소재가 없을 경우 |
| 해결방법 | 담당자에게 문의                       |


