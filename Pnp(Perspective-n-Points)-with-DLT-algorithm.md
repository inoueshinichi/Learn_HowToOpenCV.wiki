### 参考
+ PnP https://docs.opencv.org/4.7.0/d5/d1f/calib3d_solvePnP.html
+ Some methods https://docs.opencv.org/4.7.0/d9/d0c/group__calib3d.html#ga17491c0282e4af874f6206a9166774a5

### OpenCV Pose Estimation Methods
| メソッド名 | 内容 |
| :-- | :-- |
| cv::solvePnP() | 3D-2D対応点によるPnp問題の基本メソッド |
| cv::solveP3P() | with cv::SOLVEPNP_P3P, cv::SOLVEPNP_AP3P. この関数は再投影誤差を昇順ソートで出力する. |
| cv::solvePnPGeneric() | GenericなPnPメソッド |
| cv::solvePnPRansac() | with RANSAC |
| cv::solvePnPRefineLM() | with optimizer; LM(Levenberg-Marquart)法 |
| cv::solvePnPRefineVVS() | with optimizer; VVS(Virtual Visual Servoing) ガウス・ニュートン法 |
