## 220914

### ✅ Done
1. [Design System의 일부 UI Components 구현](https://github.com/TeamOOTD/OOTD-iOS/pull/13)

>   - ODSButton
>   - ODSSegmentedControl
>   - ODSTextField

2. [Preview Provider 생성](https://github.com/TeamOOTD/OOTD-iOS/pull/15)
3. [TabBarController 세팅](https://github.com/TeamOOTD/OOTD-iOS/pull/16)

### ➡️ Todo

- [ ] 데이터베이스 스키마 설계
- [ ] Realm 세팅
- [ ] 투두 리스트 탭 캘린더 레이아웃 구현
- [ ] 투두 리스트 탭 컬렉션 뷰 레이아웃 구현

### 👀 Contents

- UI Components 커스텀 하는 것에 어느정도 감을 잡을 수 있었다.
- 연산 프로퍼티의 get, set 속성 사용에서 느낀 점
  - 옵셔널 값에 대해서 최초 한 번 값을 넣어주어 다른 프로퍼티의 속성 역시 같이 결정해주려고 할 때 쓰면 적합하다고 생각이 들었다.
  ```swift
  var titleLabel = UILabel()
  var title: String? {
    get { titleLabel.text }
    set { titleLabel.text = newValue }
  }
  ```
- didSet 프로퍼티 옵저버 사용에서 느낀 점
  - 이전에도 계속 사용해 왔었지만 값이 변함에 따라 UI를 변경하려고 할 때 유용하다고 생각한다.
  - 그런데 이번에 들었던 생각은 연산 프로퍼티의 set 속성을 이용하면 같은 효과를 볼 수 있지 않나라는 생각이 들었다.
    - newValue 값을 이용해서 특정 처리를 해주고 싶다면 set, UI를 종합적으로 update하고 싶다면 didSet이 적합하지 않나 싶다.
- private(set)을 이용해보았다.
  - Custom SegmentedControl을 구현할 때 사용한 코드인데, 컨트롤의 현재 선택된 Index 정보가 필요한 경우가 있어서 get은 가능하되 set은 불가능하게 하려고 다음 키워드를 사용한 것이다. 객체가 가지고 있는 정보를 외부에서 직접적으로 알 수 있도록 코드가 구성된게 적합한가라는 생각이 들었다. 외부에서 객체 내부의 정보를 알지 못하도록 하려면 메서드를 이용해서 selectedIndex를 반환하도록 해야 할 것이다. 이렇게 했을 때 반대로 드는 생각은 필요한 정보에 비해 메서드 구현도 많아지고 코드 라인 수가 너무 많아지는 상황이 생길 것 같다는 것이었다. 배보다 배꼽이 큰 상황이 되는 거겠지?
  ```swift
  public private(set) var selectedIndex = 0
  ```
- 코드 베이스 작업을 할 때, SwiftUI의 Preview 기능을 사용하는 것은 확실히 좋다.
### 📄 Reference

- https://github.com/faganello60/CustomSegmentedControl
- https://github.com/mash-up-kr/mashup-ios