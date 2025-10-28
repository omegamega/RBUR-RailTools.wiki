<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/screenshot_railsnaptool.png" width="50%">

# GameObject Snap

<a href="https://www.youtube.com/watch?v=6bLsrOx7DAw" target="_blank">
<img src="https://github.com/omegamega/RBUR-RailTools/wiki/images/description_snaptool.gif"></a>

本ツールのメイン機能、鉄道模型のようにレールをポトペタで配置&接続を可能にする機能です。ゲームオブジェクト単位でレールをドラックした時に、近くにいるレール終端(CinemachinePath終端)にスナップ(吸着)させます。

単一選択だけでなく、同一階層上での選択、レールを子に持つオブジェクトの選択などで一括移動も出来ます。例えば、ポイントレール周辺を纏めたprefabなど、複数のレールを纏めたゲームオブジェクトを一括して移動&移動先レールへ接続ができます。

Auto Connect&Disconnectがオンの場合は、移動開始時とスナップ後にレールのprev,nextを自動的に設定し、レールを接続します。

# Waypoint Snap

CinemachineのWaypoint編集時に、近くのレール終端にスナップ(吸着)させる機能です。GameObject Snap同様にAuto Connect&Disconnectがあり、自動的にレールを接続します。

Waypoint Snapをオンにしていると、接続済みレールのWaypointを編集する時に相手レールに引っ張られてWaypointが動かせなくなります。適時オフにするなどしてください。このあたりの振る舞いは要検討だとは思っていますが、悩みどころです

# Waypoint Adjust

CinemachineのWaypoint編集時に、Waypointを調整する機能群です。それぞれボタンを押すとWaypointを修正します

## Endpoint Tangent

* 選択中の、prev/next側Tangentを接続先に合わせる
  * CinemachinePath(Smoothではない)の時、接続先レールにTangentをあわせて接続を滑らかにします。Tangent長さは維持されますが、角度が変わるため、線形は変わる可能性があります

## Slope

* 全WaypointのTangent.Yを整え、滑らかな坂にする。スムース化(単純)
  * 登り/下り坂生成をアシストするツールです。各Waypointの高さYをいい感じすることで、坂がなだらかになります。上から見た線形(XZ平面)をだいたい維持したまま、滑らかなスロープにします。
  * 上から見た線形を編集し、各Waypoint.Y座標を編集した後、このボタンを押す、というワークフローを想定しています。途中でアップダウンを含むようなセクション向けです

* 始点と終点のY座標に基づいて、中間Waypoint.Yを編集して、均一なスロープにする(単純)
  * 登り/下り坂生成をアシストするツールです。始点と終点の高さを均一なスロープでつなげるよう、途中のWaypoint.YとTangent.Yを編集します。
  * 上の操作と異なるのは、中間Waypoint.Yを編集し、なだらかにすることです。始点と終点高さだけ編集して、単調登り/下りセクションを作りたい時向けです

## Cant

* カント(カーブ区間において、内側にレールを傾ける)を設定します
  * カントを設定する(簡易)。Waypointの中間点全てで、曲度合いに基づいてWaypoint.Rollを設定します
  * Cant Angle　設定するRoll値です。在来線では5°ぐらいが最大と思われますが、VR酔いとの兼ね合いもあるでしょう。2°ぐらいが個人的おすすめです
  * Cant Threthold　Waypointでカーブと判定する角度です。前後のWaypointを見て、この度数以下であれば直線とみなし、カントを設定しません。
  * Roll設定はCinemachinePathの都合上、Waypoint上でしか設定できません。途中にWaypointのない/少ないS字カーブなどではうまく設定できないことがありますが、その場合はWaypointを増やしてください
  * Waypoint始点終点はRoll 0になります

# Visualize

SceneViewで常時有効なレール可視化機能です。選択レールのハイライト、オブジェクト名、長さ、勾配(‰表記)、終端の高さ表示(グローバル座標基準)があります

勾配表記は簡易です。途中がうねっていても平均勾配として算出しています(Waypointの両端の高さと長さのみから算出する単純仕様です)

# Rail Info

レールまたはレールを持つオブジェクト(配下にレールを持つ場合含む)選択時に、レール情報を表示します。現時点ではレール本数と累計長さがあります
