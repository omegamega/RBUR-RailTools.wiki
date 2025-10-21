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

すべてのツールはUnityメニューからアクセスします。**Tools -> OmegaExpDesign - RBUR RailTools**以下にあります。

大前提として、RBURはUnityのCinemachineを利用してレールを配置する設計になっています。CinemachinePathを持つRail_Script付きオブジェクト(以下レール)で、双方向リスト(prevとnext)を構成することで、線路を形成します。CinemachinePathはベジエ曲線によって、曲線を描写します。詳しくはUnityの[CinemachineDollyマニュアル](https://docs.unity3d.com/ja/Packages/com.unity.cinemachine@2.6/manual/CinemachineDolly.html)を参照してください。

CinemachinePathには、CinemachineSmoothPathとCinemachinePathの2つの選択肢があり、基本的にはどちらにも対応していますが、個人的にはRBURでは細かなTangent設定のできる[CinemachinePath](https://docs.unity3d.com/ja/Packages/com.unity.cinemachine@2.6/manual/CinemachinePath.html)の利用を推奨しています。このツールでもWaypoint Adjustなどの一部ツールでTangent操作があり、SmoothPathの場合はそれらの機能を利用できません

RailToolsは、

* SnapToolによって(Cinemachineと)Rail_Script付きオブジェクトの移動、移動後のRail_Scriptのprev,next設定(=レールの接続作業)を半自動化
* 編集後の線路を、Rail_Scriptの双方向リストが正常に構成されているか、RailCheckerによって確認する

という2ステップで使うよう設計しています。

加えて、その他補助作業を行うツールという思想で設計をしています

## RailChecker

レールの正常性チェックツールです。

レールのprev,nextが正しく接続されているか、接続した上でCinemachinePath終端は密着しているか、などを検証し、接続状態が怪しいレールを列挙します。

基本的には線路を構成して、「さてテスト列車を走らせるぞ」という段階まで来たら実行しましょう。テスト対象レールが指定できますが、基本的には空のままで良いです。シーン中の全てのレールを検証します。既存の制作済みレイアウトでも効果を発揮するツールでしょう

まだまだ「レールとしては不適切だが、ツールで検知できない」漏れがあるとは思いますので、漏れパターンが見つかりましたらお知らせください。特にポイントまわりはまだざっくり判定になっています

## RailSnapTool

このツールの中でもっとも多機能な、レール敷設支援ツールです。GameObject Snap、Waypoint Snap,Waypoint Adjust、Visualize、は各機能のチェックボックスをオンにすることで機能がアクティブになります。レール編集中はこのアシストが強力に働くはずです
機能がアクティブの場合、全ての状況で処理が走るため、大規模プロジェクトでは処理が重いかもしれません。その場合はお知らせください。また既存大規模プロジェクトへの導入は慎重に行ってください

### GameObject Snap

本ツールのメイン機能、鉄道模型のようにレールをポトペタで配置&接続を可能にする機能です。ゲームオブジェクト単位でレールをドラックした時に、近くにいるレール終端(CinemachinePath終端)にスナップ(吸着)させます。

単一選択だけでなく、同一階層上での選択、レールを子に持つオブジェクトの選択などで一括移動も出来ます。例えば、ポイントレール周辺を纏めたprefabなど、複数のレールを纏めたゲームオブジェクトを一括して移動&移動先レールへ接続ができます。

Auto Connect&Disconnectがオンの場合は、移動開始時とスナップ後にレールのprev,nextを自動的に設定し、レールを接続します。

### Waypoint Snap

CinemachineのWaypoint編集時に、近くのレール終端にスナップ(吸着)させる機能です。GameObject Snap同様にAuto Connect&Disconnectがあり、自動的にレールを接続します。

Waypoint Snapをオンにしていると、接続済みレールのWaypointを編集する時に相手レールに引っ張られてWaypointが動かせなくなります。適時オフにするなどしてください。このあたりの振る舞いは要検討だとは思っていますが、悩みどころです

### Waypoint Adjust

CinemachineのWaypoint編集時に、Waypointを調整する機能群です。それぞれボタンを押すとWaypointを修正します

#### Endpoint Tangent

* 選択中の、prev/next側Tangentを接続先に合わせる
  * CinemachinePath(Smoothではない)の時、接続先レールにTangentをあわせて接続を滑らかにします。Tangent長さは維持されますが、角度が変わるため、線形は変わる可能性があります

#### Slope

* 全WaypointのTangent.Yを整え、滑らかな坂にする。スムース化(単純)
  * 登り/下り坂生成をアシストするツールです。各Waypointの高さYをいい感じすることで、坂がなだらかになります。上から見た線形(XZ平面)をだいたい維持したまま、滑らかなスロープにします。
  * 上から見た線形を編集し、各Waypoint.Y座標を編集した後、このボタンを押す、というワークフローを想定しています。途中でアップダウンを含むようなセクション向けです

* 始点と終点のY座標に基づいて、中間Waypoint.Yを編集して、均一なスロープにする(単純)
  * 登り/下り坂生成をアシストするツールです。始点と終点の高さを均一なスロープでつなげるよう、途中のWaypoint.YとTangent.Yを編集します。
  * 上の操作と異なるのは、中間Waypoint.Yを編集し、なだらかにすることです。始点と終点高さだけ編集して、単調登り/下りセクションを作りたい時向けです

#### Cant

* カント(カーブ区間において、内側にレールを傾ける)を設定します
  * カントを設定する(簡易)。Waypointの中間点全てで、曲度合いに基づいてWaypoint.Rollを設定します
  * Cant Angle　設定するRoll値です。在来線では5°ぐらいが最大と思われますが、VR酔いとの兼ね合いもあるでしょう。2°ぐらいが個人的おすすめです
  * Cant Threthold　Waypointでカーブと判定する角度です。前後のWaypointを見て、この度数以下であれば直線とみなし、カントを設定しません。
  * Roll設定はCinemachinePathの都合上、Waypoint上でしか設定できません。途中にWaypointのない/少ないS字カーブなどではうまく設定できないことがありますが、その場合はWaypointを増やしてください
  * Waypoint始点終点はRoll 0になります

### Visualize

SceneViewで常時有効なレール可視化機能です。選択レールのハイライト、オブジェクト名、長さ、勾配(‰表記)、終端の高さ表示(グローバル座標基準)があります

勾配表記は簡易です。途中がうねっていても平均勾配として算出しています(Waypointの両端の高さと長さのみから算出する単純仕様です)

### Rail Info

レールまたはレールを持つオブジェクト(配下にレールを持つ場合含む)選択時に、レール情報を表示します。現時点ではレール本数と累計長さがあります

## TrainFollower

Play時ClientSimモードで列車を走らせる時用の、シンプルな列車追跡機能です。追跡を開始すると、列車TrainをSceneビューで常に視界中央に捉え続けます。Auto Followがオンの場合は、走行中の列車を探し、targetを自動選択します

## TrainRerailer

レールに列車を乗せるツールです。Train.BogieRail_F/Rを編集し、Trainを移動させます。
かなりざっくりとした実装になっています。長い単一の直線レール上に列車を置いてください。カーブや短いレールでの操作は考慮されていません

## TrailFollower

UnityEditor上でのデバック操作用ツールです。動いているTrainをSceneViewで追跡し続けるようにします。
また、該当Trainの各種デバッグ情報を表示します。

## SimpleRailGenerator

簡易のレール生成ツール。

* StraightRail
  * 直線レールを生成します。Lengthは長さです
  * チャタリング対策に、終点始点近くに追加のWaypointを生成します
* CurveRail
  * カーブレールを生成します。半径Radiusで角度Angle分。
  * チャタリング対策に、Splitはそれなりの数値にしておくのをおすすめします

# 想定しているワークフロー

1. レール(Rail_Script)prefabを作る
1. レールをSceneに平面上に並べ、接続する
1. テスト車両の配置と試運転
1. レールのWaypoint.Yを編集するなどして、高低差を付ける
1. RailCheckerでレール検証
1. 走行試験
1. RailModelTilerでレールのモデルを生成する
1. RailModelLocatorで架線柱などレール付随物を生成する

TODO

# RBUR固有のTips

TODO

# 他ご意見バグ等あればお知らせください

TODO

# ライセンス

Omegamega
MIT