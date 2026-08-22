# driver-safety-monitor

基于 RK3588 的车载 AI 安全监测与语音控制系统（端侧实时感知 — 风险动态累积 — PC 端认知分析 — 分级座舱干预）。

> 本仓库为**核心自研代码**版：仅包含端侧 C/Python 代码、LVGL 自研 UI 层与 PC 端分析服务。第三方依赖（LVGL 图形框架、RKNN Toolkit / rknpu2、RKNN 模型文件等）不入库，按下方说明获取。

---

## 项目简介

传统驾驶员监测系统（DMS）普遍存在"检测即报警、无法持续干预、缺乏行为理解"的痛点。本系统基于 RK3588 边缘计算平台，实现"**端侧实时感知 — 风险动态累积 — PC 端认知分析 — 分级座舱干预**"的智能驾驶认知决策闭环。

**端侧**融合 YOLOv8-Pose 姿态估计与 RetinaFace 人脸检测，结合车辆运动状态与环境传感，实现低头、离盘、打电话、嘴部风险等多行为实时监测；**PC 端**部署 DeepSeek 大模型，对风险事件序列做时序认知分析，生成可解释干预策略与驾驶员画像。

## 核心创新

1. **认知风险累积机制**：滑动窗口融合多行为时序特征，L1/L2/L3 三级风险动态升级，解决单帧误报与重复报警
2. **端云混合决策架构**：端侧 40ms 级实时预警 + 座舱级干预（安全兜底），PC 端非实时策略解释与画像更新，解耦协同
3. **可解释可追溯的端-PC 协同验证链路**：一键状态重置、多模块同步诊断、长时间稳定运行

## 目录结构

```
driver-safety-monitor/
├── edge/                         # RK3588 端侧
│   ├── cpp/                      # C/C++ 核心（自研）
│   │   ├── behavior_engine.cc    #   行为引擎：风险累积 + 分级决策
│   │   ├── retinaface.cc/.h      #   人脸检测
│   │   ├── postprocess.cc/.h     #   检测后处理
│   │   ├── yolov8-pose.h         #   姿态估计头文件
│   │   ├── gst_cam.c             #   GStreamer 摄像头采集进程
│   │   ├── v4l2_producer.c       #   V4L2 视频生产者
│   │   ├── motion_monitor.c      #   运动监测
│   │   ├── aht20_quick.c         #   AHT20 温湿度传感器
│   │   ├── mpu6050_test.c        #   MPU6050 姿态传感器
│   │   ├── env_monitor.c         #   环境监控
│   │   ├── voice_monitor.c       #   语音监测
│   │   ├── ui_display.c          #   状态显示
│   │   ├── fan/                  #   风扇控制 + PID 温控
│   │   ├── shared_mem.h          #   共享内存通信
│   │   └── start.sh / stop.sh    #   启停脚本
│   ├── python/                   # RKNN 模型转换（yolov8n-pose 量化）
│   └── lvgl_display/UI/          # LVGL 自研 UI 层
│       ├── main.c                #   UI 主程序
│       ├── ui_fatigue.c/.h       #   疲劳状态界面
│       ├── driver_state_engine_simple.c/.h  # 驾驶员状态引擎
│       └── lv_font_chinese_18.c  #   中文字库
├── pc/                           # PC 端认知分析
│   ├── edge_agent.py             #   端侧事件代理（Flask）
│   ├── deepseek_proxy.py         #   DeepSeek 大模型代理
│   ├── dashboard_neo.html        #   态势感知决策看板
│   └── start_edge_agent.bat      #   PC 端启动脚本
├── docs/                         # 作品设计报告
└── LICENSE
```

## 性能指标（实测）

| 指标项 | 实测值 |
|--------|--------|
| 摄像头采集帧率 | ~15.0 FPS |
| 单帧推理耗时 (NPU) | ~38.8–45 ms |
| 推理吞吐 | ~25 FPS |
| CPU 占用率 | ~9%–18% |
| NPU 占用率 | ~55%–65% |
| 系统温度 | ~45℃ |
| 云端认知延迟 | ~4.9–7.8 s |
| 一键恢复时间 | ~8–15 s |

## 部署说明

系统采用端-PC 协同架构，两端需同时运行。

### 端侧依赖（需自行获取）

- RK3588 开发板（Linux），Python 3.8+
- **RKNN Toolkit + rknpu2**：https://github.com/airockchip/rknn-toolkit2 （模型推理运行时，CMakeLists 引用 `3rdparty/` 目录）
- **LVGL 图形框架**：https://github.com/lvgl/lvgl （需放置到 `edge/lvgl_display/UI/lvgl/`）
- YOLOv8n-Pose + RetinaFace 的 RKNN 模型（模型文件不入库，用 `edge/python/convert.py` 从 ONNX 转换）

### PC 端依赖

- Python 3.8+，Flask，DeepSeek API Key（替换 `pc/start_edge_agent.bat` 中的 `YOUR_DEEPSEEK_API_KEY`）

### 启动

```bash
# PC 端
cd pc && python edge_agent.py

# 端侧（一键清场 + 保护期）
cd edge && ./start_demo.sh
```

## 相关链接

- 📄 [作品设计报告](docs/作品设计报告.pdf)
- 🎬 [Bilibili 演示视频：RK3588端侧AI实时监测 + DeepSeek认知决策](https://www.bilibili.com/video/BV16iM36dEdo/)
