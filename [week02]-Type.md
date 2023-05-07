# 📖 Type

Week02 에서는 비슷한 요소(상수, 변수, 함수)들을 추상화해 타입을 정의해보고, 객체지향적 관점에서 인스턴스가 서로 상호작용을 할 수 있도록 해보았습니다. 스터디가 끝난 뒤, 팀원 각자 느낀 점들을 작성했습니다.

<br/>

## ⏳ Time Table
09:10 ~ 10:00 - Step 01 학습

10:00 ~ 11:00 - Step 01 예제 코드 리뷰

11:00 ~ 12:00 - Step 02 학습

12:00 ~ 12:30 - Step 02 예제 코드 리뷰

<br/>

## 🗒️ 배운 점
### ✅ Struct, Class 선택 
![](https://hackmd.io/_uploads/HyrsaPmEh.png)
- 구조체를 default로 사용
- Objective-C 와 상호 운용성이 필요할 경우 클래스를 사용
- 데이터의 identity를 제어해야 하는 경우 클래스를 사용
  - identity: 참조하는 주소값이라고 생각하면 쉬움
  - ex. Person type의 mary 라는 인스턴스의 몸무게를 변경하고 싶을 때, struct로 선언하고 몸무게를 변경해주면, 이름은 똑같지만 몸무게는 다른 새로운 mary가 생성됨
- 공통 동작이 있다면 구조체와 프로토콜을 이용

- [참고](https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes)

### ✅ Class의 default initializers
- class는 initializer 를 제공하지 않는다 (X)
- class는 memeber-wise initializer 를 제공하지 않는다 (O)
- class와 structure의 모든 프로퍼티가 기본값으로 초기화되어있을 때, default initializer는 기본값으로 설정된 새 인스턴스를 만든다
``` swift
class ShoppingListItem {
    var name: String?
    var quantity = 1
    var purchased = false
}
var item = ShoppingListItem()
```
- 위 예제에서는 `ShoppingListItem`클래스의 default initializer를 사용하여 새 인스턴스를 만든다.
- `name` 프로퍼티는 Optional String 타입이므로 코드에 초기값이 작성되지 않더라도 `nil`을 자동으로 받는다. 
- [참고](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization#Default-Initializers)

### ✅ Struct, Class 타입 내 작성 순서
swift 공식 문서의 예시에 따르면 다음과 같은 순서로 작성한다.
1. 프로퍼티
2. init
3. 메서드
- [참고](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization#Optional-Property-Types)

### ✅ Collection 타입의 indices 프로퍼티
- 정의
  `var indices: Self.Indices { get }`
- 사용 예시
  - `productsList`에 subscript를 이용하여 접근하기 전에, index number가 유효한지 확인하는 코드
``` swift
let productsList: [Product] = [.ballPointPen, .tumbler, .diary, .ecoBag, .mug, .hoodie]
private func isValidProductsNumber(_ number: Int) -> Bool {
    if productsList.indices.contains(number) {
        return true
    }
    return false
}
```
- [참고](https://developer.apple.com/documentation/swift/collection/indices-swift.property-9kkbf)

### ✅ CustomStringConvertible 프로토콜
- 정의
  - `protocol CustomStringConvertible`
  - 이 프로토콜을 따르는 타입은 사용자 정의에 따른 텍스트 출력이 가능
- 사용 방법
  - 프로토콜 채택 후, `description`프로퍼티를 통해 출력 방식을 설정하면 됨 
- 사용 예시
``` swift
enum Product: CustomStringConvertible {
    case ballPointPen
    case tumbler
    
    var description: String {
        switch self {
        case .ballPointPen:
            return "볼펜"
        case .tumbler:
            return "텀블러"
        }
    }
}
print(Product.tumbler)
// prints "텀블러"
```
- [참고](https://developer.apple.com/documentation/swift/customstringconvertible)

### ✅ main.swift 파일이 존재해야하는 이유
- 실행 파일을 만들기 위해 컴파일할 때 파일이나 모듈로 어떻게 구성되는지에 관계 없이 top-level 진입 점을 표시하는 다음 접근법 중 하나를 이용한다.
  - main attribute
  - NSApplicationMain attribute
  - UIApplicationMain attribute
  - main.swift 파일
  - top-level 실행 코드를 포함하는 파일
- `Expressions are not allowed at top level` error
  - top-level 코드를 포함하는 파일이 아닌 파일에서 실행을 시켜주면 나타나는 에러
  - 모든 파일에서 top-level 코드가 허용되어 있으면 프로그램의 시작 위치를 결정하는 것이 어렵기 때문에 위와 같은 규칙이 생성된 것으로 보임
- [참고](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/declarations/#Top-Level-Code)


<br/>

## 💭 느낀 점
### Mary
- 한정된 스터디 시간으로 인해 기능분리 및 가독성에 많이 신경쓰지 못하고 구현했던 것 같아 아쉬웠습니다.
- 구현한 코드를 다른 스터디원에게 설명하면서 잘못 알았던 개념을 정리할 수 있어 좋았습니다.
- 서포터즈가 있어서 궁금한 것들을 바로바로 여쭤볼 수 있어 좋았습니다. 서포터즈분이 답변도 이해하기 쉽게 말씀해주시고 참고 자료도 공유해주셔서 공부에 많은 도움이 되었습니다.

### myungsun
- 이번 주 스터디에도 다른 팀원들의 코드를 보고 이야기를 해보니, 정말 많은 것을 얻어갈 수 있는 시간이었습니다. 저는 A 방법을 생각했는데, 다른 팀원들은 B, C, D 방법을 생각해서 코드에 적용한 것을 보고 ‘아 저렇게도 코드를 작성할 수 있겠구나!’라는 생각이 많이 들었습니다. 그리고 제가 생각했을 때 A라는 기능을 더 나눌 수 없다고 생각했는데, 다른 팀원은 해당 기능을 나눠서 코드를 작성한 것을 보고, 다음에는 나도 꼭 기능 분리에 더 신경 써서 코드를 작성해야겠다고 느꼈습니다. 

### Karen :otter: 
- 아직 구조체와 클래스로 명확하게 설계하거나 이해를 하지 못해서 결국 시간안에 구현하지 못한것이 많이 아쉬웠습니다.
- 다른 세 분의 코드를 보면서 배운 점이 정말 많은 것 같습니다. 특히나 아직은 코드를 보고 나서 바로 이해를 하지는 못하지만 세 분 모두 설명을 잘 해주셔서 이해하는데 한결 수월함을 느꼈습니다. 그리고 새롭게 알게 된 함수나 방법등을 통해 배운점이 많은 것 같습니다.
- 기억력이 좋지 못하다는 것을 다시 한 번 깨닳은 순간이었습니다. 저번 주에 제가 작성했던 코드에서 사용했던 "enumerated" 어디서 본 것 같은데 잘 모르겠다 생각되어져서 mungsun에게 질문을 했습니다. 아무래도 복습을 소홀히 하고 해당 함수에 대해 완벽하게 숙지를 한 상태로 넘어가지 않아서 발생되어진 상황인 것 같습니다. 그리고 심지어 저번주 학습내용과 이어지는지 모르고 코드 리뷰할 때 스터디원분들 대화하시는것을 듣고 알게되었습니다.(반성하고 정신 좀 차려야 될 것 같습니다.)

### Kyungmin
- 요구사항만을 만족하는 코드를 짜려고 하는데에 비해 팀원 들은 코드의 완성도적인 부분이나 추가적인 기능을 구현해보려는 모습을 배울 수 있어 좋았습니다.
- 원하는 기능을 구현하는데에 있어, 좀 더 편리한 프로토콜을 알게되어 좀 더 간결하고 명확한 코드를 짤 수 있는 방법을 알게됐습니다.
- 팀원들의 코드를 보고 전혀 다른 방법으로도 구현할 수 있다는 사실을 알게되고, 코드를 구현할때 드는 생각이나 시야가 넓혀 지는 것을 느꼈습니다.

