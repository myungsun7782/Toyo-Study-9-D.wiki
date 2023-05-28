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
#### 클래스 다이어그램
- swift 접근제한자
  - `internal`
    - 접근 제한자를 명시하지 않은 경우의 기본값(in swift)
    - 동일한 모듈 내의 다른 요소들에게 접근 가능
    - 모듈 외부에서는 접근할 수 없고, 다른 모듈에서 접근하려면 `public`으로 선언
  - `public`
    - 어떤 모듈에서든 접근 가능
    - 다른 모듈에서 상속하고 재정의(override)가능
    - public으로 선언된 클래스의 멤버들은 기본적으로 internal이고, 필요한 경우 멤버에 대해 public 접근 제한자를 명시적으로 선언해줘야함

| 기호  | 의미 |
| :--------: | :--------: | 
|     +      |     public     |
|     -      |     private    |
|     #      |     internal   |
|     밑줄(_) |     static     |

- 클래스 다이어그램 관계
| 유형  | 의미 | 그림 |
| :--------: | :-------- | :--------: |


#### 시퀀스 다이어그램
| 유형  | 의미 | 그림 |
| :--------: | :-------- | :--------: |
| 객체와 생명선(Lifeline)    | 객체(활동 주체)는 직사각형으로 표현<br>라이프라인은 객체에서 이어지는 점선으로 표현<br>점선은 위에서 아래로 갈수록 시간의 경과를 의미<br>  |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/3abffaa7-8224-4f27-98b4-aefdb4e94d7a" width = "150"/>|
| 활성 박스(Activation Box)    |aka. 활성(Activation) <br>생명선상에서 길다란 직사각형으로 표현 <br> 현재 객체가 어떤 활동을 하고 있음을 의미  |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/5ffe9a89-c767-48df-9580-e910e30113fb" width = "150"/>|
| 메시지(Message)    | 메시지는 인스턴스 간 주고 받은 데이터로, 일반적으로 요청과 응답을 표현    | 아래표 참고    |


- 메시지(Message)
    - 메시지는 인스턴스 간 주고 받은 데이터로, 일반적으로 요청과 응답을 표현

| 유형 | 의미 | 그림 |
| :--------: | :-------- | :--------: |
| 동기 메시지(Synchronous message)    | 메시지 전송 객체가 계속하기 전까지 동기 메시지에 대한 응답을 기다림.<br> 프로그램 내 일반적인 함수 호출과 동일한 동작 방식의 메시지를 표현    |![스크린샷 2023-05-28 오전 2 22 04](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/b0a3b66f-1c33-4372-89a1-428437d0ec95)|
| 비동기 메시지(Async message)     | 메시지 전송 객체가 계속하기 전까지 응답을 요구하기 않는 메시지.<br>전송 객체의 호출만을 표시.<br>보통 개별 쓰레드 간의 통신 및 새 쓰레드의 생성에 사용     |![스크린샷 2023-05-28 오전 2 22 19](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/af998e5e-e8dd-4840-84c3-f088c118ebdc)|
| 자체 메시지(Self message)     |자신에게 보낸 메시지, 결과로 생성된 실행 발생이 전송 실행 위에 나타남.   |![스크린샷 2023-05-28 오전 2 22 30](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/8ecb2781-4d66-4ff2-bb18-a1ab79084bcf)|
| 반환 메시지(Reply/Return message)     | 이전 호출의 반환을 기다리는 객체에게 다시 반환되는 메시지    |![스크린샷 2023-05-28 오전 2 22 38](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/af655f2f-b5d0-48b1-abb6-4cefb715ac9e)|
|가드 | | ![스크린샷 2023-05-28 오전 2 22 50](https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/bbe4653c-bede-40f9-a546-87899bdda2eb) |

- 프래그먼트(Fragment)
    - 시퀀스 다이어그램에서 범위를 명시하기 위한 표현
    - 여러 생명선과 활성을 포괄적으로 감싸는 박스형태로 표현되며, 반복이나 대안 등 설정 가능

| 유형| 그림 |
| :--------: | :--------: |
|옵션(Option)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/fd3a0681-4d6b-4740-9104-0edf2df5fcc1" width = "450"/>| 
| 반복(Loop)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/bed5baa0-6943-470c-90e3-59758c010fd0" width = "450"/>| 
| 대안(Alternative)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/6b8001c3-891f-4b26-957d-b3381ab4b84b" width = "450"/>| 
| 병렬(Parallel)    |<Img src = "https://github.com/myungsun7782/Toyo-Study-9-D/assets/124643896/27de7132-cfbc-4c0c-a455-9b3301cda010" width = "450"/>| 



### ✅ 참고 링크
- [블로그 - 클래스 다이어그램 접근제한자](https://rldd.tistory.com/m/365)
- [블로그 - 시퀀스 다이어그램](https://lxxyeon.tistory.com/89)
- [IT위키 - 시퀀스 다이어그램](https://itwiki.kr/w/시퀀스_다이어그램)

<br/>

## 💭 느낀 점

### Mary

### myungsun


### Karen 🦦
- UML의 종류를 클래스다이어그램 한 가지뿐이 알지 못했는데 스터디원분들 덕분에 시퀀스다이어그램도 알게 되고 종류가 여러가지가 있다는 것을 알게되었습니다.
- 처음 금주의 실험을 봤을때는 이해가 되지 않았는데 스터디원분들과 같이 이야기하면서 진행해보니 이해하기가 한결 수월했던것 같습니다.
- 스터디원분들 덕분에 놓치고 갈 수 있었던 부분도 캐치해서 심도있게 공부한 것 같습니다.
- 스터디 시간이 남아서 별도로 세그뷰로 데이터 넘기는 방법도 설명해주셔서 감사합니다.(to 경민~)

### Kyungmin