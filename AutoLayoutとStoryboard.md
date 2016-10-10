Written in Swift 3.0

## 起動時に利用されるStoryboardをコードで変更する

```Swift

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        
        let window = UIWindow()
        
        // 利用したいStoryboardを参照
        let storyboard = UIStoryboard(name: "Main", bundle: Bundle.main)
        
        // Initial View Controllerに設定されたViewControllerを参照
        let firstViewController = storyboard.instantiateInitialViewController()
        
        window.rootViewController = firstViewController
        window.makeKeyAndVisible()
        
        return true
    }
```

## AutoLayout基本

### NSLayoutConstraint
制約を設定するためのクラス


### Intrinsic Content Size
UILabelやUIButton、UIImageViewはIntrinsic Content Size（固有のサイズ）を持っている。
コンテンツを省略せずに正しいレイアウトを保つことができる。そのコンテンツを圧縮する、切り出すことなく表示するために必要な最小サイズのこと。
例えばボタンなら、タイトルとなる文字列が短くなったり長くなったりするのに合わせて、固有サイズが変わる。
これは、サイズに関するその他の制約が存在しない、または優先度が低い場合に有効となる。
UILabelやUIButtonはテキストの長さによってIntrinsic Content Sizeが変化する良い例である。
また、下記のコードでIntrinsic Content SizeをCGSizeで取得できるため、コンテンツの大きさに合わせてオブジェクトのサイズも調整できる。

```Swift
let imageView = UIImageView(image: UIImage(named: "image"))
print(NSStringFromCGSize(imageView.intrinsicContentSize)) // intrinsicContentSizeで元画像のサイズを取得
```

### Content Hugging Prioriry / Content Compression Resistance Priority

<img width="249" alt="ios-memo-autolayout-image3" src="https://cloud.githubusercontent.com/assets/6576679/19235958/b63e490c-8f2f-11e6-8834-1c49065c2c7c.png">

`Content Hugging Prioriry`と`Content Compression Resistance Priority`は制約の一種で、それぞれ「大きくなりにくさ」と「小さくなりにくさ」を定義している。これは、縦方向横方向それぞれ指定することができ、通常の優先度のように振る舞う。

#### Content Hugging Prioriry
コンテンツに沿う優先度という意味で、固有サイズより大きなサイズの制約が設定されたときに、サイズを決定するために利用される優先度。
デフォルトではUILabelの場合は高さ、幅ともに251、UIButtonやUIImageViewは250が設定されている。つまり、制約の優先度(Priority)を意図的に低く指定しない限りは、コンテンツの大小に関わらず制約の方が優先されることになる。ただし、NSLayoutConstraintの優先度と同じ値の場合は、NSLayoutConstraintの制約が優先されるので注意が必要。

#### Content Compression Resistance Priority
コンテンツの圧縮抵抗優先度という意味で、固有サイズより小さなサイズの制約が設定されたときに、サイズを決定するために利用される優先度。
デフォルトでは高さ、幅ともに750が設定されている。

### AutoresizingMask
> TODO

### Size Class
サイズクラスは画面の高さと幅をを抽象的に表す。これはiOS8から導入されたトレイトコレクションと呼ばれる抽象的な画面情報を持つオブジェクトに含まれる値の１つである。画面の縦幅及び横幅は、小さいサイズを表すCompact、通常のサイズを表すRegularに分類される。端末によっては、回転することで画面のある一辺のサイズクラスが変わる場合がある。

|端末|向き|高さ|幅|
|:--|--:|:--:|:--:|
|iPad|縦|Regular|Regular|
|iPad|横|Regular|Regular|
|iPhone 6(s) Plus|縦|Regular|Compact|
|iPhone 6(s) Plus|横|Compact|Regular|
|iPhone|縦|Regular|Compact|
|iPhone|横|Compact|Compact|

この定義は端末の画面（スクリーン）に対する定義である。iPadでスプリットビューで表示されるときは、ウィンドウの大きさによってサイズクラスが変化する。スクリーン幅自体はRegularでも、ウィンドウ幅がCompactになることがある。ウィンドウ幅が実際の表示領域であり、スクリーンはあくまで最大の表示領域である。

## Pinパネル

<img width="288" alt="ios-memo-autolayout-image1" src="https://cloud.githubusercontent.com/assets/6576679/19229448/8971a74c-8f08-11e6-8f8f-e513100546f5.png">

<img width="463" alt="ios-memo-autolayout-image2" src="https://cloud.githubusercontent.com/assets/6576679/19229571/7cb28c50-8f09-11e6-922a-fa5a759cc65a.png">

### Spacing to nearest neighbor
選択したViewのLeading、Trailing、Top、Bottomと、キャンバス上で近いViewまたは親Viewとの間に制約を設定できる。
複数のViewを選択して設定することも可能。

### Constrain to margins
Constrain to marginsにチェックが入っている場合は、対象のViewのマージンに対して制約が与えられる。

### Use Standard Value
システム標準のマージンが設定される。
この値は、キャンバス上でコンポーネントを移動させているときに、他のコンポーネントとある一定の距離に近づくと吸い付く距離となる。

### Width、Height
Viewの幅と高さを設定する。UILabelやUIButtonの幅や高さを設定すると、コンテンツに影響されず大きさが固定される。Intrinsic Content Sizeを使う必要がない、もしくは使えない場合に利用する。

### Equal Widths、Equal Heights

2つ以上のViewを選択したときに選択できる。選択したView同士の幅または高さを同じにする制約を設定できる。
同じ幅や高さを与えたコンポーネントに対して別途大きさの制約を与えていない場合は、その2つの内Intrinsic Content Sizeが大きい方の値が優先される。
通常Content Hugging Priority（大きくなりにくさ）よりもCompression Resistance Priority（小さくなりにくさ）の方が高いので、Compression Resistance Priorityが優先されるため。

### Aspect Ratio
選択したViewが現在キャンバス上で表示されている縦横比を保つように制約を与える。
これは幅と高さに対してMultiplierを設定した制約を与えることで実現する。描画領域の大きさに合わせて表示画像の大きさを変えたいときなどに有効。

### Align
選択した2つのViewのLeading、Trailing、Top、Bottom、x方向中央、y方向中央、ベースラインのどれかを同じ値に設定する。




