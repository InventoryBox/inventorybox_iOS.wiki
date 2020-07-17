[Kakao Developer 시작하기](https://developers.kakao.com/docs/latest/ko/getting-started/app) 문서를 보면서 따라하였다.

키워드로 특정 장소 정보를 조회하거나, 좌표를 주소 또는 행정구역으로 변환하는 등 장소에 대한 정보를 제공하는 카카오 Local API를 사용하였다.

먼저,  AppDelegate에 카카오 SDK를 등록한다.

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        
  // 카카오 SDK 등록
  KakaoSDKCommon.shared.initSDK(appKey: "") 
  return true
}
```

그 후, 카카오 문서를 읽으며, 데이터 모델을 만든다. 여기서 모델의 타입이나 옵셔널 처리가 하나라도 틀릴 경우, 통신오류가 뜨기 때문에 조심해아한다.

```swift
import Foundation

// MARK: - KaKaoLocalService
struct KaKaoLocalData: Codable {
    let documents: [Document]
    let meta: Meta
}

// MARK: - Document
struct Document: Codable {
    let address: Address?
    let addressName, addressType: String
    let roadAddress: RoadAddress?
    let x, y: String

    enum CodingKeys: String, CodingKey {
        case address
        case addressName = "address_name"
        case addressType = "address_type"
        case roadAddress = "road_address"
        case x, y
    }
}
// 이하 생략 
// 더보고싶으면 코드에 있습니당
```

마지막으로 통신서비스를 만들어준다. 여기서 url에 query문을 넣는 것 때문에 url Type으로 변환하는 점에서 어려움을 겪었다. 아래와 같이 Alamofire의 request함수의 encoding변수를 사용해주어야한다. ⭐️ 이거중요.. 이거때매 멘붕이었음 쿼리문으로 보낼때는 encoding을 query문으로 해주기!

```swift
let parameter: Parameters =  
[ "query": "\(query)" ]
        
let dataRequest = Alamofire.request(APIConstants.kakaoURL, method: .get, parameters: parameter, encoding: URLEncoding.queryString, headers: header)
        
```
