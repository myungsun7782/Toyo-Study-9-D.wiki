# 📖 UML(Unified Modeling Language)

Week05 에서는 `class diagram`과 `sequence diagram`의 개념에 대해 논의해봤습니다. 그리고 다이어그램을 참고하여 직접 타입을 코드로 구현 해봤습니다. 스터디가 끝난 후, 팀원들과 같이 스터디내용을 정리했고, 각자 느낌점을 작성했습니다.

<br/>

## ⏳ Time Table

09:00 ~ 09:30 - `class diagram`과 `sequence diagram`의 개념에 대해 논의

09:30 ~ 09:50 - 👨‍🔬실험 1: 다이어그램을 보고 타입간의 관계 파악

09:50 ~ 10:30 - 👨‍🔬실험 1: pair programing형식으로 코드 구현

10:30 ~ 11:10 - 👨‍🔬실험 1: 구현한 코드를 바탕으로 인스턴스 생성 및 메서드 호출

<br/>

## 🗒️ 배운 점

### ✅ UML(Unified Modeling Language)
<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/25dea96d-6631-4ef1-8e87-de8a5d6122ce" width = ""/>

- 이번 스터디 에서는 여러가지 다이어그램 중 구조 다이어그램에서 클래스 다이어그램 과 행위 다이어그램에서 시퀀스 다이어그램에 대해 논의하고 공부했습니다. 

#### ⭐️클래스 다이어그램
- 1️⃣ 타입명시
  - 타입의 이름 위나, 옆에 `<< >>`안에 명시 해줌
  - `<<class>>`, `<<enum>>`, `<<protocol>>`
- 2️⃣ swift 접근제한자
    | 기호  | 의미 |
    | :--------: | :--------: | 
    |     +      |     public     |
    |     -      |     private    |
    |     #      |     internal   |
    |     밑줄(_) |     static     |
  - `internal`
    - 접근 제한자를 명시하지 않은 경우의 기본값(in swift)
    - 동일한 모듈 내의 다른 요소들에게 접근 가능
    - 모듈 외부에서는 접근할 수 없고, 다른 모듈에서 접근하려면 `public`으로 선언
  - `public`
    - 어떤 모듈에서든 접근 가능
    - 다른 모듈에서 상속하고 재정의(override)가능
    - `public`으로 선언된 클래스의 멤버들은 기본적으로 `internal`이고, 필요한 경우 멤버에 대해 `public`접근 제한자를 명시적으로 선언해줘야함
  - `static`
    - 멤버를 선언하는 키워드 
    - 타입 메서드, 타입 프로퍼티를 정의할때 사용  
    - 재정의 불가능
    - `class` 키워드를 사용하면 서브클래스에서 재정의할 수 있음

- 3️⃣ 클래스 다이어그램 관계

| 관계  | 의미 | 기호 |
| :--------: |-| :--------: |
|Association(연관 관계)|- 다른 객체의 참조를 가지는 인스턴스 변수를 가지고 있을 때|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/1291d0df-1584-4422-8f30-1e9f9a3b1d48" width = ""/> |
|Dependency(의존 관계)|- 한 클래스가 다른 클래스를 참조하는 관계<br>- 한 클래스의 내부 프로퍼티에 저장하지 않고 사용하는 관계 (하나의 타입이 다른 타입내의 `parameter` 또는 `return value`일때)|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/142de438-cca5-46cd-94fc-fed1c5495cf1" width = ""/> |
|Generalization(일반화 관계)|- 상속을 나타내는 관계<br>- 한 클래스가 다른 클래스를 포함하는 상위 개념일 때|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/88d9ea5a-7592-4fdc-93fa-4ef2706e97e5" width = ""/>|
|Realization(실체화 관계)|- 프로토콜의 구현을 나타내는 관계<br>|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/b76da096-467b-487e-b211-eec3d17a1c2d" width = ""/> |
|Aggregation(집합 관계)|- 클래스 사이에서 전체 또는 부분 같은 관계<br>- 한 클래스가 다른 클래스를 내부 프로퍼티로 가지고 있지만 라이프 타임이 독립적인 관계|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/15049802-4e1e-4294-8db2-45d15b251e70" width = ""/> |
|Composition(합성 관계)|- 클래스 사이에서 전체 또는 부분 같은 관계<br>- 한 클래스가 다른 클래스를 직접 생성하고 내부 프로퍼티에 할당하여 가지고 있어 라이프 타임이 종속적인 관계|<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/74167204/684868df-43e9-4294-8975-f265f44e9da8" width = ""/> |

#### 🔃Automatic Initializer Inheritance
- 서브클래스는 기본적으로 슈퍼클래스의 이니셜라이저를 상속받지 않습니다.
- 그러나 다음과 같은 조건 충족되면 슈퍼클래스의 이니셜라이저가 자동으로 상속됩니다. 
  - 서브클래스가 지정 이니셜라이저를 정의하지 않는 경우, 모든 슈퍼클래스의 지정 이니셜라이저를 자동으로 상속받습니다.
  - 서브클래스가 슈퍼클래스의 모든 지정 이니셜라이저를 구현한다면 (위의 방식으로 상속받거나, 사용자가 정의한 경우), 서브클래스는 슈퍼클래스의 모든 편의 이니셜라이저도 자동으로 상속받습니다.

#### 🕒시퀀스 다이어그램
| 유 형  | 의 미 | 그 림 |
| :--------: |-| :--------: |
| 객체와 생명선(Lifeline)    | 객체(활동 주체)는 직사각형으로 표현<br>라이프라인은 객체에서 이어지는 점선으로 표현<br>점선은 위에서 아래로 갈수록 시간의 경과를 의미<br>  |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/3abffaa7-8224-4f27-98b4-aefdb4e94d7a" width = "150"/>|
| 활성 박스(Activation Box)    |aka. 활성(Activation) <br>생명선상에서 길다란 직사각형으로 표현 <br> 현재 객체가 어떤 활동을 하고 있음을 의미  |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/5ffe9a89-c767-48df-9580-e910e30113fb" width = "150"/>|
| 메시지(Message)    | 메시지는 인스턴스 간 주고 받은 데이터로, 일반적으로 요청과 응답을 표현    | 아래표 참고    |


- 메시지(Message)
    - 메시지는 인스턴스 간 주고 받은 데이터로, 일반적으로 요청과 응답을 표현

| 유 형 | 의  미 | 그  림 |
| :--------: |-| :--------: |
| 동기 메시지(Synchronous message)    | 메시지 전송 객체가 계속하기 전까지 동기 메시지에 대한 응답을 기다림.<br> 프로그램 내 일반적인 함수 호출과 동일한 동작 방식의 메시지를 표현    |![스크린샷 2023-05-28 오전 2 22 04](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/b0a3b66f-1c33-4372-89a1-428437d0ec95)|
| 비동기 메시지(Async message)     | 메시지 전송 객체가 계속하기 전까지 응답을 요구하기 않는 메시지.<br>전송 객체의 호출만을 표시.<br>보통 개별 쓰레드 간의 통신 및 새 쓰레드의 생성에 사용     |![스크린샷 2023-05-28 오전 2 22 19](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/af998e5e-e8dd-4840-84c3-f088c118ebdc)|
| 자체 메시지(Self message)     |자신에게 보낸 메시지, 결과로 생성된 실행 발생이 전송 실행 위에 나타남.   |![스크린샷 2023-05-28 오전 2 22 30](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/8ecb2781-4d66-4ff2-bb18-a1ab79084bcf)|
| 반환 메시지(Reply/Return message)     | 이전 호출의 반환을 기다리는 객체에게 다시 반환되는 메시지    |![스크린샷 2023-05-28 오전 2 22 38](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/af655f2f-b5d0-48b1-abb6-4cefb715ac9e)|
|가드 | | ![스크린샷 2023-05-28 오전 2 22 50](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/bbe4653c-bede-40f9-a546-87899bdda2eb) |

- 프래그먼트(Fragment)
    - 시퀀스 다이어그램에서 범위를 명시하기 위한 표현
    - 여러 생명선과 활성을 포괄적으로 감싸는 박스형태로 표현되며, 반복이나 대안 등 설정 가능

| 유 형| 그 림 |
| :--------: | :--------: |
|옵션(Option)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/fd3a0681-4d6b-4740-9104-0edf2df5fcc1" width = "450"/>| 
| 반복(Loop)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/bed5baa0-6943-470c-90e3-59758c010fd0" width = "450"/>| 
| 대안(Alternative)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/6b8001c3-891f-4b26-957d-b3381ab4b84b" width = "450"/>| 
| 병렬(Parallel)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/27de7132-cfbc-4c0c-a455-9b3301cda010" width = "450"/>| 

#### ✅ 참고 링크
- [블로그 - 클래스 다이어그램 접근제한자](https://rldd.tistory.com/m/365)
- [블로그 - 클래스 다이어그램 관계](https://zdodev.github.io/uml/swift/UML-Class-Diagram/)
- [블로그 - 시퀀스 다이어그램](https://lxxyeon.tistory.com/89)
- [IT위키 - 시퀀스 다이어그램](https://itwiki.kr/w/시퀀스_다이어그램)
- [Apple Docs🍎: initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/#Automatic-Initializer-Inheritance)

<br/>

## 💭 느낀 점

### Mary
- 시퀀스 다이어그램에 대해 알게되어 좋았습니다.
- 팀원들과 클래스 다이어그램을 같이 해석해봄으로써 의존과 연관 관계에 대해 헷갈렸던 부분들을 정리할 수 있었습니다.
- 예시 UML을 보면서 직접 구현해보려고하니 이해가 안되는 부분들이 일부 있었고, 그에 대한 논의를 오랜시간동안 했던 것 같습니다.
  이러한 상황을 피하기위해서는 앞으로 UML을 그릴 때 어떻게 하면 읽는 사람이 이해하기 쉬운지를 많이 고민해서 작성해야할 것 같습니다.

### myungsun


### Karen 🦦
- UML의 종류를 클래스다이어그램 한 가지뿐이 알지 못했는데 스터디원분들 덕분에 시퀀스다이어그램도 알게 되고 종류가 여러가지가 있다는 것을 알게되었습니다.
- 처음 금주의 실험을 봤을때는 이해가 되지 않았는데 스터디원분들과 같이 이야기하면서 진행해보니 이해하기가 한결 수월했던것 같습니다.
- 스터디원분들 덕분에 놓치고 갈 수 있었던 부분도 캐치해서 심도있게 공부한 것 같습니다.
- 스터디 시간이 남아서 별도로 세그뷰로 데이터 넘기는 방법도 설명해주셔서 감사합니다.(to 경민~)

### Kyungmin 🐼
- 항상 다이어그램을 제대로 공부한 적이 없었는데 다이어그램을 소통을 위한 언어라고 생각하고나니 좀 더 심도 있게 공부할 수 있었습니다.
- 클래스 다이어그램에서 연관관계와 의존관계에대해 모호한 부분이 있었는데 개념이 좀 더 명확해졌습니다.
- 시퀀스 다이어그램에 대해 좀 더 자세히 공부할 수 있었습니다.
- 혼자 공부할때에 비해 스터디를 함으로써 놓치기 쉬운 부분을 꼼꼼히 공부하고 있습니다.