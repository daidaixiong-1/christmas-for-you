# Christmas for You · 给特别的你

一颗粉色流星划过夜空，星尘聚成圣诞树。灯带绕着树身亮起，最后，树顶的爱心和一句「TO：特别的你」一起出现。

[在线预览（限站点所有者访问）](https://mochi-christmas-tree.clayturtle16.chatgpt.site) · [查看圣诞树视频](./christmas-tree.mp4)

## 在电脑上打开

1. 在仓库首页点击 **Code → Download ZIP**，下载并解压。
2. 保持 `index.html` 和 `christmas-tree.mp4` 在同一文件夹，双击 `index.html` 即可离线观看。
3. 页面默认静音。点击 **播放／暂停** 可以停在喜欢的一帧，点击 **重播** 可以再看一次流星划过的开场。

## 画面是怎样做出来的

[视频](./christmas-tree.mp4)呈现树身、螺旋灯带和祝福文字。[网页](./index.html)在上面叠加一层 Canvas，实时绘制 3,200 颗粉白星尘。星尘的位置和亮度跟随视频时间变化，因此暂停或重播时，两层画面也会同步。

## 改成你的专属祝福

把 `christmas-tree.mp4` 上传给支持视频文字编辑的 AI 工具，把下面的「小林」换成你想写的名字，然后发送这句话：

> 请把视频里「Merry Christmas」下方的「TO：特别的你」改成「TO：小林」。请沿用原来的字体风格、颜色、位置和出现时间，只替换姓名，导出 MP4。

把导出的视频命名为 `christmas-tree.mp4`，替换与 `index.html` 同目录的原文件。重新打开网页，播放到祝福出现时就能看到新名字。

想调整星尘的颜色或数量，可以编辑 `index.html` 中的 Canvas 绘制代码。