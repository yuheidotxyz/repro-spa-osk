# repro-spa-osk

Firefoxでページの余白をタップしたときに、入力欄をタップしたわけではないにも関わらずタッチキーボードが表示される現象を再現するためのレポジトリ

## 環境

- Surface Pro 7+
  - Windows 11 Pro
    - 26300.10253 (OSビルド)
  - Firefox
    - 162.0.1 (バージョン)

## 再現手順

1. Windowsの設定で、「時刻と言語>入力>タッチキーボード」から、「タッチキーボードを表示する」を「常に表示する」に設定する
1. `npm ci`
1. `npm run build`
1. `npm run preview`
1. 物理キーボードを外した状態で、Firefoxで/にアクセス
1. リンクをタップして/page2へ
1. 余白をタップすると、タッチキーボードが表示される

## 附記

- 物理キーボードが繋がっている状態において、Firefoxのabout:configの「ui.osk.detect_physical_keyboard」が既定値の「true」のままであれば余白をタップしてもタッチキーボードは表示されないが、「false」であればタッチキーボードが表示される
- `<body>`に`tabindex="-1"`を付けた上で、`astro:after-swap`イベントで`document.body.focus({ preventScroll: true, focusVisible: false })`が実行されるようにしておくと、タッチキーボードが表示されることを回避できる
