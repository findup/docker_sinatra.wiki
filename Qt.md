# QTメモ

## レイアウト

ウィジェットを作ると最上位にレイアウトが一つ存在する。

## グラフ
QChartとQChartViewを使う。
QChartViewは表示用のプレースホルダのような感じ。

## カスタムウィジェットをQt Designerで使うための「格上げ」

Qt Designerに標準で用意されていないウィジェットは「格上げ」という方法でGUI上に配置することができる。
要は、カスタムウィジェットの親ウィジェットをプレースホルダ的に配置しておいて、それと実際のカスタムウィジェットを関連付けるような感じになる。

例えばグラフを表示するためのQChartViewウィジェットを配置する場合、以下のようにする。

* QChartViewはQGraphicsViewが親クラスなので、Qt Designer上ではGraphics Viewを配置する
* 配置したQGrachisViewを右クリックして格上げを選択
* クラス名に"QtCharts::QChartView"（クラス名は名前空間を全て指定）
* ヘッダファイル名に"QtCharts/qchartview.h"を入力（インクルードのパスはちゃんと指定）
* オブジェクト名は任意の名前を付ける（プログラム内で参照先となる）

そうすると、uiオブジェクトにchartviewのオブジェクトがぶら下がるので、それに対して操作をしてあげればOK。

(参考)
https://forums.linuxmint.com/viewtopic.php?t=252493

