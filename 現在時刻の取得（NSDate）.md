### 用途
現在日時をString型で取得します。

### 実装

~~~

let now = NSDate()

let dateFormatter = DateFormatter()
dateFormatter.locale = NSLocale(localeIdentifier: "ja_JP") as Locale
dateFormatter.dateFormat = "yyyy-MM-dd HH:mm"

let nowString = dateFormatter.string(from: now as Date)
let todayString = nowString.prefix(10)

print(todayString)
// 2020-06-20

~~~