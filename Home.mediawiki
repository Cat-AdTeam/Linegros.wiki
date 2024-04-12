# 更改
> [!NOTE]
可以在 Merged 前修改文件，在 [Commits](https://github.com/SweetPeach-Games/Linegros/pull/1/commits/bc05de4dc477bcb3d31017735546a0127be33f95) 查看文件更改记录

> [!NOTE]
在[这里](https://cat-adteam.github.io/Linegros/)查看预览

### 更改的内容
- 链接取消下划线
- 把 by GitHub Pages 转为右上角
- 细节优化了一些，包括英中间隔，Github转为GitHub，**专有名词改为指向链接格式**
- 跳转链接（除了网页切换层级）时自动打开新的标签页来访问，而不是直接在原有的页面上加载网页
- 增加字体支持，加载的字体使用 jsdelivr 的cdn来加速字体下载，不直接使用 GitHub Pages 的直链。
- 增加网站图标

# 加载的字体顺序
#### 优先级1 - 从网络获取 OPPO Sans 字体
1. `woff2` 格式的 **OPPO Sans**  字体
2. `woff` 格式的 **OPPO Sans** 字体
3. `ttf` 格式的 **OPPO Sans** 字体
#### 优先级2 - 从网络获取 **HarmonyOS Sans** 字体
4. `woff2` 格式的 **HarmonyOS Sans** 字体
5. `woff` 格式的 **HarmonyOS Sans** 字体
6. `ttf` 格式的 **HarmonyOS Sans** 字体
#### 优先级3 - 从本地获取 **MiSans**, **Microsoft YaHei UI**, **微软雅黑**
7. **MiSans** 字体
8. **Microsoft YaHei UI** 字体
9. **微软雅黑** 字体

### 代码
> [!IMPORTANT]
Merge 后，记得把字体下载的链接改为 SweetPeach-Games/Linegros 的链接
```html
@font-face {
    font-family: OPPOSans;
    src: url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/OPPOSans-Regular.woff2') format('woff2'),
         url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/OPPOSans-Regular.woff') format('woff'),
         url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/OPPOSans-Regular.ttf') format('ttf');
    /* 添加其他字体格式，以提高兼容性 */
    /* font-weight 和 font-style 可以根据需要进行设置 */
  }

@font-face {
  font-family: HarmonyOSSansSC;
    src: url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/HarmonyOS_Sans_SC_Regular.woff2') format('woff2'),
         url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/HarmonyOS_Sans_SC_Regular.woff') format('woff'),
         url('https://cdn.jsdelivr.net/gh/Cat-AdTeam/Linegros@web/HarmonyOS_Sans_SC_Regular.ttf') format('ttf');
  }
body {
    font-family: OPPOSans, HarmonyOSSansSC, MiSans, Microsoft YaHei Ui, 微软雅黑; /* 如果无法加载自定义字体，则使用备用字体 */
}
```

# 用到的代码链接
```html
<a style="text-decoration:none" target="_blank" href="https://scratch.mit.edu/">scratch</a>
<a style="text-decoration:none" target="_blank" href="https://openjfx.io/">JavaFX</a>
<a style="text-decoration:none" target="_blank" href="https://github.com/upbingun233/Linegros/releases/tag/Preview">预发布版本</a>
<a style="text-decoration:none" target="_blank" href="https://turbowarp.org/">Turbo Warp</a>