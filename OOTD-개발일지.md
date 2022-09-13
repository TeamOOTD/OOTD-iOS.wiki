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
- 코드 베이스 작업을 할 때, SwiftUI의 Preview 기능을 사용하는 것은 확실히 좋다라는 것을 다시금 느꼈다.
  - Snippet을 등록해서 사용하면 시간적인 효율이 정말 좋다.
  - Preview에서 사용할 Device 종류를 열거형으로 만들어서 사용하는데, 새싹 2차 평가과제에서 받은 피드백을 반영했다.
  - DeviceType이라는 네이밍에서 Type이라는 명사가 불필요하게 붙어있어 제거했고, rawValue를 이용해도 될 것을 메서드로 String을 반환하는 코드를 사용하고 있어서 제거했다. 그래서 깔끔해졌다.
  ```swift
  // 피드백 반영 전
  // DeviceType.swift
  enum DeviceType {
    case iPhone8
    case iPhone13Mini
    case iPhone13ProMax

    func name() -> String {
        switch self {
        case .iPhone8:
            return "iPhone 8 Plus"
        case .iPhone13Mini:
            return "iPhone 13 mini"
        case .iPhone13ProMax:
            return "iPhone 13 Pro max"
        }
    }
  }
  ```
  ```swift
  // 피드백 반영 후
  // Device.swift
  public enum Device: String {
    case iPhone8        = "iPhone 8"
    case iPhone13mini   = "iPhone 13 mini"
    case iPhone13ProMax = "iPhone 13 Pro max"
    case iPhone14Pro    = "iPhone 14 Pro"
  }
  ```
- TabBarController의 Appearance를 정해주는 코드는 어디에다가 작성하는 것이 좋을까?
  - 현재는 TabBarController 내부에 메서드로 만들어주었다.
  - TabBar의 경우 화면마다 속성이 달라지는 경우가 NavigationBar보다 적기 때문에 App Launching 시에 전역으로 지정해 줄 필요가 없다는 생각이 들었고, TabBarController가 init되는 시점에 적용해도 큰 문제가 없어보인다는 생각이 들었다.
  - 다만, 이렇게 했을 때 문제라고 한다면 큰 규모의 앱의 전반적인 테마나 속성을 변경하려고 할 때 불편할 것 같다는 생각이 들었다. 차라리 테마를 관리하는 Manager 파일을 만들어서 NavigationBar Appearance, TabBar Appearance 등을 관리하도록 하는 것이 더 나아 보인다.

- TabBarController에서 ViewControllers를 set해주는 코드 개선
  - 기존 코드
    - 기존에 내가 사용하던 방식은 viewController를 set해주는 코드가 분리되어 있어 산만한 느낌이 들었다.
    - 하나의 메서드가 하나의 역할을 하도록 해야 하는데 여러 메서드가 그 역할을 나눠 가진 느낌이다.
  ```swift
  private func createTabBarViewController(_ tabStyle: TabStyle) -> UIViewController {
    
    switch tabStyle {
    case .home:
        let controller = UIStoryboard(name: "HomeViewController", bundle: nil)
            .instantiateViewController(withIdentifier: "HomeViewController")
        return UINavigationController(rootViewController: controller)
    
    case .trending:
        let controller = UIStoryboard(name: "TrendViewController", bundle: nil)
            .instantiateViewController(withIdentifier: "TrendViewController")
        return UINavigationController(rootViewController: controller)
        
    case .cinema:
        let controller = UIStoryboard(name: "CinemaViewController", bundle: nil)
            .instantiateViewController(withIdentifier: "CinemaViewController")
        return UINavigationController(rootViewController: controller)
        
    case .mypage:
        return UINavigationController(rootViewController: UIViewController())
    }
  }
  ```

  ```swift
  override func configure() {
    super.configure()
    
    let viewControllers = tabBarItems.map(createTabBarViewController(_:))
    tabBarItems.enumerated().forEach {
        viewControllers[$0].tabBarItem = $1.asTabBarItem()
    }
    setViewControllers(viewControllers, animated: true)
  }
  ```
  
  - 개선 코드
    - map 고차함수를 이용해서 ViewController의 배열을 반환하도록 메서드를 구현했고, 메서드가 하나의 역할을 온전히 하도록 만들었다.
  ```swift
    private func createTabBarViewController(_ tabBarItems: [TabBarItem]) -> [UIViewController] {

        return tabBarItems.map { tabBarItem in
            let viewController: UIViewController

            switch tabBarItem {
            case .todo:
                viewController = UINavigationController(rootViewController: TodoViewController())

            case .project:
                viewController = UINavigationController(rootViewController: ProjectViewController())

            case .profile:
                viewController = UINavigationController(rootViewController: SettingViewController())
            }

            viewController.tabBarItem = tabBarItem.asTabBarItem()
            return viewController
        }
  }
  ```

### 📄 Reference

- https://github.com/faganello60/CustomSegmentedControl
- https://github.com/mash-up-kr/mashup-ios