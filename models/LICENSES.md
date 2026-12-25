# 模型版权与制作说明（100% 纯代码自搓，零第三方模型）

本目录 `models/` 下的所有 `.glb` 3D 模型与内嵌 UV 贴图，均由 **Mochi** 在本机使用 **Blender Python (`bpy` 4.2)** 从零编写脚本建模生成：

- **零第三方 3D 模型**：没有下载、提取或改编 Quaternius / Kenney / KayKit / Poly.pizza 或参考游戏（starcraft-shooter-2026.pages.dev）的任何 3D 模型文件。
- **建模方式**：
  - 五官雕刻：参数化解剖位移场 + bmesh 真实眼孔与口腔洞切除 +  numpy 绘制 UV 皮肤/虹膜纹理；
  - 身体与装备：曲线放样肌肉/衣物截面、倒角硬表面部件、程序化 numpy 迷彩/血迹/木纹/岩石纹理；
  - 骨骼与动画：自建 20 骨骼层级、基于骨骼线段距离平滑蒙皮权重、解析二骨骼 IK（IK 双手持枪位置与膝盖朝向）、四元数关键帧动画写入 Blender NLA 轨道并导出 glTF 2.0。
- **源码可复现**：完整建模源码位于包内 `tools/blender-src/`。在安装了 `bpy` 的 Python 环境中可直接运行脚本重新生成 `.glb`。
- **代码侧 Three.js 库**：`vendor/` 中的 Three.js r169 与其官方 `GLTFLoader` / `SkeletonUtils` 遵循 MIT License（见 `vendor/LICENSE` 或 Three.js 开源声明），仅作渲染引擎使用。
