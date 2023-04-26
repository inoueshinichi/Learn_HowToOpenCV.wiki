### 参考
+ PnP https://docs.opencv.org/4.7.0/d5/d1f/calib3d_solvePnP.html
+ Some methods https://docs.opencv.org/4.7.0/d9/d0c/group__calib3d.html#ga17491c0282e4af874f6206a9166774a5

### PnP問題
+ 複数の対応点(3D点-2D点),カメラ内部キャリブレーション行列,レンズ歪みパラメータからカメラのPose行列を求める方法.
+ 基本は, DLTアルゴリズムにより`Ax=0`の同次連立方程式を導出し, 最小二乗法`min |Ax|`をSVD(特異値分解)で解く.
+ 初期値にレンズ歪みパラメータ, カメラ内部キャリブレーション行列を指定する.
+ 初期値の指定や最適化方法によって様々な手法が存在する.

### OpenCV Pose Estimation Methods
| メソッド名 | 内容 |
| :-- | :-- |
| cv::solvePnP() | 3D-2D対応点によるPnp問題の基本メソッド |
| cv::solveP3P() | with cv::SOLVEPNP_P3P, cv::SOLVEPNP_AP3P. この関数は再投影誤差を昇順ソートで出力する. |
| cv::solvePnPGeneric() | GenericなPnPメソッド |
| cv::solvePnPRansac() | with RANSAC |
| cv::solvePnPRefineLM() | with optimizer; LM(Levenberg-Marquart)法 |
| cv::solvePnPRefineVVS() | with optimizer; VVS(Virtual Visual Servoing) ガウス・ニュートン法 |


### PnP DLTアルゴリズム(優決定系のAx=0の同次連立方程式の解法)の種類
| 手法 | 内容 | 
| :-- | :-- |
| cv::SOLVEPNP_ITERATIVE | LM法による反復最適化. |
| cv::SOLVEPNP_P3P | 正確な4つの対応点でPnP問題を解く. |
| cv::SOLVEPNP_AP3P | P3P法の改良? |
| cv::SOLVEPNP_EPNP | 恐らくSVDでの効率的な解法 .|
| cv::SOLVEPNP_DLS | 非推奨(実装にバグあり). 現在使えない. |
| cv::SOLVEPNP_UPNP | 非推奨. 実装バグがあり, 不安定な数値解を出力する. 現在使えない. |
| cv::SOLVEPNP_IPPE | 共面(同一平面)上の3D点を使用した解法. |
| cv::SOLVEPNP_IPPE_SQUARE | IPPEの正方形マーカ特化版. 4つの共面(z=0)3D点が必要.<br> pt0(-width/2,+width,0)左上<br> pt1(+width/2,+width/2,0)右上<br> pt2(+width/2,-width/2,0)右下<br> pt3(-width/2,-width/2,0)左下<br> |
| cv::SOLVEPNP_SQPNP | 3つ以上の対応点が必要. |


### cv::SOLVEPNP_ITERATIVE
+ LM法による反復最適化
+ 画像点とcv::projectPoints()メソッドを使って物体点を投影した再投影点の距離の2乗誤差(再投影誤差)を最小化させるようなカメラのPoseパラメータ(R|T)を求める.
1. 非平面の物体点の初期解には, 少なくとも6つの対応点が必要. (DLTアルゴリズムを使用する)
2. 平面の物体点の初期解には, 少なくとも4つの対応点が必要. (ホモグラフィ分解を使用する)

### cv::SOLVEPNP_P3P
+ 『X.G Gao, X.-R. Hou, J.Tang, H-F.Chang "Complete Solution Classification for the Perspective Three Point Problem"』に基づく手法
+ 正確な4つの対応点が必要.

### cv::SOLVEPNP_AP3P
+ 『T.Ke, S.Roumeliots "An Efficient Algebratic Solution to the Perspective Three Point Problem"』に基づく手法
+ 必要対応点と解の精度はP3Pと同程度.

### cv::SOLVEPNP_EPNP
+ 『F.Moreno-Noguer, V.Lepetit and P.Fua "EPNP: Efficient Perspective n Point Camera Pose Estimation"』に基づく手法
+ cv::SOLVEPNP_DLSとcv::SOLVEPNP_UPNPは非推奨となり, これら2つが指定された場合, cv::SOLVEPNP_EPNPでPnP問題を解く.

### cv::SOLVEPNP_DLS
+ 現在使えない
+ 『J.Hesch and S.Roumeliots. "A Direct Least-Squares(DLS)Method for PnP"』に基づく手法

### cv::SOLVEPNP_UPNP
+ 現在使えない
+ 『A. Penate-Sanchez, J.Andrade-Cetto, F.Moreno-Noguer. "Exhaustive Linearization for Robust Camera Pose and Focal Length Estimation"』に基づく手法
+ カメラの内部キャリブレーションパラメータfx,fyも推定できる. ただし, 同じ値となる. その後, カメラ内部キャリブレーションパラメータを更新する.

### cv::SOLVEPNP_IPPE
+ 4つ以上の共面の物体点の対応点

### cv::SOLVEPNP_IPPE_SQUARE
+ cv::SOLVEPNP_IPPEを正方形マーカに特化したアルゴリズム
+ 正方形の共面な各角4点に対応する4つの対応点を準備する.

### cv::SOLVEPNP_SQPNP
+ 『G.Terzakis and M.Lourakis. "A Consistently Fast and Globally Optimal Solution to the Perspective n Point Problem"』に基づく手法
+ 3つ以上の対応点が必要.