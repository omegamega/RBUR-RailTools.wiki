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

大前提として、RBURはUnityのCinemachineを利用してレールを配置する設計になっています。CinemachinePathを持つRail_Script付きオブジェクト(以下レール)で、双方向リスト(prevとnext)を構成することで、線路を形成します。RailToolsは、

* SnapToolによって(Cinemachineと)Rail_Script付きオブジェクトの移動、移動後のRail_Scriptのprev,next設定、CinemachineのWaypoint編集を強力にアシストすることで編集を容易にする
* 編集後の線路を、Rail_Scriptの双方向リストが正常に構成されているか、RailCheckerによって確認する

という2ステップで使うよう設計しています

## RailChecker

レールの正常性チェックツールです。

レールのprev,nextが正しく接続されているか、接続した上でCinemachinePath終端は密着しているか、などを検証し、接続状態が怪しいレールを列挙します。

基本的には線路を構成して、「さてテスト列車を走らせるぞ」という段階まで来たら実行しましょう。テスト対象レールが指定できますが、基本的には空のままで良いです。シーン中の全てのレールを検証します。既存の制作済みレイアウトでも効果を発揮するツールだと思います

まだまだ「レールとしては不適切だが、ツールで検知できない」漏れがあるとは思いますので、漏れパターンが見つかりましたらお知らせください。特にポイントまわりはまだざっくり判定になっています

## RailSnapTool

このツールの中でもっとも多機能な、レール敷設支援ツールです。GameObject Snap、Waypoint Snap,Waypoint Adjust、Visualize、は各機能のチェックボックスをオンにすることで機能が有効になります。レール編集中はこのアシストが強力に働くはずです

### GameObject Snap

本ツールのメイン機能、鉄道模型のようにレールをポトペタで配置&接続を可能にする機能です。ゲームオブジェクト単位でレールをドラックした時に、近くにいるレール終端(CinemachinePath終端)にスナップ(吸着)させます。単一選択だけでなく、同一階層上での選択、レールを子に持つオブジェクトの選択などで一括移動も出来ます。

Auto Connect&Disconnectがオンの場合は、移動開始時とスナップ後にレールのprev,nextを自動的に設定しなおすことで、レールを接続状態まで持っていきます

### Waypoint Snap

CinemachineのWaypoint編集時に、近くのレール終端にスナップ(吸着)させる機能です。GameObject Snap同様にAuto Connect&Disconnectがあります。

Waypoint Snapをオンにしていると、接続済みレールのWaypointを編集する時に相手レールに引っ張られてWaypointが動かせなくなります。適時オフにするなどしてください。このあたりの振る舞いは要検討だとは思っていますが、悩みどころです

### Waypoint Adjust

CinemachineのWaypoint編集時に、Waypointを調整する機能群です。それぞれボタンを押すとWaypointを修正します

* 選択中の、prev/next側Tangentを接続先に合わせる
* * CinemachinePath(Smoothではない)の時、接続先レールにTangentをあわせて接続を滑らかにします。Tangent長さは維持されますが、角度が変わるため、線形は変わる可能性があります
* 選択中の、全WaypointのTangentのYを整え、スロープにする(単純)
* * 上り/下り坂生成を簡略化するツールです。各Waypointの高さYをいい感じにし、押すことで坂がなだらかになります。TangentのYだけ編集するため、上から見た線形(XZ平面)はだいたい維持されるはずです。カーブやループ線でも均一なスロープが形成できます。


### Visualize

常時有効なレール可視化機能です。選択レールのハイライト、オブジェクト名、長さ、勾配(‰表記)、終端の高さ表示(グローバル座標基準)があります

勾配表記は簡易です。途中がうねっていても平均勾配として算出しています(Waypointの両端の高さと長さのみから算出する単純仕様です)

### Rail Info

レールまたはレールを持つオブジェクト(配下にレールを持つ場合含む)選択時に、レール情報を表示します。現時点ではレール本数と累計長さがあります

## TrainFollower

Play時ClientSimモードで列車を走らせる時用の、シンプルな列車追跡機能です。追跡を開始すると、列車TrainをSceneビューで常に視界中央に捉え続けます。Auto Followがオンの場合は、走行中の列車を探し、targetを自動選択します

## TrainRerailer

レールに列車を乗せるツールです。Train.BogieRail_F/Rを編集し、Trainを移動させます。
かなりざっくりとした実装になっています。長い単一の直線レール上に列車を置いてください。カーブや短いレールでの操作は考慮されていません

# 他ご意見バグ等あればお知らせください

# ライセンス

MIT