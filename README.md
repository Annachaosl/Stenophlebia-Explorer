# Stenophlebia-Explorer
Stenophlebia Explorer
# 🦋 S-Ex: Stenophlebia Explorer — 仿生智能机器人算法平台

> 基于晚侏罗世蜻蜓“狭翅蜻蜓”(Stenophlebia) 的仿生智能机器人系统，融合脑机接口、人文社科知识库、多模态运动控制与MoE混合专家模型。

## 🚀 技术栈

- **核心语言**: C (性能关键模块) + Rust (安全封装、并发调度)
- **加速计算**: MPI (分布式行为模拟) + CUDA (流体/动力学/MoE推理)
- **仿真引擎**: Gazebo (ROS2), MuJoCo, PyBullet
- **AI架构**: MoE (Mixture of Experts) 混合专家模型
- **服务接口**: FastAPI + MySQL + REST API
- **部署平台**: ADLINK 工业AI平台 (DLAP-2000 / NEON-2000)
- **开源协议**: GPL v3

## 📁 目录结构

详见 `/docs/architecture.md`

## 🛠️ 编译与运行

```bash
make all                  # 编译核心库
cd services/fastapi_app && uvicorn main:app --host 0.0.0.0 --port 8000
python simulations/gazebo/launch/s_ex_gazebo.launch.py