# ReadmeBloom

输入项目名或选择一张 Logo，生成能放进 GitHub README 的 **3 秒循环粒子动图**。从渲染到 GIF 编码，全部在浏览器里完成。

**[在线试用](https://200410080379.github.io/readme-bloom/)** · [下载离线 HTML](https://github.com/200410080379/readme-bloom/releases/latest/download/ReadmeBloom.html) · [English](README.md)

| 星云聚合 | 流动波纹 | 扭转翻面 |
| :---: | :---: | :---: |
| ![ReadmeBloom 化成蓝色粒子漩涡](examples/readme-bloom-scatter-small.gif) | ![橙色的星海二字随波纹起伏](examples/readme-bloom-ripple-small.gif) | ![薄荷绿色的花形图标在空中翻转](examples/readme-bloom-flip-small.gif) |

试试[蓝色标题](https://200410080379.github.io/readme-bloom/#text=ReadmeBloom&motion=scatter&palette=aurora&mark=1)或[星海波纹](https://200410080379.github.io/readme-bloom/#text=%E6%98%9F%E6%B5%B7&motion=ripple&palette=sunset&mark=0)。想做第三张图，可以拖入[示例 PNG](examples/rosette.png)，选择「扭转翻面」和「薄荷绿」。

## 制作第一张 GIF

1. [在线打开](https://200410080379.github.io/readme-bloom/)或[下载单个 HTML 文件](https://github.com/200410080379/readme-bloom/releases/latest/download/ReadmeBloom.html)后在本地打开。无需安装、注册或配置 API Key。
2. 输入简短的项目名，也可以拖入 PNG、JPG 或 WebP。选择动效、色彩和幅度。
3. 点 **预览 README**，查看编码后的实际 GIF、文件大小以及在深浅色背景下的效果。
4. 点 **下载 GIF** 和 **复制 Markdown**。把 GIF 放到 README 旁边，粘贴这行 Markdown，再把两个文件一同提交。

默认样例生成的引用如下。

```md
![Bloom](./readme-bloom-scatter-small.gif)
```

如果改了文件名或把 GIF 放进其他目录，记得同步修改路径。浏览器无法写入剪贴板时，工具会选中这行文字，方便手动复制。

## 选择尺寸

| 导出档位 | 分辨率 | 帧数与帧率 | 使用场景 |
| --- | --- | --- | --- |
| 轻量 GIF | 400 × 225 | 45 帧，15 fps | 个人主页、小尺寸插图 |
| 标准 GIF | 640 × 360 | 60 帧，20 fps | 较宽的项目页头图 |

两档都是 3 秒循环，背景不透明。文件大小随轮廓与动效变化，页首三个轻量样例约为 314 至 655 KiB。

## 输入与隐私

- 短名称更容易看清。输入上限为 20 个 UTF-16 代码单元。字体来自本机，不同设备的字形可能略有差别。
- 图片会提取轮廓、重新配色。透明 PNG 或纯色背景的高对比图标效果最好。单张上限为 12 MiB 和 3200 万像素。
- 可以断网使用。工具不会把文字或图片传给服务器。系统开启「减少动态效果」时，编辑器默认暂停，导出的 GIF 仍会播放。
- 通过网站打开时，点 **分享文字样式** 会把文字和设置写入链接的井号片段。拿到链接的人能读到这些文字。本地文件和图片模式会隐藏分享按钮。

## 实现与测试

Canvas 先把文字或图标绘制成遮罩，使用固定种子在轮廓里生成粒子。渲染器对粒子进行三维变换，直接写入 64 色索引缓冲区。GIF 编码器将相邻帧中不变的像素标记为透明，再用 LZW 压缩。

运行代码全部包含在 [index.html](index.html) 中，可放在 GitHub Pages 等静态网站上。开发者可用 Node.js 20 或更高版本运行编码器测试，无需安装依赖。

```sh
node --test tests/gif.test.cjs
```

测试会独立解码生成的帧，检查帧延时、像素值、重复帧和字典重置。

如果图标丢失细节，可以在 Issue 中附上有权公开的最小样例、浏览器版本和导出设置。
