Welcome to the iOS-Memo wiki!

* static libraryの中身を確認する  
どのアーキテクチャが含まれているか、Universalなライブラリかどうか
```
$ nm sampleLibrary.a
```
```
$ xcrun lipo -info sampleLibrary.a
```


