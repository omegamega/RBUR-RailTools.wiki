## SimpleRailGenerator

簡易のレール生成ツール。

* StraightRail
  * 直線レールを生成します。Lengthは長さです
  * チャタリング対策に、終点始点近くに追加のWaypointを生成します
  * Waypoint数は3または4で固定です
* CurveRail
  * カーブレールを生成します。半径Radiusで角度Angle度。
  * SplitはAngle=360の時の分割数
    * チャタリング対策に、Splitはそれなりに多めの数値にしておくのをおすすめします。デフォルト24
  * Waypointの始点終点以外、Cant(Easy)の値をWaypointのRollに設定し、カントを簡易的に表現します。(緩和曲線なし)
    * RailSnapToolのCant機能同様です
