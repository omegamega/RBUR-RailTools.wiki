# RBUR-RailTools
<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/screenshot00.png" width="50%">

RBUR-RailTools は VRCで鉄道シミュレートをするRBURこと[RigidBodyUdonRailway](https://booth.pm/ja/items/3727556)のための、VRCワールド作成補助ツール/UnityEditor拡張群です。[RigidBodyUdonRailway](https://booth.pm/ja/items/3727556)はfrou01さん開発です。

現在機能的にはアルファ～ベータぐらいの状態です。試す場合は既存プロジェクトを避け、新規プロジェクトで試すことをおすすめします。ドキュメントは順次書き足す予定です

# 動く環境

* Unity2022.3.22f1
* VCC/ALCOM経由でインストール
  * VRChat World SDK 3.8.2
* unitypackageの形でインストール
  * RigidBodyUdonRailway b3.4
* PackageManager経由でインストール
  * FBX Exporter

# インストール

unitypackageでインストール。OmegaExpDesign/RBUR RailTools以下に格納されます

# 各ツール使い方

すべてのツールはUnityメニューからアクセスします。Tools -> OmegaExpDesign - RBUR RailTools以下にあります。

大前提として、RBURはUnityのCinemachineを利用してレールを配置する設計になっています。CinemachinePathを持つRail_Script付きオブジェクト(以下レール)で、双方向リストを形成することで線路を形成します

## RailChecker

レールの正常性チェックツールです。

レールのprev,nextが正しく接続されているか、接続した上でCinemachinePath終端は密着しているか、などを検証し、接続状態が怪しいレールを列挙します。

まだまだ「レールとしては不適切だが、ツールで検知できない」漏れがあるとは思いますので、漏れパターンが見つかりましたらお知らせください。特にポイントまわりはまだざっくり判定になっています

## RailSnapTool

このツールの中でもっとも多機能な、レール敷設支援ツールです。GameObject Snap、Waypoint Snap,Waypoint Adjust、Visualize、は各機能のチェックボックスをオンにすることで機能が有効になります。

### GameObject Snap

本ツールのメイン機能、鉄道模型のようにレールをポトペタで配置&接続を可能にする機能です。ゲームオブジェクト単位でレールをドラックした時に、近くにいるレール終端(CinemachinePath終端)にスナップ(吸着)させます。単一選択だけでなく、同一階層上での選択、レールを子に持つオブジェクトの選択などで一括移動も出来ます。

Auto Connect&Disconnectがオンの場合は、移動開始時とスナップ後にレールのprev,nextを自動的に設定しなおすことで、レールを接続状態まで持っていきます

### Waypoint Snap

CinemachineのWaypoint編集時に、近くのレール終端にスナップ(吸着)させる機能です。GameObject Snap同様にAuto Connect&Disconnectがあります。

Waypoint Snapをオンにしていると、接続済みレールのWaypointを編集する時に相手レールに引っ張られてWaypointが動かせなくなります。適時オフにするなどしてください。このあたりの振る舞いは要検討だとは思っていますが、悩みどころです

### Waypoint Adjust

CinemachineのWaypoint編集時に、Waypointを調整する機能群です。それぞれボタンを押すとWaypointを修正します

### Visualize

常時有効なレール可視化機能です。選択レールのハイライト、オブジェクト名、長さ、勾配(‰表記)、高さ表示(グローバル座標基準)があります

### Rail Info

レールまたはレールを持つオブジェクト選択時に、レール情報を表示します。現時点ではレール本数と累計長さがあります

## TrainFollower

Play時ClientSimモードで列車を走らせる時用の、シンプルな列車追跡機能です。追跡を開始すると、列車TrainをSceneビューで常に視界中央に捉え続けます。Auto Followがオンの場合は、走行中の列車を探し、targetを自動選択します

## TrainRerailer

レールに列車を乗せるツールです。Train.BogieRail_F/Rを編集し、Trainを移動させます。
かなりざっくりとした実装になっています。長い単一の直線レール上に列車を置いてください。カーブや短いレールでの操作は考慮されていません

# 他ご意見バグ等あればお知らせください

# ライセンス

MIT