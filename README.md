# Webots 机械臂视觉分拣与传送仿真系统

基于 [Webots](https://cyberbotics.com/) 的六自由度协作机械臂仿真工程：末端摄像头采集场景图像，经 OpenCV 轮廓识别与手眼标定坐标变换后，由机械臂完成物料的抓取、分拣与放置；支持手动控制、自动抓取、顺序巡航三种工作模式。

## 演示视频

[`demos/demo-conveyor-sorting.mp4`](demos/demo-conveyor-sorting.mp4) —— 仿真运行录屏。

## 环境要求

- Webots R2023b 或更新版本
- Python 3（Webots 内置 Python 环境即可）
- Python 依赖：

  ```bash
  pip install robodyno>=1.7.1 opencv-python numpy Pillow
  ```

## 目录结构

```
.
├── controllers/                      # 机器人控制器
│   ├── word/                         # 世界控制器（Supervisor，后台检测物料位置并共享坐标）
│   ├── camera_capture_controller/    # 末端摄像头采集控制器（周期性采图并写入中间文件）
│   ├── robot_arm_controller/         # 机械臂控制器（GUI 控制、自动抓取、顺序巡航、视觉识别）
│   └── 通信中间文件/                  # 控制器之间共享的数据结构与运行时中间文件
├── protos/
│   ├── robocom_webots/               # 赛题物料/托盘模型与几何外形（STL）
│   └── robodyno_webots/              # Robodyno 机器人、关节、末端执行器等 PROTO 模型（Apache-2.0）
├── worlds/
│   └── 传动带搬运抓取.wbt             # 仿真场景
└── demos/
    └── demo-conveyor-sorting.mp4     # 演示录屏
```

## 快速开始

1. 启动 Webots。
2. 通过 `文件 → 打开世界` 选择 `worlds/传动带搬运抓取.wbt`。
3. 场景加载后，三个控制器会自动运行：
   - `word`：后台 Supervisor，检测物料位置并换算到机器人坐标系；
   - `camera_capture_controller`：采集末端摄像头图像；
   - `robot_arm_controller`：根据识别结果驱动机械臂完成抓取与分拣，GUI 窗口可切换工作模式。

## 控制器说明

- **世界控制器 `word`**：无 GUI，纯后台运行，读取场景中物料的世界坐标与姿态，通过中间文件与机械臂控制器共享。
- **采集控制器 `camera_capture_controller`**：初始化末端摄像头，周期采集图像并通过中间文件传输给识别流程。
- **机械臂控制器 `robot_arm_controller`**：
  - GUI 窗口支持关节/位姿手动调试；
  - 自动抓取模式：视觉引导下完成识别 → 坐标变换 → 逆运动学求解 → 抓取放置；
  - 顺序巡航模式：按预设路径点循环分拣；
  - 视觉识别基于 OpenCV 轮廓检测，包含物料识别器、托盘识别器与坐标转换器；手眼标定参数在 `参数标定` 目录下维护。

## 许可与第三方来源

- `protos/robodyno_webots/` 来源于 Robottime(Beijing) Technology Co., Ltd 的 robodyno Webots 模型，采用 **Apache License 2.0**，原始 LICENSE 与 README 已随目录保留。
- `protos/robocom_webots/` 为赛题配套物料与托盘几何模型，随本工程提供。
- 控制器代码在上述上游模板基础上修改而成。

> 说明：工程内保留了原有的中文目录与模块命名，若重命名目录或模块，需同步调整控制器之间的导入关系。
