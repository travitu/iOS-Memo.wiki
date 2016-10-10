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




