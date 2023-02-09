
# 特徴点と特徴点記述子
### 基底クラスfeatures2dの派生種  

| 手法名 | モジュール名 | 特徴点検出 | 局所特徴量 | 備考 |  
| :-- | :-- | --- | --- | :-- |   
| goodFeaturesToTrack | cv::GFTTDetector | ◯ | - | EigenValue法とHarris法 |
| AGAST | cv::AgastFeatureDetector | ◯ | - | - |
| FAST | cv::FastFeatureDetector | ◯ | - | - |
| MSER | cv::MSER | ◯ | - | - |
| BRISK | cv::BRISK | ◯ | ◯ | - |
| KAZE | cv::KAZE | ◯ | ◯ | - |
| ORB | cv::ORB | ◯ | ◯ | - |
| AKAZE | cv::AKAZE | ◯ | ◯ | - |

### 拡張モジュール(多分特許などが関係？)
| 手法名 | モジュール名 | 特徴点検出 | 局所特徴量 | 備考 |  
| :-- | :-- | --- | --- | :-- |
| Star | cv::xfeatures2d::StarDetector | ◯ | - | - |
| MSD | cv::xfeatures2d::MSDDetector | ◯ | - | - |
| LATCH | cv::xfeatures2d::LATCH | - | ◯ | - |
| LUCID | cv::xfeatures2d::LUCID | - | ◯ | - |
| BRIEF | cv::xfeatures2d::BriefDescriptorExtractor | - | ◯ | - |
| DAISY | cv::xfeatures2d::DAISY | - | ◯ | - |
| FREAK | cv::xfeatures2d::FREAK | - | ◯ | - |
| SIFT | cv::xfeatures2d::SIFT | ◯ | ◯ | - |
| SURF | cv::xfeatures2d::SURF | ◯ | ◯ | - |

# マッチング
| タイプ | 比較値 | Signature | 探索手法 | 対象手法 |
| :-- | :-- | :-- | :-- | :-- |
| BruteForce | L2ノルム | NORM_L2 | 全探索 | SIFT, SURFなど |
| BruteForce-1 | L1ノルム | NORM_L1 | 全探索 | SIFT, SURFなど | 
| BruteForce-Hamming | ハミング距離 | NORM_HAMMING | 全探索 | ORB, BRISK, BRIEFなど |
| BruteForce-Hamming(2) | ハミング距離(2) | NORM_HAMMING2 | 全探索 | ORB |
| FlannBased | flannアルゴリズムに基づく値 | - | 最近傍探索 | - |

# メソッド  
| メソッド名 | 内容 |
| :-- | :-- |
| match | 最も良い点を探す |
| knnMatch | 上位k個の最も良い点を探す |
| radiusMatch | 特徴量記述の空間で閾値以下の点を探す |
