Welcome to the OS_TrueWork wiki!<br>
著者のgithub<br>
[サポート](https://github.com/uchan-nos/os-from-zero)<br>
[MIKAN OS 完成版](https://github.com/uchan-nos/mikanos)<br>
[ビルド](https://github.com/uchan-nos/mikanos-build)<br>

### 進捗
[進捗のページ](https://github.com/Shion-Serizawa/Made_OS_myself/wiki/%E9%80%B2%E6%8D%97(1~10%E6%97%A5%E7%9B%AE))

# 詰まった場所その1 Hex Editorの問題点
間違えたときに修正したあと、時々+(新しいバイナリを書き始める場所)がでなくて困った。
中途半端だと出たりなど、条件が見つかったらここに記そうと思う。
とりあえずは、VScode再起動か、ファイルを開き直すと治る。

# 詰まった場所その2 QEMUとXクライアント
<br>VcXsrv<br>
マカフィーなので、特殊な操作とDISPLAYのIPの設定が必要だった。<br>↓参考リンク<br>
[https://qiita.com/hana_shin/items/4ccf9d53aecd290d2cbb](https://qiita.com/hana_shin/items/4ccf9d53aecd290d2cbb) <br>
QEMUを使うときは、これをやろう「export DISPLAY=自分のPCのip:0.0」

# 詰まった場所その3 QEMUで開く
下のリンクにある、環境構築を飛ばしてた（泣）<br>
[環境構築-MIKAN OS](https://github.com/uchan-nos/mikanos-build)

# 詰まった場所その4 edk2内のbuildコマンド
`source edksetup.sh`をして、このファイルを読み込むことで使えるようになる<br>
なぜか初期化されたのかな？

# 詰まった場所その5 edk2内のbuildできない。
環境構築のtarget.txtを変更していなかった。

# 詰まった場所その6 エミュレータでの確認方法
デバッグされる`~/edk2/Build/MikanLoaderX64/DEBUG_CLANG38/X64`で、コマンド`~/osbook/devenv/run_qemu.sh Loader.efi`をする。

# 詰まった場所その8 make
MakeFileはその名前のまま作れば良いらしい。<br>
また、`source ~/osbook/devenv/buildenv.sh `をしないと、ライブラリのパスが通らないので、やらないといけない。
