# Welcome to the microMouse wiki!

## GitHub利用に必要なこと(このリポジトリの場合)
1. GitHubの登録([参考情報](https://techacademy.jp/magazine/6235))
2. アカウント名を管理者(ytgw)に連絡
3. 管理者が編集権限を付与

以上のことを実施すれば，WEBブラウザで[リポジトリ](https://github.com/ytgw/microMouse)に
アクセスしてファイルの作成・削除・編集が可能．

WEBブラウザからの編集方法は
[ここ](https://tech.a-listers.jp/2011/04/27/github%E3%81%A7%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E4%B8%8A%E3%81%8B%E3%82%89%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E7%B7%A8%E9%9B%86%E3%81%8C%E5%8F%AF%E8%83%BD%E3%81%AB%E3%81%AA%E3%82%8A/)
を参照

利便性の向上と高度な操作のためには以下が必要

+ Gitのインストール
+ GitのGUIクライアントのインストール

GUIクライアントによってはGitも自動でインストールされる．

## 状態確認方法と状態遷移
### 状態確認方法
+ LED0 点灯 : 初期状態(電源ON直後かつ壁情報なし)
+ LED1 点灯 : 探索走行状態(壁情報なしでの走行)
+ LED2 点灯 : 最速走行状態(壁情報ありでの走行)
+ LED3 点灯 : ゴール状態

### 状態遷移
+ switch0 押し込み : 全状態時で初期状態へ移行(壁情報のリセットと停止処理の実施)
+ switch1 押し込み : 初期状態時は探索走行状態へ移行，ゴール状態時は最速走行状態へ移行
+ switch2 押し込み : LEDとブザーとモータ停止処理後にプログラム終了(終了後再実行はコマンドラインから実施)

## その他参考情報
* [Raspberry Pi Mouse V2 マニュアル](http://resources.rt-net.jp/products/RPiM/raspberryPiMouseManual_2016_06_15.pdf)



<br><br><br><br>
<br><br><br><br>
***
### 以下はminoru-github/01_MicroMouse2016のコピー(2017年5月27日時点)
***

Welcome to the 01_MicroMouse2016 wiki!

なんか上手にWikiが使えないか検討中

* ラズパイ特有情報
 * [ラズベリーパイ：起動時に自動実行したい](http://torisky.com/%E3%83%A9%E3%82%BA%E3%83%99%E3%83%AA%E3%83%BC%E3%83%91%E3%82%A4%EF%BC%9A%E8%B5%B7%E5%8B%95%E6%99%82%E3%81%AB%E8%87%AA%E5%8B%95%E5%AE%9F%E8%A1%8C%E3%81%97%E3%81%9F%E3%81%84)
 * [Raspberry Pi 2 でPythonの設定をする。](http://ecoday.jp/898/raspberry-pi-2-%E3%81%A7python%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%82%92%E3%81%99%E3%82%8B%E3%80%82/)
* マイクロマウスお勉強
 * [マイクロマウスのアルゴリズムについて③](http://www.rt-shop.jp/blog/archives/3839)
* 環境情報
 * [今さら聞けない！GitHubの使い方【超初心者向け】](http://techacademy.jp/magazine/6235)
 * [GitHubのGUI版(コマンドラインでやるより分かりやすいのでおすすめ)](http://d.hatena.ne.jp/yohei-a/20160530/1464569198)
* Pythonおすすめ
 * [Jupyter Nootbookをwindowsで動かす](http://qiita.com/iwata-n@github/items/e1fdd5ae7e625c480bd7)
 * [Jupyterのショートカット](http://qiita.com/angelapy/items/998e99b2d0dc991c99f7)