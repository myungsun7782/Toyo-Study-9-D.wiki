# 📖 Type

Week03 에서는 스토리보드에서 UI컴포넌트들의 액션을 ViewController를 이용해 처리해줬고, Notification Center를 활용해봤습니다. 스터디가 끝난 뒤, 팀원 각자 느낀 점들을 작성했습니다.

<br/>

## ⏳ Time Table
09:00 ~ 09:30 - 👨‍🔬실험 2: ViewController를 View와 Controller로 구분해보기

09:30 ~ 10:20 - 👨‍🔬실험 2에 대한 논의

10:20 ~ 10:50 - 👨‍🔬실험 3: Notification Center 를 활용해 변화 감지하기

10:50 ~ 12:00 - 👨‍🔬실험 3에 대한 논의

<br/>

## 🗒️ 배운 점
### ✅ Title1
![](그림링크)
- small title
  - text
  - text
- [참고](참고링크)

### ✅ Title1
- small title
  - text
  - text

- small title
  - text
  - text

- [참고](참고링크)

### ✅ NotificationCenter
- NotificationCenter는 "발송한 객체"와 "수신 대상 객체" 간의 메시지 전달 시스템을 구현하는 데 사용되는 클래스입니다. 
  - text
  - text
- addObserver(_:selector:name:object:) method
  - 이벤트를 수신 대상 객체에 등록합
- post(name:object:) method
  - 이벤트를 발생
- 
- object parameter
  - object 매개변수는 이벤트의 발송 객체를 지정하는 역할을 합니다. 이 값을 nil로 지정하면 모든 객체로부터 이벤트를 수신할 수 있습니다. 하지만, 발송 객체를 지정하면 해당 객체에서만 발생한 이벤트를 수신할 수 있습니다. 따라서 object 매개변수는 이벤트 수신의 범위를 제한하는 데 사용할 수 있습니다.
  - object 파라미터에 등록 가능한 것은 NSObject 클래스나 NSObject 클래스를 상속하는 클래스의 인스턴스입니다.
  - object에는 특정 객체 userInfo라는 키-값 쌍 데이터를 함께 보낼 수 있습니다.
  - addObserver에서의 object 매개변수는 옵저버가 관찰할 객체를 지정하는 역할을 하고, post에서의 object 매개변수는 Notification에 추가적인 정보를 담아 전송할 객체를 지정하는 역할을 합니다.
- [참고](참고링크)

### ✅ Title1
- small title
  - text
  - text

- small title
  - text
  - text

- [참고](참고링크)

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


### myungsun


### Karen :otter: 
- MVC패턴에 대해 완벽하게 이해를 하지 못한 것 같습니다. 특히 구분을 명확하게 짓는다는 것이 가장 큰 어려움인 것 같습니다. 스토리보드를 View로 보는게 맞을지 ViewController로 보는 것이 맞는지도 결론이 쉽게 나지 않는 것 같습니다.
- 금요일 '스터디 스크럼' 때 'mungsun'이 실험 1의 예시를 들어가면서 설명해주셨던 부분이 큰 도움이 된 것 같습니다.
- 분명 설명을 들을 때는 이해했다고 생각되어졌는데 막상 설명하려고 하니 아무것도 생각나지 않는 것을 보면 완벽하게 이해하지 못한 것 같습니다. mungsun이 한 번 설명해 달라고 했을 때 어영 부영 이해했다고 착각하지 않고, 현재 이해 상태를 다시 한번 더 체크할 수 있는 기회라 좋은 것 같습니다.

### Kyungmin

