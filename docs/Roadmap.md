
## 🎓 完整学习路线规划

### **总体时间线：12个月 → 空间智能专家**

---

## 📅 Phase 1: 基础能力建设 (Month 1-3)

### **Month 1: 3D深度学习速成**

#### **Week 1-2: NeRF理论与实践**
```
理论学习 (每天1-2小时)：
□ 精读NeRF原论文 (2-3遍)
□ 理解体渲染 (Volume Rendering) 的数学原理
□ 学习位置编码 (Positional Encoding)

实战项目：
□ 安装nerfstudio: pip install nerfstudio
□ 用你的机器人录制一段视频（围绕场景转一圈）
□ 训练第一个NeRF模型
□ 可视化重建结果

输出：
□ 博客：《SLAM工程师的NeRF第一课》
□ GitHub代码：nerf_experiments/
□ 对比：NeRF vs 传统3D重建（精度、速度）
```

#### **Week 3-4: 3D Gaussian Splatting**
```
理论学习：
□ 精读3DGS论文
□ 理解：为什么比NeRF快100倍？
□ 学习3D高斯的数学表示

实战项目：
□ 安装3DGS: https://github.com/graphdeco-inria/gaussian-splatting
□ 用同样的场景训练3DGS
□ 对比NeRF vs 3DGS（渲染速度、质量）

输出：
□ 技术报告：NeRF vs 3DGS in Robotics
□ Demo视频：实时渲染效果
□ 分析：哪种更适合导航？
```

**Month 1 Checkpoint**:
- ✅ 理解神经3D表征的原理
- ✅ 能够训练和部署NeRF/3DGS
- ✅ 有2篇技术博客

---

### **Month 2: 世界模型基础**

#### **Week 5-6: 视频预测模型**
```
理论学习：
□ 精读DreamerV3论文
□ 理解RSSM (Recurrent State-Space Model)
□ 学习VAE在世界模型中的作用

实战项目：
□ 用你的导航数据训练简单的视频预测模型
□ 输入：过去5帧 + 动作
□ 输出：预测下一帧
□ 评估：L2 loss, SSIM, FVD

输出：
□ 代码：world_model/video_prediction/
□ 可视化：预测vs真实的对比
□ 分析：模型在哪些情况下失效？
```

#### **Week 7-8: Navigation World Models**
```
理论学习：
□ 精读NWM论文 (CVPR 2025)
□ 理解：如何用世界模型做规划？
□ 学习Diffusion Transformer架构

实战项目：
□ 实现简化版NWM
□ 用世界模型评估多条候选路径
□ 选择预测结果最安全的路径

输出：
□ 代码：world_model/nwm_planning/
□ 实验：NWM规划 vs 传统A*
□ 博客：《世界模型如何改变导航规划》
```

**Month 2 Checkpoint**:
- ✅ 理解世界模型的原理和训练
- ✅ 能够用世界模型辅助规划
- ✅ 有初步的world_model模块

---

### **Month 3: 强化学习与端到端**

#### **Week 9-10: RL基础**
```
理论学习：
□ CS285前10讲 (每天1讲)
□ 理解SAC、PPO算法
□ 学习off-policy vs on-policy

实战项目：
□ 用Stable-Baselines3训练导航agent
□ 环境：Isaac Sim或Habitat
□ 任务：Point-to-Point导航

输出：
□ 代码：rl_navigation/
□ 学习曲线分析
□ Demo视频
```

#### **Week 11-12: 端到端导航**
```
实战项目：简化版端到端系统
□ 输入：RGB-D图像 + 目标位置
□ 网络：CNN + Transformer
□ 输出：速度指令 (v, ω)
□ 训练：模仿学习（从Nav2轨迹）

测试：
□ 在仿真环境测试成功率
□ 在真实机器人测试
□ 对比：端到端 vs Nav2

输出：
□ 完整的端到端系统
□ 性能对比报告
□ 失败案例分析
```

**Month 3 Checkpoint**:
- ✅ 理解RL和端到端学习
- ✅ 有一个能跑的端到端导航系统
- ✅ 完成Phase 1的README里程碑

---

## 📅 Phase 2: 混合系统设计 (Month 4-6)

### **核心项目：三层混合架构**

#### **Week 13-14: 系统架构设计**
```
设计文档：
□ 画出详细的系统架构图
□ 定义：什么时候切换tier？
□ 设计监控指标（confidence、safety、latency）

技术选型：
□ Tier 1: 使用哪个世界模型架构？
□ Tier 2: 如何融合传统+AI？
□ Tier 3: Nav2的配置优化

输出：
□ 设计文档：docs/architecture.md
□ 原型代码框架
```

#### **Week 15-18: 核心实现**
```
Tier 1 - AI规划器：
□ 集成NeRF/3DGS做场景理解
□ 用世界模型预测未来轨迹
□ 用RL策略生成动作

Tier 2 - 混合规划器：
□ 世界模型提供cost prediction
□ 传统规划器做backup
□ 设计fusion策略

Tier 3 - 传统规划器：
□ 优化Nav2配置
□ 确保低延迟（<50ms）

关键：切换逻辑
□ 实现SystemMonitor类
□ 定义切换条件（confidence阈值）
□ 实时logging
```

#### **Week 19-24: 测试与优化**
```
数据采集：
□ 在真实机器人上录制100+小时数据
□ 包含各种边界case

系统测试：
□ 单元测试（每个tier）
□ 集成测试（切换逻辑）
□ 压力测试（极端场景）

性能优化：
□ Profiling找瓶颈
□ 优化推理延迟（模型量化、TensorRT）
□ 优化资源占用（CPU绑核）

输出：
□ 完整可运行的系统
□ 性能benchmark报告
□ 开源到GitHub
```

**Phase 2 Deliverable**:
- ✅ 工业级混合导航系统
- ✅ GitHub stars目标：50+
- ✅ 技术论文草稿

---

## 📅 Phase 3: 深化与扩展 (Month 7-9)

### **选择一个深化方向**

#### **Option A: 多模态融合（推荐）**
```
目标：不只是RGB-D，融合LiDAR + Camera + IMU + Force

Week 25-27:
□ 研究多模态Transformer (如PerceiveIO)
□ 设计融合架构
□ 处理不同频率的传感器

Week 28-30:
□ 训练多模态世界模型
□ 对比：单模态 vs 多模态
□ 分析：哪种传感器对哪类场景最重要？

Week 31-33:
□ 真实机器人验证
□ 极端测试：屏蔽某个传感器
□ 展示鲁棒性

输出：
□ 论文：Multi-Modal Spatial Intelligence for Navigation
□ 投稿：IROS 2026
```

#### **Option B: 长时距规划**
```
目标：从短期反应式导航 → 长期任务规划

Week 25-33:
□ 研究分层强化学习
□ 高层：任务规划（去哪些房间、按什么顺序）
□ 低层：局部导航
□ 集成世界模型做模拟规划

输出：
□ 演示：机器人完成多步骤任务
□ 如："去厨房拿咖啡，然后去书房送给我"
```

#### **Option C: 语义导航**
```
目标：理解场景语义，支持自然语言指令

Week 25-33:
□ 集成视觉-语言模型（如CLIP）
□ 场景理解："这是厨房"、"那是沙发"
□ 支持指令："去最近的充电桩"

输出：
□ Demo：语言控制的导航
□ 开源VLM+Navigation的集成方案
```

**Phase 3 Checkpoint**:
- ✅ 在某个方向有深度突破
- ✅ 至少1篇论文投稿
- ✅ 技术影响力扩大

---

## 📅 Phase 4: 品牌建设与求职 (Month 10-12)

### **Month 10: 作品集完善**

#### **GitHub优化**
```
□ 完善README（加入demo视频、benchmark结果）
□ 写详细的文档（API doc、tutorials）
□ 录制5分钟项目介绍视频
□ 提交到awesome-robotics等列表
□ 目标：100+ stars
```

#### **技术博客系列**
```
必写5篇：
1. 《从SLAM到空间智能：我的转型之路》
2. 《工业级混合导航系统设计实践》
3. 《世界模型在机器人导航中的应用》
4. 《深度解析：NeRF vs 3DGS in Robotics》
5. 《端到端导航的12个踩坑记录》

发布平台：
□ 知乎（中文，触达国内公司）
□ Medium（英文，触达海外公司）
□ 个人博客（展示专业性）

目标：每篇500+阅读
```

#### **演讲/分享**
```
□ 在公司内部分享（建立内部影响力）
□ 投稿ROS Meetup（社区认可）
□ 录制YouTube/B站教程（长期影响力）