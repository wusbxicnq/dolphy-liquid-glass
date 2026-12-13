# Dolphy 液态玻璃底栏 / Liquid Glass Bar

给 [Dolphy](https://github.com/cameleonnbss/dolphy-enhanced) 用的液态玻璃底栏插件。

不是 CSS 假玻璃：底栏下面那层**就是真实的界面像素**。插件把底栏区域的画面抓下来，交给 AGSL `RuntimeShader` 做圆角透镜折射、RGB 分道色散和边缘高光，所以底栏里的东西会跟着背后的界面一起动，滑动切换时镜片还会像液体一样被拉变形。

## 特性

- **真实折射**：`PixelCopy` 抓底栏背后的像素 → `RuntimeShader` 位移采样 → 中间平、边缘弯的厚玻璃观感
- **色散**：R / G / B 三通道走不同的折射位移，边缘会出一条淡淡的彩虹
- **跟手镜片**：弹簧物理，点哪个标签就滑过去，带轻微过冲
- **零依赖**：单个 `.dolphyplugin` 文件，纯 Python，不用 root
- **可调**：折射强度 / 底栏暗度 / 边缘光泽，拖动即时生效
- **自动降级**：Android 13 以下没有 `RuntimeShader`，自动退回渐变玻璃条，界面不会坏

## 安装

1. 下载 [`plugins/liquid_glass_bar.dolphyplugin`](plugins/liquid_glass_bar.dolphyplugin)
2. Dolphy → 插件 → 右上角 **+** → 选择这个文件
3. 启用

底栏会变成玻璃条，原来那个悬浮面板被替换掉。

## 调参

两个入口，都是同一个页面：

- 功能 → 其他 → **液态玻璃底栏**
- 插件列表 → 液态玻璃底栏 → 参数

| 参数 | 默认 | 说明 |
|---|---|---|
| 折射强度 | 100 | 越大边缘掰得越弯；0 = 只压暗不变形 |
| 底栏暗度 | 100 | 玻璃染黑的浓度，太阳底下看不清字就调高 |
| 边缘光泽 | 100 | 靠近边缘的高光强度 |

## 兼容性

| 项 | 说明 |
|---|---|
| 目标 App | Dolphy Enhanced（`cameleonnbss/dolphy-enhanced`） |
| 真折射 | Android 13 (API 33) 及以上 |
| 接口 32 及以下 | 自动降级为渐变玻璃条 |
| 权限 | 不需要 root / Shizuku，只用到 App 自己的 Activity |

**冲突**：任何同样 `replace bottom_bar` 的插件（例如社区里的 Glass Bar）不要和本插件同时启用，会互相顶掉。

## 已知限制

- 抓帧依赖 `PixelCopy`，息屏、`FLAG_SECURE` 页面、以及部分全屏视频页抓不到，会保留上一帧
- 底栏窗口是 `NOT_FOCUSABLE` 的悬浮层，输入法弹出时不跟着上移
- 帧率做了节流（静止 30Hz、动画 60Hz），低端机上仍可能感觉滑动手感重，可在代码里改 `interval`
- 只做了底栏；标题胶囊 / 返回键那种覆盖系统控件的玻璃层没做——它会和系统自己画的文字叠成重影，见 issue 模板里的说明

## 目录

```
liquid_glass_bar.dolphyplugin   # 插件本体，丢进 Dolphy 就能装
README.md
CHANGELOG.md
LICENSE
```

## 实现要点

1. `hook_surface("bottom_bar", "placeholder", "replace", 100)` 顶掉原生底栏
2. 起一个 `Dialog` 悬浮窗：`NOT_FOCUSABLE | NOT_TOUCH_MODAL`，`BOTTOM | CENTER_HORIZONTAL`，背景透明
3. 窗口里一个 `ImageView` 铺满，`setRenderEffect(RenderEffect.createRuntimeShaderEffect(shader, "content"))`
4. 定时 `PixelCopy.request(activity.window, barRect, bitmap, ...)` 把底栏背后那块画面抓进 `ImageView`
5. 着色器按到边缘的距离算位移量，三通道错开采样得到色散，再叠高光
6. 触摸事件落在同一套坐标里：按下镜片吸附、移动跟随、抬起换算成标签下标并 `navigate_app`

## 许可

MIT，见 [LICENSE](LICENSE)。

这份实现是独立写的，思路参考了 Dolphy 社区里 Glass Bar 插件的做法；仓库里不包含它的代码。
