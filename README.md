# Aurora Christmas Tree · 极光圣诞树

[打开有声版](https://aurora-noel-v7j3.mossydrape128.chatgpt.site)

雪山、湖面和流动的极光围绕着一棵由冰蓝粒子组成的圣诞树。拖动可以从不同角度看金色光带和树上的彩球。轻点画面或右上角的音符，听一段 48 秒的冬夜配乐。

![极光夜主题的横屏预览](preview.jpg)

## 使用

| 操作 | 效果 |
| --- | --- |
| 鼠标拖动或单指滑动 | 旋转视角 |
| 滚动滚轮或双指捏合 | 调整距离 |
| 点击音符 | 播放或暂停循环配乐 |
| 点击主题名称 | 在极光夜、冰蓝雪、暖金灯之间切换 |
| 点击闭眼图标 | 隐藏控件，轻点画面即可恢复 |
| 按 H 或 Esc | 切换控件或恢复显示 |

## 本地运行

下载并解压仓库，保留同一目录中的 `index.html` 和 `night.mp3`，用支持 WebGL 的浏览器打开 `index.html`。无需安装依赖或运行构建命令。首次打开需要联网加载 Three.js。

如需通过本地 HTTP 服务预览，可在项目目录运行以下命令，再访问 <http://127.0.0.1:8000/>。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## 实现与定制

- `index.html` 包含界面、交互及 GLSL 着色器。粒子树最多使用 93,000 个主体粒子，按设备性能动态调整绘制数量和渲染分辨率。
- `UnrealBloomPass` 负责辉光，最终画面使用 ACES Filmic 色调映射。雪山纹理由 Canvas 生成。
- 修改 `#greeting` 可更换祝福语。使用自己的配乐时，把有权使用的 MP3 命名为 `night.mp3`，替换同名文件即可。
- 静态部署时将 `index.html` 与 `night.mp3` 放在同一目录。页面不需要摄像头、麦克风或登录权限。

## 素材与依赖

- [Three.js r146](https://github.com/mrdoob/three.js/tree/r146) 及配套后处理模块通过 CDN 加载，遵循其 [MIT 许可](https://github.com/mrdoob/three.js/blob/r146/LICENSE)。
- `night.mp3` 由 OpenAI Sound 为本项目生成，`preview.jpg` 是页面实机预览。两项素材均不纳入代码许可。
- 本项目的代码与文档采用 [MIT 许可证](LICENSE)。
