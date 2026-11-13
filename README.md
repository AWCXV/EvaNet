# EvaNet [TPAMI 2026] 
This is the offical implementation for the paper titled "EvaNet: Towards More Efficient and Consistent Infrared and Visible Image Fusion Assessment"([Arxiv](https://arxiv.org/abs/2604.02896), [Paper](https://ieeexplore.ieee.org/document/11477151)).

<div align="center">
  <img src="icons/poster.jpg" width="1000px" />
</div>

### <img width="22" src="icons/announcement.png"> Announcement
- Apr 03, 2026: Our paper has been accepted by IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI).
- Apr 14, 2026: The online evaluation platform **EvaJudge** is now available: 👉 http://evanet.online:5001
- Apr 21, 2026: Results of TDFusion (CVPR 2025) have been added to the Public Leaderboard.
- Apr 21, 2026: (v1.1.3) Support visualization: click a method name to view its fusion examples.
- May 11, 2026: Results of [UPTP](https://arxiv.org/abs/2603.21820) (CVPR 2026) have been added to the Public Leaderboard.
- May 12, 2026: Results of [FusionRegister](https://arxiv.org/abs/2603.07667) (CVPR 2026) have been added to the Public Leaderboard.
- May 15, 2026: Results of [TEDFusion](https://github.com/Shaoyun2023/TEDFusion) (ICML 2026) have been added to the Public Leaderboard.
- May 16, 2026: Results of [SMLNet](https://arxiv.org/abs/2411.10679) (IJCV 2025, first attempt of manifold learning) have been added to the Public Leaderboard.
- May 27, 2026: Results of [ISFL](https://arxiv.org/abs/2603.23272) (cvpr 2026, an intervention-based method) have been added to the Public Leaderboard.
- Jun 05, 2026: Results of [LTOFusion](https://ieeexplore.ieee.org/abstract/document/11433513) (TIP 2026, a Learning-To-Optimize framework with flow matching) have been added to the Public Leaderboard.
- Jun 14, 2026: Results of [DSPFusion](https://ieeexplore.ieee.org/document/11559205) (TIP 2026, a dual prior guidance paradigm) have been added to the Public Leaderboard.
- Jun 21, 2026: Results of [PBFNet](https://ieeexplore.ieee.org/document/11511378?utm_source=chatgpt.com) (TPAMI 2026, Image Fusion Based on Prior Information) have been added to the Public Leaderboard.
- Jun 27, 2026: Results of [EFRUF](https://ieeexplore.ieee.org/document/11359013) (TPAMI 2026, A General Image Fusion Approach Exploiting Gradient Transfer Learning and Fusion Rule Unfolding) have been added to the Public Leaderboard.
- Jul 11, 2026: Results of [TITA](https://arxiv.org/abs/2504.05164) (ICCV 2025, Balancing Task-invariant Interaction and Task-specific Adaptation for Unified Image Fusion) have been added to the Public Leaderboard.
- Aug 12, 2026: Results of [TPOFusion](https://openaccess.thecvf.com/content/CVPR2026/html/Su_Fusion_in_Your_Way_Aligning_Image_Fusion_with_Heterogeneous_Demands_CVPR_2026_paper.html) (CVPR 2026, Fusion in Your Way: Aligning Image Fusion with Heterogeneous Demands via Direct Preference Optimization) have been partially (fail to implement TNO dataset) added to the Public Leaderboard.
- Aug 17, 2026: Results of [TextFuse](https://ieeexplore.ieee.org/abstract/document/11432942) (TMM 2026, TextFuse: Text Information Guided Infrared and Visible Image Fusion) have been added to the Public Leaderboard.
- Aug 30, 2026: Results of [SCSFusion](https://ieeexplore.ieee.org/abstract/document/11329495) (TMM 2026, Multi-scale Spatial Channel Joint Representation for General Multi-modality Image Fusion with Self-supervision) have been added to the Public Leaderboard.
- Nov 13, 2026:  (v1.1.6) Added a one-click CSV export feature, allowing users to download Public and Private Leaderboard results, including the currently selected metrics.

---
### <img width="22" src="icons/usage.png"> EvaJudge Usage

EvaJudge is an online evaluation platform for infrared and visible image fusion, powered by EvaNet. It enables **fast, consistent, and zero-setup evaluation** of fusion results.

 *You are welcome to submit your papers, results, and model weights for inclusion in the Public Leaderboard.*.

Benchmark datasets can be founded [here](https://pan.baidu.com/s/1MC-Grq3dEel8ZFIxi3Gbrw?pwd=nmdh).

 
 📮Email: chunyang_cheng@jiangnan.edu.cn ☎️WeChat: chengchunyang2016

<div align="center">
  <img src="images/public_leaderboard.jpg" width="1000px" />
</div>

#### 🔹 How to Use
1. Register an account [here](http://evanet.online:5001/#/register).
2. Log in and select a dataset (e.g., LLVIP, MSRS).
3. Upload your fusion results as a `.zip` file.
4. The system will automatically evaluate your results and return a full set of metrics within seconds.

#### 🔹 Submission Format
- The uploaded file must be a `.zip` archive.
- The archive should contain **only fused images** (no subfolders).
- File names must correspond to the dataset image indices (e.g., `1.jpg`, `2.jpg`, ..., `N.jpg`).

#### 🔹 Registration Policy
- Registration is restricted to **institutional (organization-affiliated) email addresses only**  (e.g., university or company domains).  



### <img width="22" src="icons/citation.png"> Citation
If this work is helpful to you, please cite it as:
```
@article{ChengEvaNetTPAMI2026,
  author={Cheng, Chunyang and Xu, Tianyang and Wu, Xiao-Jun and Zhou, Tao and Li, Hui and Tang, Zhangyong and Kittler, Josef},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence}, 
  title={EvaNet: towards More Efficient and Consistent Infrared and Visible Image Fusion Assessment}, 
  year={2026},
  volume={},
  number={},
  pages={1-18},
  keywords={Image fusion;quality assessment;efficient;unified;large language model},
  doi={10.1109/TPAMI.2026.3681958}}
```
