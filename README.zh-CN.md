# 达妮娅 Studio

达妮娅（Dania）是一位可以在浏览器里互动的 Live2D 角色。移动鼠标让她跟随光标，选择表情和口型，或开启摄像头，用自己的动作控制她转头、眨眼和张嘴。

[在线体验达妮娅 Studio](https://dania.brinkzee.me/) · [仓库首页](./README.md)

## 上手体验

- **光标跟随与演示**　默认跟随光标。切换到「演示」可以直接观看自动动作。
- **表情与口型**　在表情面板选择开心、俏皮眨眼、星星眼等预设。口型区提供闭口和 A、I、U、E、O 五种元音。
- **手动调节**　用滑块调整头部、身体和五官参数。打开线框可以观察转头、侧倾时的网格形变。
- **面捕与音捕**　面捕通过 MediaPipe 在浏览器内处理摄像头画面。「隐私」用于隐藏视频预览，「停止面捕」用于关闭摄像头。「音捕」独立控制麦克风，按音量驱动张嘴幅度。

手机端可以从底部打开参数和表情面板，双指缩放或平移画面，双击重置视图。界面支持简体中文、繁体中文、英语、日语和韩语。

## 模型与动作

达妮娅的模型画布为 **1752 × 2336**，由 **28 张透明贴图**组成。每只眼睛都有睁眼、闭眼和星星眼贴图，嘴部使用闭口与五种元音贴图。图层顺序、绘制范围和旋转中心见 [模型配置](./public/model/rig.json)。

WebGL2 渲染器在颈部和躯干共用的图层上局部加密网格，让转头和侧倾的形变从下颌向项圈、肩部逐渐减弱。物理引擎驱动头发、蝴蝶结丝带、燕尾和腰间的黑猫挂件随动作摆动。

## 本地运行

安装 Node.js 和 npm 后，在仓库根目录运行以下命令。

~~~sh
npm ci
npm run dev
~~~

打开终端显示的本地地址。请使用支持 WebGL2 的浏览器。使用摄像头或麦克风时，请通过 localhost 或 HTTPS 访问，并按需授权。

## 构建与预览

~~~sh
npm run build
npm run preview
~~~

构建产物位于 `dist/`。部署时将整个目录作为静态站点发布，保留 `model/` 和 `mediapipe/` 的相对路径。面捕所需的模型和 WebAssembly 文件会随站点一起加载。

## 开发参考

- [WebGL2 渲染器](./src/engine/webglRenderer.ts) 负责网格形变、图层合成和表情切换。
- [物理引擎](./src/engine/physics.ts) 负责摆动、呼吸和自动眨眼。
- [面捕与音频分析](./src/engine/faceTracker.ts) 负责摄像头追踪和麦克风音量分析。
- [模型类型与预设](./src/types/live2d.ts) 定义角色参数、表情和口型。
- [上游技术参考](./.agents/skills/nb3-live2d-studio/SKILL.md) 介绍角色拆件和工作台实现。达妮娅的具体部件与参数以本仓库的模型配置为准。

## 来源与许可

本项目改编自 [Misakago / LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)，基于上游提交 [fa9390d](https://github.com/Misakago/langcore-live2d-studio/commit/fa9390dea7f7e7f741e448258817bea296ff89cd)。

源码和工程配置采用 [GNU AGPL v3](./LICENSE)，并保留[早期上游代码的 MIT 声明](./LICENSES/LangCore-historical-MIT.txt)。角色贴图与第三方组件的授权范围分别见[角色素材说明](./ASSETS_LICENSE.md)和[第三方声明](./THIRD_PARTY_NOTICES.md)。
