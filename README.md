# 🌌 3D 太阳系模型 — Solar System 3D

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Three.js](https://img.shields.io/badge/Three.js-3D-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)

**纯前端 · 真实纹理 · 交互式天文教学 — 一个基于 Three.js 构建的沉浸式 3D 太阳系模型**

</div>

![太阳系模型截图](solar-system-screenshot.png)

> **📸 截图展示**: 太阳、八大行星及轨道,真实纹理映射,支持交互操作(拖拽/缩放/点击)。

---

## ✨ 功能特性

### 🪐 沉浸式 3D 行星系统
- **真实纹理贴图** — 每颗行星都使用 NASA 公开的卫星纹理图像(包括地球的云层和夜面灯光)
- **高精度物理数据** — 行星大小、轨道半径、公转/自转速度、温度、大气成分等均基于 NASA 官方数据
- **土星环系统** — 精细的环状纹理与半透明冰尘散射层
- **地球特殊效果** — 云层独立旋转 + 夜面城市灯光(Shader 实现)

### 🎮 交互操作
| 操作 | 效果 |
|------|------|
| 🖱 左键拖拽 | 旋转视角 |
| 🔄 滚轮 | 远近缩放 |
| 👆 点击行星 | 近景观察 + 显示详细信息 |
| 🔽 底部导航 | 快速切换行星 |

### 🌠 天文现象模拟
点击左侧面板可触发经典天象重排:

| 现象 | 说明 |
|------|------|
| **九星连珠** | 八大行星排列在太阳同一侧 |
| **五星连珠** | 水金地火木五颗肉眼可见行星排成弧线 |
| **金星凌日** | 金星运行到地球与太阳之间 |
| **火星冲日** | 地球-火星-太阳排成一线,火星最近最亮 |
| **木星合土星** | 两大巨行星在天空视角重合("大合") |

### 🎛 控制面板
- **公转速度** — 可自由调节 0~5x
- **轨道/标签开关** — 显示或隐藏轨道线与行星名称
- **暂停/播放** — 暂停公转动画,仔细端详
- **近景/远景** — 一键切换观察距离
- **补光开关** — 开启或关闭辅助照明
- **自转/锁面** — 切换行星自转动画

### 📋 行星信息面板
点击任意行星,弹出详细数据面板,包含:
- 直径 | 质量 | 表面重力
- 距太阳距离 | 公转/自转周期
- 自转倾角 | 平均温度
- 大气成分 | 卫星数量
- 文字科普介绍

---

## 🚀 快速开始

### 方式一: 直接打开(推荐)
由于项目完全基于纯前端技术,无后端依赖,你只需要:

1. 下载或克隆仓库
2. 用浏览器直接打开 `index.html` 文件

```
git clone https://github.com/liuwenyang110/solar-system-3d.git
cd solar-system-3d
# 直接双击 index.html 即可运行
```

### 方式二: 本地服务器
部分浏览器(如 Chrome)对 `file://` 协议的纹理加载有限制,推荐用本地服务器:

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# 然后访问 http://localhost:8000
```

---

## 🛠 技术栈

- **[Three.js](https://threejs.org/)** — 3D 渲染引擎
- **Three.js 后期处理** — UnrealBloomPass 泛光/辉光效果
- **Shader 自定义材质** — 地球夜面灯光、行星大气辉光
- **纯 Canvas 2D** — 加载动画(独立渲染,不依赖 Three.js)
- **纹理映射** — Equirectangular 星空背景 + UV 重映射环纹理

### 纹理来源
所有纹理来自 NASA 和行星探测任务公开数据:
- 星空背景: 银河系全景图
- 行星纹理: NASA/JPL 卫星图像
- 土星环: Cassini 探测器图像合成

---

## 🏫 教学应用场景

- **中小学天文课程** — 直观展示行星轨道、相对大小和颜色差异
- **地理/科学课** — 查看地球的海洋、大陆、云层和夜面灯光
- **天文科普展览** — 交互式触屏展示,吸引观众参与
- **编程教学** — Three.js 入门学习案例,展示 3D 场景搭建、纹理映射、交互实现

---

## 📁 项目结构

```
solar-system-3d/
├── index.html               # 主程序(单文件,所有代码)
├── textures/                # 纹理资源目录
│   ├── sun.jpg              # 太阳
│   ├── mercury.jpg          # 水星
│   ├── venus.jpg            # 金星
│   ├── earth.jpg            # 地球
│   ├── earth_clouds.jpg     # 地球云层
│   ├── earth_night.jpg      # 地球夜面灯光
│   ├── mars.jpg             # 火星
│   ├── jupiter.jpg          # 木星
│   ├── saturn.jpg           # 土星
│   ├── saturn_ring.png      # 土星环
│   ├── uranus.jpg           # 天王星
│   ├── neptune.jpg          # 海王星
│   └── stars_milky_way.jpg  # 银河星空背景
├── solar-system-screenshot.png
├── README.md
└── .gitignore
```

---

## 📜 许可

本项目基于 MIT 协议开源 — 详见 [LICENSE](LICENSE) 文件。

---

## 🙏 鸣谢

- **NASA Solar System Exploration** — 行星物理参数数据
- **NASA/JPL** — 行星纹理图像
- **Three.js 社区** — 优秀的三维渲染框架

---

<div align="center">
  <sub>如果对你有帮助,欢迎 ⭐ Star ~</sub>
</div>
