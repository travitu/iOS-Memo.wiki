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

![](https://raw.github.com/wiki/travitu/my-resources/ios-memo-autolayout-image2.png)  

### Spacing to nearest neighbor