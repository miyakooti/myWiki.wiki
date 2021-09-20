画面遷移とかするときに便利です。


```
import UIKit

protocol StoryBoardInstantiatable {}
extension UIViewController: StoryBoardInstantiatable {}

extension StoryBoardInstantiatable where Self: UIViewController {

    static func instantiate() -> Self {
        let storyboard = UIStoryboard(name: self.className, bundle: nil)
        return storyboard.instantiateInitialViewController() as! Self
    }

    static func instantiate(withStoryboard storyboard: String) -> Self {
        let storyboard = UIStoryboard(name: storyboard, bundle: nil)
        return storyboard.instantiateViewController(withIdentifier: self.className) as! Self
    }
}
```

<br>


classNameプロパティの定義はこちら

```
import Foundation

extension NSObject {
        
    // from class
    class var className: String {
        return String(describing: self)
    }
    
    // from instance
    var className: String {
        return String(describing: type(of: self))
    }
    
}

```