# 📖 View State Method

Week04 에서는 `View Life Cycle`과 관련된 메서드가 언제, 어떤 상황에서 호출 되는지 이야기하고, 화면 전환 방식 중 하나인 `Segue`에 대해서 알아봤습니다. 스터디가 끝난 뒤, 팀원 각자 느낀 점들을 작성했습니다.

<br/>

## ⏳ Time Table

09:00 ~ 09:50 - 👨‍🔬실험 1: `ViewController` 전환 시 호출되는 `Life Cycle` 관련 메서드를 확인해보기

09:50 ~ 10:30 - 👨‍🔬실험 1에 대한 논의

10:30 ~ 11:20 - 👨‍🔬실험 2: `Singleton Pattern`을 활용해 다수의 `ViewController`에서 하나의 정보를 공유해보기

11:20 ~ 12:00 - 👨‍🔬실험 2에 대한 논의

<br/>

## 🗒️ 배운 점

### ✅ 앱이 실행 됐을 때 ViewController 인스턴스가 생성되는 과정

#### 1. Instantiation

- `ViewController`의 인스턴스는 `storyboard` 파일이 로드될 때 생성된다. 
- 이는 앱이 처음 시작할 때, 혹은 다른 `ViewController`에서 `Storyboard`를 통해 새로운 `ViewController`를 로드할 때 발생한다.
- 코드를 통해 직접 `ViewController`의 인스턴스를 생성할 수도 있다.

#### 2. Initialization

- `ViewController`의 인스턴스화 후에, `ViewController`의 초기화 메서드인 `init?(coder:)` 또는 `init(nibName:bundle:)` 이 호출된다.
- 이 단계에서 ViewController는 필요한 데이터 구조를 설정하고 초기 상태를 설정한다.

#### 3. View Loading 

- `ViewController`는 처음으로 뷰가 필요할 때 `loadView()` 메서드를 호출하여 뷰 계층을 로드하고, 그 후에는 `viewDidLoad()` 메서드를 호출한다.
- `viewDidLoad()`는 메모리에 뷰가 로드되었음을 알리는 메서드로 이 단계에서 뷰와 관련된 추가 설정을 할 수 있다.

`ViewController`의 `Instantiation`와 `Initialization`는 뷰 계층의 로드 전에 이루어지며, 이 후에 다른 생명주기 이벤트(`loadView`, `viewDidLoad`, `viewWillAppear`, `viewDidAppear`, `viewWillDisappear`, `viewDidDisappear`) 가 순차적으로 발생한다. 이러한 이벤트들은 `ViewController`의 뷰가 화면에 표시되거나 사라질 때마다 호출되므로, ViewController의 인스턴스가 메모리에서 완전히 제거되기 전까지는 여러 번 발생할 수 있다. 

그리고 특히, 주의해야 할 점이 `viewDidLoad` 같은 경우에는 **무조건 딱 한 번 호출된다고 단정 지을 수 없다.** 만약, `ViewController` 인스턴스가 메모리에서 완전히 해제된 다음에, 다시 생성돼서 메모리에 할당된다면 `viewDidLoad`는 한 번 더 호출이 된다.

### ✅ View State Method 

<img src="https://github.com/myungsun7782/TIL/assets/74762699/f886a4bf-fb94-4268-a7e4-aa104e00a926" width="500" height="500" />

#### LoadView

> `Controller`가 관리하는 `View`를 생성

- `ViewController`가 관리하는 `View`를 생성한다. 
- 이 메서드를 직접 호출해서는 안된다. 
- `ViewController`는 `View` 프로퍼티를 요청했지만 현재 `nil`인 경우 이 메서드를 호출한다.
- 이 메서드는 `View`를 로드하거나 생성한 후 `View` 프로퍼티에 할당한다.
- 만약 `ViewController`와 연결된 `nib` 파일이 존재하는 경우 이 메서드는 `nib` 파일에서 뷰를 로드한다. `ViewController`가 `Storyboard`에서 인스턴스화되었거나, `init(nibName:bundle:)` 메서드를 사용하여 명시적으로 `nib` 파일을 할당했거나, `iOS`가 앱 번들에서 `ViewController`의 클래스 이름을 기반으로 하는 이름의 `nib` 파일을 찾은 경우 `nibName` 프로퍼티가 `nil`이 아닌 값을 반환하면 `ViewController`에 연결된 `nib` 파일이 존재한다는 뜻이다. 반대로, `ViewController`에 연결된 `nib` 파일이 없는 경우 이 메서드는 대신 `UIView` 인스턴스를 생성한다.
- 만약 인터페이스 빌더를 사용하여 뷰를 생성하고 `ViewController`를 초기화하는 경우 이 메서드를 재정의해서는 안 된다.
- 이 메서드를 재정의하여 `View`를 수동으로 만들 수 있다. 그렇게 하려면 뷰 계층 구조의 루트 뷰를 뷰 프로퍼티에 할당합니다. 생성하는 뷰는 고유한 인스턴스여야 하며 다른 `ViewController` 인스턴스와 공유해서는 안 된다.
- 추가적으로 이 메서드의 사용자 지정 구현은 `super`를 호출해서는 안 됩니다.
- View에 추가적인 초기화를 하려면 `viewDidLoad()` 메서드에서 수행해야 한다.

#### viewDidLoad

> `Controller`의 `View`가 메모리에 로드된 후에 불려진다.

- 이 메서드는 `ViewController`가 뷰 계층 구조를 메모리에 로드한 후에 호출된다. 이 메서드는 뷰 계층 구조가 `nib` 파일에서 로드되었는지 또는 `loadView()` 메서드에서 프로그래밍 방식으로 생성되었는지에 관계없이 호출됩니다. 일반적으로 이 메서드를 재정의하여 `nib` 파일에서 로드된 뷰에 대한 추가 초기화를 수행합니다.
- 서버로 부터 데이터를 가져오는 메서드를 `viewDidLoad`에 정의할 수 있다.
- View에 대한 추가적인 커스터마이징 하는 메서드를 `viewDidLoad`에 정의할 수 있다.

#### viewWillAppear

> `ViewController`에게 `View`가 뷰 계층 구조에 추가될 예정임을 알린다.

- 이 메서드는 `ViewController`의 뷰가 뷰 계층 구조에 추가되기 전과 뷰를 표시하기 위한 애니메이션이 구성되기 전에 호출된다. 
- 이 메서드를 재정의하여 뷰 표시와 관련된 사용자 지정 작업을 수행할 수 있습니다. 예를 들어 이 메서드를 사용하여 표시되는 뷰의 방향 또는 스타일에 맞게 상태 표시줄의 방향 또는 스타일을 변경할 수 있습니다. 이 메서드를 재정의하는 경우 구현의 특정 지점에서 `super`를 호출해야 한다.
- 다른 앱에서 다시 전환할 때 애플리케이션이 포그라운드에 배치되는 컨텍스트가 아니라 자신의 애플리케이션에서 진행되는 컨텍스트에서 `viewWillAppear` 메서드를 사용해야 한다. 즉, 다른 앱에서 다시 전환하여 앱이 포그라운드로 왔을 때는 호출되지 않는다.
- `ViewController`가 `popover`(예를 들면, `Alert` 창) 내부의 `ViewController`에 의해 제시된 경우, present된 `ViewController`가 해제된 후에는 이 메서드가 제시된 뷰 컨트롤러에서 호출되지 않습니다.

#### ViewDidAppear

> `ViewController`에 `View`가 뷰 계층 구조에 추가되었음을 알린다.

- 이 메서드를 재정의하여 뷰 표시와 관련된 추가 작업을 수행할 수 있다.
- 이 메서드를 재정의하는 경우 구현의 어느 시점에서 `super`를 호출해야 합니다.
- `ViewController`가 `popover`(예를 들면, `Alert` 창) 내부의 `ViewController`에 의해 제시된 경우, present된 `ViewController`가 해제된 후에는 이 메서드가 제시된 뷰 컨트롤러에서 호출되지 않습니다.

#### ViewWillDisappear

> `ViewController`에 `View`가 뷰 계층 구조에서 제거될 예정임을 알립니다.

- 이 메서드는 뷰 계층 구조에서 뷰가 제거될 때 호출된다. 
- 이 메서드는 뷰가 실제로 제거되기 전과 애니메이션이 구성되기 전에 호출된다.
- `Subclasses`는 이 메서드를 재정의하여 편집 변경 내용을 커밋하거나, 뷰의 첫 번째 응답자 상태를 해제하거나, 기타 관련 작업을 수행하는 데 사용할 수 있다. 예를 들어, 이 메서드를 사용하여 뷰를 처음 표시할 때 `viewDidAppear(_:)` 메서드에서 수행한 상태 표시줄의 방향 또는 스타일 변경을 되돌릴 수 있다.
- 이 메서드를 재정의하는 경우 구현의 어느 시점에서 `super`를 호출해야 합니다.

#### ViewDidDisappear

> `ViewController`에 `View`가 뷰 계층 구조에서 제거되었음을 알린다.

- 이 메서드를 재정의하여 뷰를 `dismissing`하거나 `hiding` 하는 것과 관련된 추가 작업을 수행할 수 있습니다. 이 메서드를 재정의하는 경우 구현의 어느 시점에서 `super`를 호출해야 한다.

### ✅ prepare(for:sender:)

> `ViewController`에게 `segue`가 곧 실행될 예정임을 알린다.

- 이 메서드의 기본 구현은 아무 작업도 수행하지 않는다.

- 서브 클래스는 이 메서드를 재정의하여 새로운 ViewController가 화면에 표시되기 전에 구성하는데 사용한다.

- segue 인스턴스에는 관련된 두 ViewController (이동 전, 이동 후)에 대한 참조를 포함하여 전환에 대한 정보가 포함된다.

- segue는 여러 곳에서 발생할 수 있으므로 segue 및 발신자 매개 변수의 정보를 사용하여 앱에서 서로 다른 논리적 경로를 명확하게 구분할 수 있다.

  - 코드 예시 

  ```swift
  override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
      if segue.identifier == "firstSegue" {
          guard let buyingViewController = segue.destination as? BuyingViewController else { return }
          
          buyingViewController.modalPresentationStyle = .fullScreen
          buyingViewController.modalTransitionStyle = .crossDissolve
      } else if segue.identifier == "secondSegue" {
          guard let testViewController = segue.destination as? TestViewController else { return }
          
          testViewController.modalPresentationStyle = .fullScreen
      }
  }
  ```

### ✅ `Delegate` 패턴의 장단점
- delegate 패턴의 장점
  - 프로토콜을 이용하여 필요한 메소드들이 명확하게 명시됨
  - 로직의 흐름을 따라가기 쉬움
- delegate 패턴의 단점
  - notification에 비해 많은 줄의 코드가 필요
  - 많은 객체들에게 이벤트를 알려주어야할 때에는 비효율적
  - 사용하기 전에 delegate에 nil이 들어가지 않게 주의해야 함

<br/>

## 💭 느낀 점

### Mary
- 같은 Modal이어도 presentation style에 따라 state method가 다르게 호출된다는 것을 배웠습니다.
- Segue로 화면전환을 하기 전에 `prepare` 메서드가 실행된다는 것을 배웠습니다.
- 명선 주도로 `Delegate Pattern`도 적용해보고, 팀원들과 해당 패턴의 장단점에 대해 얘기를 나눔으로써 이해에 많은 도움이 되었습니다.
- 이번 주 학습내용 외에도 프로젝트를 진행하면서 궁금한 부분들을 공유할 수 있어서 좋았습니다.

### myungsun

- 팀원들 덕분에 알게된 점들이 많아서 스터디 시간이 도움이 많이 됐습니다.
  - `segue`로 A 화면에서 B 화면으로 전환을 하고, `show` 방식으로 설정되어 있는 경우, B화면은 A화면을 모두 덮지 않는다. (단, 가로 방향 화면일 때는 모두 덮이는 것처럼 보인다.) 따라서, B화면이 내려갈 때, A `ViewController`에서 `viewWillAppear`, `viewDidAppear` 메서드가 실행되지 않는다.
- `Delegate Pattern`에 대해서 잘 이해했다고 생각했는데, 팀원들에게 설명하는 과정에서 제대로 이해한 것이 아니라는 것을 깨달았습니다!
- `View State Method`에 대해서 이야기할 때 `break point`를 찍어가면서 실제로 호출되는 모습을 볼 수 있어서 좋았습니다!

### Karen 🦦
- myungsun의 설명으로 `Delegate Pattern`에 대해서 한 발짝 더 다가설 수 있었던 것 같습니다.
- 팀원들과 얘기를 나누다 보니 나는 미쳐 생각하지 못한 곳에서의 질문과 발견을 할 수 있어서 도움이 많이 되었습니다.
   - ex) `Debug View Hierarchy`보는 방법과 View Life Cycle를 바라보는 관점
- `segue`에서 화면 전환하는 방법을 설정해줄 수 있는 것을 찾아보는 재미가 있었던 것 같습니다. 코드로만 작성하다가 tool을 만져서 바꿀 수 있는 부분이 
바로 적용하고 확인이 가능하니 한결 수월했던 것 같습니다.

### Kyungmin
- 화면전환 `presentationStyle`이 `fullScreen`방식이 아닌 `popOver`방식일때 뒤에 깔리는 View에 대한 `ViewStateMetod`가 어떤 것도 실행되지 않는다는 사실을 알게 됐습니다.
- `View State Method`에 시점을 정확하게 파악 할 수 있었습니다.
- protocol에 대해 좀 더 명확히 이해 할 수 있었습니다.
- 처음 `Delegate Pattern`에 대해 공부했을때는 누가 `protocol`을 채택하는지, 위임하는지에 대한 이해가 모호했는데 스터디를 통해 알게됐습니다.
- `View State Method`에 시점을 정확하게 파악 할 수 있었습니다.

