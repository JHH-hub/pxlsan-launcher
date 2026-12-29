# 像素启动器（Pxlsan Launcher）

![像素启动器预览](docs/preview-cover.png)

面向 Windows x64 本地 AI 绘画环境的一体化桌面工作台，覆盖 **SD-WebUI Forge Neo** 与 **ComfyUI**，提供绿色免安装便携包，解压即可运行。

## 下载安装

- **GitHub Releases（极简启动器版 32.5 MB，适合已有 Forge / ComfyUI 用户）**：[GitHub Releases](https://github.com/JHH-hub/pxlsan-launcher/releases/latest)
  - 推荐下载：`PxlsanLauncher-0.1.0-mvp-portable-win64.zip`（内置独立 Python 运行时，无需手动配置环境）
- **百度网盘（含 01 极简启动器版 / 02 完整开箱底座包 6.71 GB / 03 新手入门模型包 6.46 GB）**：https://pan.baidu.com/s/19su_vQj6gxIKQFoNfEKCbg（提取码：`0001`）

## 核心功能

- **应用托管与实时监控**：统一管理本地 SD-WebUI Forge Neo 与 ComfyUI 实例，实时监控显卡显存、温度与内存占用。
- **ComfyUI 工作流画板**：拖入工作流 JSON 自动解析为直观参数表单，内置缺失节点与缺失模型检测及一键补齐。
- **作品图库与 A/B 卷帘对比**：集中浏览本地生成图像与视频，自动读取生成参数，支持图片与视频双端左右滑块对比。
- **跨应用模型目录共享**：按标准目录结构统一管理大模型与 LoRA，避免重复占用磁盘空间。
- **国内镜像加速与快照回滚**：内置清华 PyPI、HF-Mirror 与 GitHub 加速配置；修改配置或扩展前可创建环境快照一键回滚。
- **像素炭黑主题与汉化套件**：提供 Forge Neo 纯中性炭黑界面、线性 SVG 图标与完整中文汉化支持。

## 快速上手

1. 将下载的压缩包解压到**纯英文、不含空格和中文**的目录下（例如盘符根目录下的 `AI/PxlsanLauncher`）。
2. 双击目录中的 `PxlsanLauncher.exe` 启动工作台。
3. 若首次运行弹出 Windows SmartScreen 提示，点击「更多信息」→「仍要运行」即可。
4. 跟随首次打开的 4 步引导向导扫描本机已有应用，或前往左侧「资源导航」获取官方安装与入门教程。

## 交流与反馈

- 官方网站：https://pxlsan.cn/
- QQ 交流群：626345847（像素离散 AIGC 交流群）

## 版权声明

像素启动器（Pxlsan Launcher）为免费闭源专有软件，版权归 像素离散（https://pxlsan.cn/）所有。本仓库仅用于公开发布安装包与客户端版本更新分发；严禁反编译、破解、移除或替换品牌标识、二次换皮打包以及任何形式的商业倒卖或付费捆绑分发。详情请参阅 [LICENSE](LICENSE)。
