# 実装

~~~

extension UIImage {
    public convenience init(url: String) {
        let url = URL(string: url)
        do {
            let data = try Data(contentsOf: url!)
            self.init(data: data)!
            return
        } catch let err {
            print("Error : \(err.localizedDescription)")
        }
        self.init()
    }
}

~~~

# 利用例
~~~

hogeImageView.image = UIImage(url: "https://hoge.ho.ge.jp/hogehoge.html")

~~~