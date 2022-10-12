![a](https://user-images.githubusercontent.com/98047095/195295554-a69cae60-25ca-456a-ad91-ad9743bf9bc9.jpg)

2022年時点で
* gimp python-fu (python2) の先行きが不安。python3が導入されても仕様不安定が続きそう。
* flatpak版を導入したくない(これにはpython2が含まれている)

https://github.com/bootchk/resynthesizer の python-fu部分を script-fu(tiny-scheme) に書き換えるフォークです。先祖返りとも呼ぶ。  

進捗
* plugin-heal-selection.scm: 済

## INSTALL
インストール方法は上流の resynthesizer に準じます。(`./configure && make && sudo make install`)  
`Heal Selection`を使うには最低限、
* `resynthesizer`バイナリファイルがプラグインフォルダのどれかにあること
* `plugin-heal-selection.scm`スクリプトファイルがスクリプトフォルダのどれかにあること

その上でこの2つをgimpが認識している必要があります。  
### うまくいかない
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
インストール先を `/usr/local/`下か User Config(e.g: `~/.config/GIMP/2.10/plug-ins/`)に統一した方がよくないか？  

`*.py`ファイルが`plug-ins/`にinstallされている。  
`plug-ins/`下に`*.scm`を置いても読み込まれない。
`PluginScripts/Makefile.am` を変更。install先を `scripts`へ。  
