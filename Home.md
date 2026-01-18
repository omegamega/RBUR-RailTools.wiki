# RBUR-RailTools
<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/screenshot00.png" width="50%">

RBUR-RailTools は VRCで鉄道シミュレートをする[RigidBodyUdonRailway](https://booth.pm/ja/items/3727556)(以下RBUR)のための、VRCワールド作成補助ツール/UnityEditor拡張群です。RigidBodyUdonRailwayはfrou01さん開発です。

現在機能的にはアルファ～ベータぐらいの状態です。試す場合は既存プロジェクトを避け、新規プロジェクトで試すことをおすすめします。ドキュメントは順次書き足す予定です

# 動作確認環境

* Unity2022.3.22f1
* VCC/ALCOM経由でインストール
  * VRChat World SDK 3.8.2
* unitypackageの形でインストール
  * RigidBodyUdonRailway b3.4
* PackageManager経由でインストール
  * FBX Exporter

# 設計思想

大前提として、**このツールはRBURをある程度理解している方向けです。** ツールを導入して利用する前に、RBURのサンプルシーン(VRCワールド)をUnityで開き、レールの敷設とレール同士の接続、車両で敷設した新規レール上を走行する…まであればグッド、理想を言えば分岐器(ポイント)ぐらいまでの経験を熟してあるとベストです。

RBURはUnityのCinemachinePathコンポーネントを利用してレールを配置する設計になっています。CinemachinePathを持つRail_Script付きオブジェクト(以下レール)で、双方向リスト(prevとnext)を構成することで、線路を形成します。CinemachinePathはいくつかのWaypointで構成されるベジエ曲線として機能します。CinemachinePathについて詳しくはUnityの[CinemachineDollyマニュアル](https://docs.unity3d.com/ja/Packages/com.unity.cinemachine@2.6/manual/CinemachineDolly.html)あたりを参照するとよいはずです、たぶん。

CinemachinePathには、CinemachineSmoothPathとCinemachinePathの2つの選択肢があり、基本的にはどちらにも対応していますが、個人的には細かなTangent設定のできる[CinemachinePath](https://docs.unity3d.com/ja/Packages/com.unity.cinemachine@2.6/manual/CinemachinePath.html)の利用を推奨しています。このツールでもWaypoint Adjustなどの一部ツールでTangent操作があり、SmoothPathを使用している場合はそれらの機能を利用できません。

RailToolsは、

* SnapToolによって(Cinemachineと)Rail_Script付きオブジェクトの移動、移動後のRail_Scriptのprev,next設定(=レールの接続作業)を半自動化
* 編集後の線路を、Rail_Scriptの双方向リストが正常に構成されているか、RailCheckerによって確認する

という2ステップで使うよう設計しています。

加えて、その他補助作業を行うツールという思想で設計をしています。以下のものがあります

* 直線/曲線といった基本形CinemachinePath付きRail_Scriptを生成する、SimpleRailGenerator

# インストール

unitypackageでインストール。OmegaExpDesign/RBUR RailTools以下に格納されます

# 各ツール使い方

すべてのツールはUnityメニューからアクセスします。**Tools -> OmegaExpDesign - RBUR RailTools**以下にあります。
<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/screenshot_unitymenu.png" width="50%">

## [RailChecker](https://github.com/omegamega/RBUR-RailTools/wiki/RailChecker)

<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/screenshot_railchecker.png" width="50%">

レールの正常性チェックツールです。

レールのprev,nextが正しく接続されているか、接続した上でCinemachinePath終端は密着しているか、などを検証し、接続状態が怪しいレールを列挙します。

基本的には線路を構成して、「さてテスト列車を走らせるぞ」という段階まで来たら実行しましょう。テスト対象レールが指定できますが、基本的には空のままで良いです。シーン中の全てのレールを検証します。既存の制作済みレイアウトでも効果を発揮するツールでしょう

まだまだ「レールとしては不適切だが、ツールで検知できない」漏れがあるとは思いますので、漏れパターンが見つかりましたらお知らせください。特にポイントまわりはまだざっくり判定になっています

## [RailSnapTool](https://github.com/omegamega/RBUR-RailTools/wiki/RailSnapTool)

このツールの中でもっとも多機能な、レール敷設支援ツールです。GameObject Snap、Waypoint Snap,Waypoint Adjust、Visualize、は各機能のチェックボックスをオンにすることで機能がアクティブになります。レール編集中はこのアシストが強力に働くはずです


<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/description_snaptool.gif">


機能がアクティブの場合、全ての状況で処理が走るため、大規模プロジェクトでは処理が重いかもしれません。その場合はお知らせください。また既存大規模プロジェクトへの導入は慎重に行ってください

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
  * Waypoint数は3または4で固定です
* CurveRail
  * カーブレールを生成します。半径Radiusで角度Angle分。
  * SplitはAngle=360の時の分割数
    * チャタリング対策に、Splitはそれなりに多めの数値にしておくのをおすすめします。デフォルト24
　* Waypointの始点終点以外、Cant(Easy)の値をWaypointのRollに設定し、カントを簡易的に表現します。(緩和曲線なしのカント)

# 想定しているワークフロー

1. レール(Rail_Script)prefabを作る
1. レールをSceneに平面上に並べ、接続する(RailStapToolを活用)
1. RailCheckerでレール検証
1. テスト車両の配置と試運転
1. レールのWaypoint.Yを編集する、RailSnapToolのスロープ機能など使って、高低差を付ける
1. 走行試験
1. RBURのRailModelTiler/Batcherでレールのモデルを生成する
1. RBURのRailModelLocatorで架線柱や橋脚などレール付随物を生成する

TODO

# RBUR固有のTips

TODO

# 他ご意見バグ等あればお知らせください

TODO

# ライセンス

Omegamega
MIT License