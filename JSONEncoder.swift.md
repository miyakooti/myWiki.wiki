### 用途
通常カスタムクラスをUserDefaultsに保存しようとすると、エラーが出ます。
このカスタムクラスの保存を可能にするのがJSONEncoder.swiftです。
エンコードするときは、カスタムクラス型→json
デコードするときは、json→カスタムクラス型
というふうになっています。

ジェネリクスで共通化をしたので、どのようなカスタムクラスでも保存ができるようになっています。

### 実装
~~~
import Foundation
import  UIKit

class JsonEncoder {
    
    class func saveItemsToUserDefaults<T: Codable>(list: [T], key: String) {
        let data = list.map { try! JSONEncoder().encode($0) }
        UserDefaults.standard.set(data as [Any], forKey: key)
        UserDefaults.standard.synchronize()
        
    }
    
    class func readItemsFromUserUserDefaults<T: Codable>(key: String) -> [T] {
        guard let items = UserDefaults.standard.array(forKey: key) as? [Data] else { return [T]() }
        let decodedItems = items.map { try! JSONDecoder().decode(T.self, from: $0) }
        return decodedItems
    }
    
}
~~~

### 利用例
~~~
// 保存
JsonEncoder.saveItemsToUserDefaults(list: taskList, key: "任意のキー")

// 読み出し
let taskList: [カスタムクラス] = JsonEncoder.readItemsFromUserUserDefaults(key: "任意のキー")
~~~

:[カスタムクラス]とすることによって、ジェネリクス側が型推論できるようにしています。