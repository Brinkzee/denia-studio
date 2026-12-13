# Denia Studio

达妮娅（Dania）的浏览器 Live2D 工作室。支持 28 层角色渲染、物理摆动、表情与 AIUEO 口型，以及在浏览器内处理的 MediaPipe 面捕。

[在线体验达妮娅 Studio](https://dania.brinkzee.me/) · [简体中文使用说明](./README.zh-CN.md)

## 运行

```sh
npm ci
npm run dev
npm run build
```

构建产物在 `dist/`。线上使用 HTTPS 以启用摄像头和麦克风权限。

## 来源与许可

本项目改编自 [Misakago / LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)，基于上游提交 [fa9390d](https://github.com/Misakago/langcore-live2d-studio/commit/fa9390dea7f7e7f741e448258817bea296ff89cd)。

此版本由 Brinkzee 于 2026-12-10 修改。主要变更包括达妮娅模型绑定、耳根与肩部衔接、单层眼睛和星星眼的眨眼处理、口型与界面文案，以及指向本仓库的源码链接。

- 源码和工程配置依照上游当前许可采用 [GNU AGPL v3](LICENSE)。早期上游代码的 [MIT 版权声明及许可](LICENSES/LangCore-historical-MIT.txt) 随仓库保留。
- [角色素材说明](ASSETS_LICENSE.md)说明达妮娅贴图的授权范围。
- [第三方声明](THIRD_PARTY_NOTICES.md)记录独立许可的 MediaPipe。
- 随附的日文、韩文 README 和上游技能资料保留作技术参考，其中的角色示例和许可说明以对应上游版本为准。
