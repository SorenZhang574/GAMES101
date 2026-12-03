# GAMES101 Homework

[GAMES101: 现代计算机图形学入门](https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html)（闫令琪）课程作业代码仓库，收录 **Assignment 0 – Assignment 8** 官方原始作业框架、配套模型/纹理素材、全部作业说明 PDF 以及 **Final Project** 说明文档。

每个作业保持与官方原版一致的**独立 CMake 工程**结构，统一适配 **WSL / Linux (Ubuntu + GCC/Clang)** 开发。

## 目录结构

```text
GAMES101/
├── Assignment0/        # 环境验证与 Eigen 基础矩阵变换
├── Assignment1/        # 旋转与投影 (MVP 变换)
├── Assignment2/        # 三角形光栅化与 Z-Buffer (MSAA)
├── Assignment3/        # Pipeline & Shading (Blinn-Phong / 纹理 / 凹凸 / 位移贴图)
├── Assignment4/        # Bézier 曲线 (de Casteljau 算法)
├── Assignment5/        # 光线与三角形相交 (Whitted-Style Ray Tracing)
├── Assignment6/        # 加速结构 (BVH / SAH)
├── Assignment7/        # 路径追踪 (Path Tracing / Cornell Box)
├── Assignment8/        # 质点弹簧系统 (Mass-Spring Rope Simulation)
├── FinalProject/       # 课程大作业目录（待实现）
└── docs/               # 作业说明 PDF (Assignment0–8 & Final_Project)
```

## 作业进度与清单

| 状态 | 作业 | 主题与核心内容 | 说明文档 | 主要依赖 | 默认构建目标 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| [ x ] | [Assignment0](./Assignment0) | 环境配置与 Eigen 向量/矩阵操作 | [Assignment0.pdf](./docs/Assignment0.pdf) | Eigen3 | `Transformation` |
| [ x ] | [Assignment1](./Assignment1) | 旋转矩阵与透视投影矩阵（MVP） | [Assignment1.pdf](./docs/Assignment1.pdf) | Eigen3, OpenCV | `Rasterizer` |
| [ ] | [Assignment2](./Assignment2) | 三角形光栅化、Z-Buffering 与反走样 | [Assignment2.pdf](./docs/Assignment2.pdf) | Eigen3, OpenCV | `Rasterizer` |
| [ ] | [Assignment3](./Assignment3) | 着色管线、Blinn-Phong、纹理/凹凸/位移贴图 | [Assignment3.pdf](./docs/Assignment3.pdf) | Eigen3, OpenCV | `Rasterizer` |
| [ ] | [Assignment4](./Assignment4) | Bézier 曲线与 de Casteljau 算法 | [Assignment4.pdf](./docs/Assignment4.pdf) | OpenCV | `BezierCurve` |
| [ ] | [Assignment5](./Assignment5) | Whitted-Style 光线追踪与射线-三角形求交 | [Assignment5.pdf](./docs/Assignment5.pdf) | C++17 (STL) | `RayTracing` |
| [ ] | [Assignment6](./Assignment6) | 包围盒求交与 BVH / SAH 加速结构 | [Assignment6.pdf](./docs/Assignment6.pdf) | C++17 (STL) | `RayTracing` |
| [ ] | [Assignment7](./Assignment7) | Monte Carlo 路径追踪（Cornell Box） | [Assignment7.pdf](./docs/Assignment7.pdf) | C++17 (STL) | `RayTracing` |
| [ ] | [Assignment8](./Assignment8) | 质点弹簧系统（显式/半隐式欧拉、Verlet 积分） | [Assignment8.pdf](./docs/Assignment8.pdf) | OpenGL, FreeType, X11, CGL | `ropesim` |
| [ ] | [FinalProject](./FinalProject) | 课程大作业 | [Final_Project.pdf](./docs/Final_Project.pdf) | 按选题自定 | — |

## Ubuntu / WSL 环境依赖参考

在 Ubuntu / WSL2 下配置编译环境时，可参考安装以下常见依赖包：

```bash
# 基础编译工具链与 HW0–HW7 依赖
sudo apt update
sudo apt install -y build-essential cmake libeigen3-dev libopencv-dev

# HW8 (CGL / OpenGL / GLFW / FreeType) 额外依赖
sudo apt install -y xorg-dev libglu1-mesa-dev libfreetype6-dev
```

## 单作业独立构建方法

每个作业目录均为独立的 CMake 工程，进入对应目录执行 out-of-source 构建即可：

```bash
cd Assignment1
mkdir -p build && cd build
cmake ..
make -j$(nproc)
./Rasterizer
```

> **WSL 开发建议**
> - 推荐在 WSL 原生文件系统（如 `~/workspace/GAMES101`）下 `git clone` 本仓库进行编译与渲染，相比直接操作 `/mnt/d/` 具有显著更高的编译与文件 I/O 性能（尤其是 HW6/HW7 渲染阶段）。
> - 本仓库通过 `.gitattributes` 统一维护 **LF** 换行符，确保 Windows 与 WSL 跨平台同步无 `CRLF` 污染。
> - 官方部分作业原版 `CMakeLists.txt` 存在少量历史兼容细节（如 `Assignment0` 中的 `include_directories(EIGEN3_INCLUDE_DIR)` 或 Ubuntu 下 Eigen 头文件路径 `/usr/include/eigen3`），后续配置环境时可按需微调。
