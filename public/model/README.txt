达妮娅 (Dania) Live2D 透明分层资产包
======================================
目录结构：
- rig.json               : 兼容 Misakago/langcore-live2d-studio 格式的绑定清单（28 个图层，含 19 个常显结构层 + 9 个表情/口型替换层）
- parts/*.png            : 已按 8px padding 裁切、像素对齐至 1752x2336 画布的透明 PNG 部件
- expressions_hires/*.png: 高清原始分辨率的表情与 AIUEO 口型切图（便于二次精修）
- sanity_composite.png   : 按 zIndex 0..18 自动叠回的验收合成图

使用方式：
1. 将本包内的 rig.json 与 parts/ 目录复制到 langcore-live2d-studio/public/model/ 下。
2. 如需给专属部件（cat_plushie、swallowtail_R/L、hair_bow_L）挂物理摆链，在 src/engine/physics.ts 与 webglRenderer.ts 中映射对应 part ID 即可。
