# gimp resynthesizer without python

2022-10-xx, 2022-11-xx

![es menu](https://user-images.githubusercontent.com/98047095/197383700-87554472-7a1c-42cc-b30f-22474dd6f5a6.jpg)
![ja menu](https://user-images.githubusercontent.com/98047095/197383697-7e7bf259-8645-43e2-a85f-bdeea67b521b.jpg)
![ru menu](https://user-images.githubusercontent.com/98047095/197383695-face60c8-9757-4fbb-9a01-29f6a045ed44.jpg)
![pt_BR menu](https://user-images.githubusercontent.com/98047095/197383696-2d88ecb6-2dd4-4d67-a1cf-2d54d17f3e70.jpg)
![fr menu](https://user-images.githubusercontent.com/98047095/197383698-a9494f0a-f4a0-49c9-9220-2e0b759f570f.jpg)
![tr](https://user-images.githubusercontent.com/98047095/202084273-4bd3fecb-3415-409a-91a5-6ba9b4d422fb.jpg)

## INSTALL

`Windows`では [Download-and-Install:-GIMP-resynthesizer-scm](./Download-and-Install:-GIMP-resynthesizer-scm)

`Windows`で自前ビルドしたい人は`MSYS2`

インストール方法は上流の resynthesizer に準じます。  
`./autogen.sh && make && sudo make install`

上流と違い、スクリプトファイルはスクリプトフォルダにインストールされます。

`Heal Selection`を使うには最低限、
* `resynthesizer`バイナリファイルがプラグインフォルダのどれかにあること
* `plugin-heal-selection.scm`スクリプトファイルがスクリプトフォルダのどれかにあること

その上でこの2つをGIMPが認識している必要があります。  

## What is scm version

2022年時点で
* `python2` を廃止する linux distribution が増えている。  
  GIMP python-fu (python2) の先行きが不安。
* `python2`が含まれているが`flatpak`版`GIMP`を導入したくない(日本語/ライブラリ依存関係/ディレクトリ仮想化のドキュメント不足/~ノウハウが蓄積するまで`flatpak`に近づきたくない~)

https://github.com/bootchk/resynthesizer の `python-fu`部分を `script-fu`(`tiny-scheme language`) に書き換えるためのフォークです。
~(先祖返りのようななにか)~  
それだけのものだったはずが、多言語化を簡単にしたり`Windows`でのビルドを簡単にするために`.c`ファイルや`autotools`ファイルや`Makefile.*`にも手を入れてしまったもの。

## 進捗
* **done**: Rewrite scripts from `python2` language to `script-fu` language
* **done**: implementation for Internationalization
* **about**: translation
  * ja: Japanese:日本語化: **done**
  * tr: Turkish: **done**
  * es: Spanish: same progress as upstream resynthesizer.
  * pt_BR: Portuguese (Brazil): same progress as upstream resynthesizer.
  * ru: Russian: same progress as upstream resynthesizer.
  * fr: French: same progress as upstream resynthesizer.

* **not yet**: package

* plugin-heal-selection.py -> plugin-heal-selection.scm
  * `gimp menu` : **`Filters`** / **`Enhance`** / **`Heal selection(scm)...`**  
    `gimp menu` : **`フィルター`** / **`強調`** / **`Heal selection(scm)...`**
    * `スマート消去`とも呼ばれる機能。あるいはそう呼ばれていた機能から派生したもの。  
      選択範囲を周囲の特徴で良い感じに埋める。
* plugin-heal-transparency.py -> plugin-heal-transparency.scm
  * `gimp menu` : **`Filters`** / **`Enhance`** / **`Heal transparency(scm)...`**  
    `gimp menu` : **`フィルター`** / **`強調`** / **`Heal transparency(scm)...`**
    * 透過部分を選択してHeal Selectionしてアルファチャンネルを削除する。
      * アルファチャンネルを削除するのは余計では？
* plugin-resynth-sharpen.py -> plugin-resynth-sharpen.scm
  * `gimp menu` : **`Filters`** / **`Enhance`** / **`Sharpen by synthesis(scm)...`**  
    `gimp menu` : **`フィルター`** / **`強調`** / **`Sharpen by synthesis(scm)...`**
    * シャープ化(鮮明化)機能。しかし上流実装の時点で元作者の期待通りに動いているのかよく分からない。
* plugin-resynth-enlarge.py -> plugin-resynth-enlarge.scm
  * `gimp menu` : **`Filters`** / **`Enhance`** / **`Enlarge & sharpen(scm)...`**  
    `gimp menu` : **`フィルター`** / **`強調`** / **`Enlarge & sharpen(scm)...`**
    * 拡大機能。上に同じく期待通りなのか分からない。
* plugin-resynth-fill-pattern.py -> plugin-resynth-fill-pattern.scm
  * `gimp menu` : **`Edit`** / **`Fill with pattern seamless(scm)...`**  
    `gimp menu` : **`編集`** / **`Fill with pattern seamless(scm)...`**
    * GIMPパターンでつなぎ目が目立たないように塗りつぶす。バケツツールやスタンプツールで位置合わせして塗りつぶした場合とは結果が異なる。
    * **`Edit`**=**`編集`** 下ではなく **`Render`**=**`下塗り`** 下あたりが適切ではないか
* plugin-render-texture.py -> plugin-render-texture.scm
  * `gimp menu` : **`Filters`** / **`Render`** / **`_Texture(scm)...`**  
    `gimp menu` : **`フィルター`** / **`下塗り`** / **`_Texture(scm)...`**  
    * 繰り返しっぽさが目立たないようにパターン塗り潰し画像を生成する。
    * 説明しにくい。  
      例えば一人の人間の顔を入力として指定すると、目や鼻や口がバラバラに沢山並べられた画像が生成される。  
    * 指定パラメーターは選択範囲の何倍の画像を生成するかの値。  
      そして、上と下、右と左でループした画像を作るかの値。
      * どういう作業ストーリーを想定しているかが謎。生成される画像のサイズはピクセル数で指定できた方が直感的じゃないか？
* plugin-uncrop.py -> plugin-uncrop.scm
  * `gimp menu` : **`Filters`** / **`Enhance`** / **`Uncrop(scm)...`**  
    `gimp menu` : **`フィルター`** / **`強調`** / **`Uncrop(scm)...`**
    * レイヤー画像の外側を合成する
    * 実行前にレイヤーを明確に選択する必要がある。gimpはレイヤーを選択していない状態がありえる。
    * 機能名がシンプルすぎる。名前が衝突しそう。実装名もシンプルすぎる。
    * 上流のこの機能は、アルファチャンネルを持つレイヤーで実行すると、ただ周りに透明な枠が出来る。  
      だが動作していないわけではなく、不透明にすれば(逆消しゴムすれば)合成補間されていることが分かる。  
      このフォーク実装版(gimp-resynthesizer-scm)ではそれを自動で行う。
    * 入力を求められる`Percent enlargement`は`0`で現在の大きさを指す。  
      `10`は現在から`110%`の大きさを意味する。  
* plugin-map-style.py -> plugin-map-style.scm
  * `gimp menu` : **`Filters`** / **`Map`** / **`Style(scm)...`**  
    `gimp menu` : **`フィルター`** / **`カラーマッピング`** / **`Style(scm)...`**
    * 現在のレイヤーを別のレイヤーの特徴で塗る。
    * 例: 家の画像とスパゲッティの画像を指定し、スパゲッティで描いた家を作る。  
    * `source of style`に指定した画像。その縮尺は結果に影響を及ぼす。

### うまくいかない時
#### 確認1: plug-ins folder
`gimp -> Edit -> Preference -> Folders -> Plug-ins` の `Plug-in Folders`。  
そのリストにあるフォルダを手動で開いて、どれか一つに `resynthesizer` ファイルがあることを確認。  
  `resynthesizer-scm/src/resynthesizer/resynthesizer`がそもそも存在しない場合は、ビルドに失敗している。

#### 確認2: script-fu folder
`gimp -> Edit -> Preference -> Folders -> Scripts` の `Script-Fu Folders`。  
そのリストにあるフォルダを手動で開いて、どれか一つに `plugin-heal-selection.scm` ファイルがあることを確認。  
gimpの初期設定では `/usr/local/lib/gimp/2.0/scripts` は一覧にない。  
追加してから「スクリプトを再読み込み」かgimpを再起動すると動くかも知れない。  
`./configure`実行時に`--prefix` を指定していない場合は上記のフォルダに`.scm`ファイルがインストールされる。

#### 確認3
`gimp -> Filters -> Script-Fu -> Script-Fu Console` に  
`plug-in-resynthesizer` と入力して [Enter]  
`#<CLOSURE>` と表示された場合は `resynthesizer`バイナリファイルのインストールは成功。

`script-fu-heal-selection` と入力して [Enter]  
`#<CLOSURE>` と表示された場合は `plugin-heal-selection.scm`スクリプトファイルのインストールは成功。

## 上流メモ: install path
bootchk/resynthesizer(2022-04-22 commit/ecfc4e7eca2080580029a2d37407e852a512ef2a 時点) で、  
`./configure && make && sudo make install` した場合に  
ファイルが配置される場所は
* `/usr/lib/gimp/2.0/plug-ins/resynthesizer-gui`
* `/usr/lib/gimp/2.0/plug-ins/resynthesizer`
* `/usr/local/share/resynthesizer/*` (help files)
* `/usr/local/lib/gimp/2.0/plug-ins/`下に
  * `plugin-heal-selection.py` `plugin-resynth-sharpen.py` `plugin-resynth-enlarge.py` `plugin-uncrop.py` `plugin-render-texture.py` `plugin-map-style.py` `plugin-heal-transparency.py` `plugin-resynth-fill-pattern.py`
* `/usr/local/share/locale/*/LC_MESSAGES/resynthesizer.mo`

(この結果は環境に寄り変わる)  
システムグローバル(`/usr/lib/`)に入るのは`configure.ac`で`pkg-config --variable=gimplibdir gimp-2.0`->`/usr/lib/gimp/2.0`を見ているから。  
インストール先を `/usr/local/`下か User Config(e.g: `~/.config/GIMP/2.10/plug-ins/`)に統一するか、`--prefix`に従うようにした方が分かりやすいのではないか？

`*.py`ファイルが`plug-ins/`にinstallされている。  

## scm版memo: install path
```
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-render-texture.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-resynth-fill-pattern.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-resynth-sharpen.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-heal-transparency.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-heal-selection.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-resynth-enlarge.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-uncrop.scm
${prefix}/lib/gimp/2.0/scripts/resynthesizer/plugin-map-style.scm
${prefix}/lib/gimp/2.0/plug-ins/resynthesizer_gui
${prefix}/lib/gimp/2.0/plug-ins/resynthesizer
${prefix}/lib/gimp/2.0/plug-ins/resynthesizer_gettext
${prefix}/share/resynthesizer/help/en/index.html
${prefix}/share/resynthesizer/help/en/gimp-help.xml
${prefix}/share/resynthesizer/help/images/wilber.png
${prefix}/share/locale/ja/LC_MESSAGES/resynthesizer.mo
${prefix}/share/locale/pt_BR/LC_MESSAGES/resynthesizer.mo
${prefix}/share/locale/ru/LC_MESSAGES/resynthesizer.mo
${prefix}/share/locale/es/LC_MESSAGES/resynthesizer.mo
${prefix}/share/locale/fr/LC_MESSAGES/resynthesizer.mo
```