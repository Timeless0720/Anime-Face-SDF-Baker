<div align="center">

# Anime Face SDF Baker · 通用面部 SDF 工具箱 `v1.2.0`

**零外部依赖的 Blender 二次元角色 16-bit 面部 SDF 自动烘焙与实时光影扩展**  
**Zero-dependency 16-bit Anime Face SDF Auto-Baker & Real-Time Lighting Extension for Blender**

![Blender](https://img.shields.io/badge/Blender-4.2%20~%205.3%2B-orange?logo=blender&logoColor=white)
![Version](https://img.shields.io/badge/Version-v1.2.0-blue)
![Size](https://img.shields.io/badge/安装包体积-仅%20109%20KB-brightgreen)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-lightgrey)
![Language](https://img.shields.io/badge/UI-中文%20%2F%20English%20自动切换-blueviolet)

<br>

![Anime Face SDF Baker v1.2.0 Before/After & 360° Lighting](./docs/featured_v110.png)

### 👉 [点击前往 Releases 下载最新版安装包 (`anime_face_sdf_baker-1.2.0.zip`)](https://github.com/Timeless0720/Universal-Face-SDF/releases)

</div>

> ⚠️ **下载必看**：请务必在右侧 **[Releases](https://github.com/Timeless0720/Universal-Face-SDF/releases)** 页面下载 **`anime_face_sdf_baker-1.2.0.zip`** 直接安装（**无需解压**，Blender 4.2+ 直接把 `.zip` 拖进 Blender 窗口即可一键安装！）。**不要**点击绿色的 `Code -> Download ZIP`。

---

## 🎉 v1.2.0 实用大更新亮点

![Anime Face SDF Baker v1.2.0 Feature Toggles & Real UI](./docs/preview_ui_v120.png)

1. **👁️ 五官阴影独立开关 + `X` 键秒删 + 缩放放宽至 `20% ~ 180%`**
   - 高级设置升级为**左鼻右唇对称双列 UI**，点小眼睛图标即可一键关闭眼角倒三角、水滴鼻影或下唇阴影（如原神风不需要唇影一键关掉），关闭项自动置灰防误操作。
   - 3D 视口拖调模式支持按 **`X` / `Delete`** 直接隐藏当前选中的五官阴影，缩放范围大幅放宽至 **`20% ~ 180%`**，各种画风大小随心捏。
2. **🔒 新增「锁定当前 UV」开关（绝不覆盖手修 UV）**
   - 针对喜欢手精修 UV 或导入 UE5 / Unity 的进阶玩家，勾选后视口拖调、512px 预览、正式烘焙到一键接节点全链路严格绑定当前激活的 UV 层，不自动重建 `SDF_UV`，原底色贴图纹丝不动。
3. **🌐 彻底解除 `-Y` 朝向限制 + 自适应参考球体（`SPHERE`）**
   - 无论角色导入朝向 0°、±90° 还是任意斜角，自动识别人脸法线方向并精准对齐光照，转头 360° 零误差。
   - 头部参考空物体升级为自适应大小的精致球体（告别旧版 1m 巨型轴线），无论独立头模还是 10 倍大模型均 `0.000` 精准居中包裹脑袋。
4. **🔧 双通道/灰度光向 100% 统一 · 二次烘焙零断线 · 强化渲染自检**
   - 统一双通道 RGB 与通用灰度的物理光向，切换格式零翻车；彻底修复微调再次烘焙偶发断线问题，并支持自动焊回旧工程断线。
   - 强化 4 道硬门槛渲染自检（覆盖率、左右梯度单调性、倒三角面积、双通道双眼对称），严防错位坏图误报通过；高级设置「恢复」按钮常驻可见。
5. **⚡ 纯 NumPy 距离场引擎再提速 + 大号高分屏 HUD**
   - 优化纯 NumPy JFA 距离变换与 UV 光栅化内存分配，2048px 16-bit 高清烘焙更快更省内存（安装包依然仅 `109 KB`）。
   - 3D 视口左下角 HUD 提示栏加大字号、自动适配高分屏 UI 缩放，并补齐 `X 删除` 与 `ESC 退出` 提示；中英文切换自动清缓存，彻底零残留。

---

## 🖼️ 两种 16-bit 输出格式区别（必看）

| 格式 | 适用场景 | 能否脱离本插件单独使用？ |
| :--- | :--- | :--- |
| **双通道彩色 (默认)** | 免改原 UV，通吃大合图、偏心 UV 与非对称脸 | ❌ **不可直接塞进普通单通道节点**，须搭配本插件自动生成的 **`AnimeFaceSDF`** 节点组使用（老手可直接拉出 `亮部遮罩` 接入自定义着色器） |
| **通用灰度 (单通道)** | 标准黑底左暗右亮单通道黑白灰度图（与双通道物理光向 100% 统一） | ✅ **可完全脱离本插件单独使用**，直接兼容外部三渲二着色器、Unity / UE5 / VRChat 等引擎 |

---

## ⌨️ 视口拖调快捷键速查

| 按键 | 功能 |
| :--- | :--- |
| **左键拖拽 / `G`** | 移动眼角倒三角 / 水滴鼻影 / 下唇阴影（角点模式下捏单个角点） |
| **`R`** | 原位对称旋转眼角倒三角 |
| **`S`** | 缩放当前悬停或最近选中的五官阴影（**`20% ~ 180%`**） |
| **`X` / `Delete`** | 一键隐藏 / 删除当前选中的五官阴影（支持 `Ctrl+Z` 撤回） |
| **`Tab`** | 一键切换「整体拖调」 ↔ 「手捏倒三角角点」 |
| **`←` / `→`** | 实时旋转太阳光角度检查真实阴影 |
| **`P`** | 512px 极速上脸预览（约 5 秒，不退出拖调模式） |
| **`Alt+R`** | 重置全部五官参数（自动备份，支持 `Ctrl+Z` 撤销或点面板常驻「恢复」） |
| **`Ctrl+Z` / `Ctrl+Y`** | 多步撤销 / 重做 |
| **`Enter` / `ESC`** | 立即正式烘焙 / 退出拖调 |

---

## 🚀 10 秒安装与升级步骤

1. 前往 **[Releases](https://github.com/Timeless0720/Universal-Face-SDF/releases)** 下载 **`anime_face_sdf_baker-1.2.0.zip`**（**无需解压**）。
2. **安装 / 覆盖升级（二选一）**：
   - **最简单（Blender 4.2 ~ 5.3+）**：直接把 `anime_face_sdf_baker-1.2.0.zip` **拖进 Blender 窗口** → 点确定即可自动覆盖升级！
   - **传统方式**：`编辑` → `偏好设置` → `插件` → 右上角下拉选择 **`从磁盘安装...`** → 选中压缩包并勾选启用。
   > ⚠️ **老版本提示**：`v1.1.x` 用户直接拖入覆盖升级即可；若之前安装过 **`v1.0.0` 老版（Universal Face SDF）**，请先在插件列表里卸载旧版再装本版，避免侧边栏出现两个标签页。
3. 在 3D 视图按 **`N`** 键打开右侧 **`面部 SDF` / `Face SDF`** 面板。
4. 点击 **① 一键绑定头骨与太阳光** → 点击 **② 一键烘焙**（需要微调时点 **视口拖调**）。
5. 选中场景中的 `SDF_太阳光`，按 **`R` + `Z`** 即可 360° 实时旋转二次元面部光影！

---

## 📜 演示模型致谢 (Demo Model Credit)

- 本项目封面及界面展示图中使用的二次元角色演示模型，采用 **腱鞘炎の人 (Kensyouen)** 大佬开源分享的 **["Just a girl"](https://sketchfab.com/3d-models/just-a-girl-b2359160a4f54e76b5ae427a55d9594d)**，遵循 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 知识共享署名协议（仅为了直观展示实时 SDF 光影效果而去除了原贴图中的手绘固定阴影，特别感谢大佬的开源分享）。

---

## 🤝 反馈与支持

- 遇到任何问题或想要新功能，欢迎提交 [Issue](https://github.com/Timeless0720/Universal-Face-SDF/issues) 或在 B 站评论区留言！
- 如果这个插件帮到了你，欢迎点一颗免费的 **⭐ Star** 支持！
