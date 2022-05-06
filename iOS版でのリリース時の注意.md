## 既知の不具合
- iOS15.0で`chrome.getMessage()`で配列をplaceholderに渡せないっぽい
  - 渡さずに自分でテキストを生成する
  - (対応前)`chrome.i18n.getMessage("remain_time", args);`
  - (対応後)`return `${args[0]}d, ${args[1]}hr, ${args[2]}min left.``

- iPhoneでリロード時に`miniSakai`が全画面表示されてしまう　
  - `cs-hide`を起動時に追加してあげれば治る
  - `exports.miniSakai.classList.add("cs-minisakai", "cs-tab", "cs-hide");`

## 審査Rejection
- viewControllerにある`let extensionBundleIdentifier`も一致させないと審査落ちするので気を付ける
  - xcodeのconverterでなぜかうまく指定できない