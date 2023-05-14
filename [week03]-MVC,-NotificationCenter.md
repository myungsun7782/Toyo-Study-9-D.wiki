# 📖 MVC, NotificationCenter

Week03 에서는 스토리보드에서 UI컴포넌트들의 액션을 ViewController를 이용해 처리해줬고, Notification Center를 활용해봤습니다. 스터디가 끝난 뒤, 팀원 각자 느낀 점들을 작성했습니다.

<br/>

## ⏳ Time Table
09:00 ~ 09:30 - 👨‍🔬실험 2: ViewController를 View와 Controller로 구분해보기

09:30 ~ 10:20 - 👨‍🔬실험 2에 대한 논의

10:20 ~ 10:50 - 👨‍🔬실험 3: Notification Center 를 활용해 변화 감지하기

10:50 ~ 12:00 - 👨‍🔬실험 3에 대한 논의

<br/>

## 🗒️ 배운 점
### ✅ MVC 패턴
- **정의**
  - 애플에서 기본적으로 지원하는 디자인 패턴
  - `Model + View + Controller`구조의 아키텍처 패턴

- **영역**
  - `Model` : 앱의 데이터와 비즈니스 로직을 갖고 있습니다
  - `View` : 사용자에게 데이터를 보여주거나 UI를 담당합니다.
  - `Controller` : `Model`과 `View`의 중간다리 열할로 `View`로부터 사용자의 action을 받아 Model에게 어떤 작업을 해야하는지 알려주거나, `Model`의 데이터 변화를 `View`에게 전달하여 `View`를 어떻게 업데이트 할지 알려줍니다.


- **대화 방법**
  - `Controller`는 `Model`과 `View`에 직접 지시를 할 수 있지만 `Model`과 `View`는 `Controller`에 직접적으로 알릴 수 없습니다.
![스크린샷 2023-05-14 오후 12 53 51](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/ccf2b8c2-919e-4976-ad58-dc06ed8ef2e2)

<details>
<summary>대화 방법 세부 사항</summary>

- View -> Controller

![스크린샷 2023-05-14 오후 12 54 29](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/a17e2cb4-9f5a-48a4-96fd-84ffafdb6095)
- Controller는 View에서 발생할 수 있는 action에 대한 target을 만들어둡니다.
    - View에서 유저의 action이 발생할 경우 Controller에 있는 target이 이를 받아들이고 작업을 수행합니다.

- Model → Controller

![스크린샷 2023-05-14 오후 12 55 19](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/8c432ad0-80af-498e-af5d-28e2afee2e80)
- `Model`은 `Observer` 패턴의 **`Notification`**과 **`KVO`**(`Key Value Observation`)를 통해 `Controller`에게 알립니다.
    - `Notification`과 `KVO`는 일을 수행하는 객체(publisher)가 진행하던 작업이 끝나면 자신들을 구독 중인 객체들(`subscribers`)에게 신호를 보내는 방식입니다.
    - 간단하게 설명하자면, 작업이 완료됐을 때 라디오 센터에서 전파를 보내는 것처럼 `Controller`에게 신호를 보내는 것입니다.

</details>

- **장점**
    - 다른 패턴에 비해 코드량이 적습니다.
    - 애플에서 기본적으로 지원하고 있는 패턴이기 때문에 **쉽게 접근**할 수 있습니다.
    - 많은 개발자들에게 친숙한 패턴이기 때문에 개발자들이 쉽게 유지보수 할 수 있습니다.
    - 개발 속도가 빠르기 때문에 아키텍처가 중요하지 않을 때 사용하거나 규모가 작은 프로젝트에서 사용하기 좋습니다.

- **단점**

![스크린샷 2023-05-14 오후 1 03 29](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/dfff7a4d-95d1-40d6-81d1-91acee81f005)
- 우선 위의 사진과 같이 `View`와 `Controller`가 너무 **밀접하게** 연결되어 있습니다.
- `ViewController`에서 볼 수 있듯이, `View`와 `Controller`가 붙어 있으며, `Controller`가 `View`의 `Life Cycle`까지 관리하기 때문에 `View`와 `Controller`를 분리하기 어렵습니다.
- 이렇게 되면 재사용성이 떨어지고, 유닛 테스트를 진행하기 힘들어집니다.
- 또한 대부분의 코드가 `Controller`에 **밀집될 수 있습니다**.
- `Life Cycle` 관리 뿐만아니라, `delegate`나 `datasource` 관리, 네트워크 요청, DB에 데이터 요청 등 많은 코드가 `Controller`에 작성되면 `Controller`의 크기는 비대해지고 내부 구조는 복잡해지게 됩니다.
- 이런 상황을 비유해 많은 사람들이 `Massive View Controller`라고 부르기도 합다.
- 이렇게 복잡해진 코드는 프로젝트 규모가 커질수록 유지보수하기 힘들게 만듭니다.
- [참고 - 동영상](https://www.edwith.org/swiftapp/lecture/26620?isDesc=false)

### ✅ NotificationCenter
- `NotificationCenter`는 "발송한 객체"와 "수신 대상 객체" 간의 메시지 전달 시스템을 구현하는 데 사용되는 클래스입니다. 
  - text
  - text
- `addObserver(_:selector:name:object:) method`
  - 이벤트를 수신 대상 객체에 등록함
- `post(name:object:) method`
  - 이벤트를 발생
- 
- `object parameter`
  - `object` 매개변수는 이벤트의 발송 객체를 지정하는 역할을 합니다. 이 값을 `nil`로 지정하면 모든 객체로부터 이벤트를 수신할 수 있습니다. 하지만, 발송 객체를 지정하면 해당 객체에서만 발생한 이벤트를 수신할 수 있습니다. 따라서 `object` 매개변수는 이벤트 수신의 범위를 제한하는 데 사용할 수 있습니다.
  - `object` 파라미터에 등록 가능한 것은 `NSObject` 클래스나 `NSObjec` 클래스를 상속하는 클래스의 인스턴스입니다.
  - `object`에는 특정 객체 `userInfo`라는 키-값 쌍 데이터를 함께 보낼 수 있습니다.
  - `addObserver`에서의 `object` 매개변수는 옵저버가 관찰할 객체를 지정하는 역할을 하고, `post`에서의 `object` 매개변수는 `Notification`에 추가적인 정보를 담아 전송할 객체를 지정하는 역할을 합니다.
- [참고](참고링크)

### ✅ IBAction, IBOulet
- 역할
  - 이 둘의 역할은 `StoryBoard`와의 연결고리를 담당합니다. 변수나 함수를 정의할 때 앞에 `@IBAction` 또는 `@IBOulet` 키워드를 통해 `StoryBoard`에서 버튼이나 레이블같은 컴포넌트와 연결이 가능하다.
  - `IBAction`은 `Event`가 일어난 경우 호출되는 `Action`을 정의해둔 것이고, `IBOutlet`은 값에 접근하기 위한 변수라고 보면 편할 것 같습니다.

- 정의
  - 일단, `Action`과 `Outlet`은 어느 정도 의미가 짐작이 됩니다. 말 그대로 `Action`은 입력이 들어왔을때 어떤 행동을 할 지를 나타내고 `Outlet`은 데이터를 가져오는 것입니다. 앞에 있는 `IB`는 `Interface Builder`의 약자입니다. 즉, `IBAction`은 `Interface Builder`를 통해 받아온 정보로 `Action`을 수행하겠다는 의미입니다.

### ✅ Title1
- small title
  - text
  - text

- small title
  - text
  - text

- [참고](참고링크)


<br/>

## 💭 느낀 점
### Mary
- MVC 패턴이 실제로 어떻게 적용되는지 같이 보고, 논의하는 시간을 가져서 좋았습니다. Model, View, Controller의 소통 방식을 직접 코드를 보며 정리해보니 이해가 더 잘 되었습니다.
- Notification을 직접 구현해보면서 메서드 활용 방법을 알 수 있었고, Notification의 장단점에 대해 팀원들, 서포터즈분과 정리하는 시간을 가져 개념 이해에 많은 도움이 되었던 것 같습니다.

### myungsun
- 예전에 MVC 디자인 패턴에 관해 공부한 적이 있어서, 조금 수월할 것 같았지만, 팀원들에게 설명해주면서 MVC에 대한 이해가 완전한 것이 아니라고 느꼈습니다. 그래서 개인적으로 다시 MVC에 대한 개념을 복습하고, 이번 프로젝트에서 어떻게 적용할지 다시 생각해봐야겠다고 느꼈습니다.
- NotificationCenter에 대해 같이 이야기해봄으로써 어떻게 사용해야 하는 지 감이 조금 잡히는 거 같습니다. 특히, Gundy(건디)가 NotificationCenter의 예제 코드를 보여주면서 설명해줘서 ‘컴파일 시 구독이 잘 되고 있는지, 올바르게 userInfo의 value를 받아오는지 체크가 불가능하다’ 라는 단점이 이해가 잘 됐습니다.
- 이번 스터디 시간에도 어떤 개념에 대해 팀원들에게 설명을 함으로써 제가 기존에 알고 있던 개념을 다시 다잡을 수 있었고, 현재 내가 모르는 개념이 어떤 것인지도 알 수 있었습니다.

### Karen :otter: 
- `MVC`패턴에 대해 완벽하게 이해를 하지 못한 것 같습니다. 특히 구분을 명확하게 짓는다는 것이 가장 큰 어려움인 것 같습니다. 스토리보드를 `View`로 보는게 맞을지 `ViewController`로 보는 것이 맞는지도 결론이 쉽게 나지 않는 것 같습니다.
- 금요일 '스터디 스크럼' 때 'mungsun'이 실험 1의 예시를 들어가면서 설명해주셨던 부분이 큰 도움이 된 것 같습니다.
- 분명 설명을 들을 때는 이해했다고 생각되어졌는데 막상 설명하려고 하니 아무것도 생각나지 않는 것을 보면 완벽하게 이해하지 못한 것 같습니다. `mungsun`이 한 번 설명해 달라고 했을 때 어영 부영 이해했다고 착각하지 않고, 현재 이해 상태를 다시 한번 더 체크할 수 있는 기회라 좋은 것 같습니다.

### Kyungmin

- 데이터를 전달하는 방법의 장단점을 비교할 수 있었습니다.
- Notification Center의 어느정도 이해를 할 수 있었습니다.
- 스토리보드에서 UI컴포넌트 들과 뷰컨트롤러 사이의 소통이 어떻게 이뤄지는지 알 수 있었습니다.