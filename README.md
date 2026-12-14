# ios-imitation

一个仿 iOS 观的 Typora 主题：纯白纸面，代码块、表格、引用块做成浮起的浅色面板，配 SF Pro / SF Mono 字体。

![预览](screenshots/preview.png)

## 特点

- **仿 iOS 面板**：纯色半透明填充 + 1px 方向性描边（上淡下浓）+ 四层阴影栈，让面板从纸面上浮起来
- **顶盖层次**：表头比主体更亮、底边更深，读得出"一块压在上面的玻璃"而不是一整面平色
- **字体自包含**：19 个 SF Pro / SF Mono 的 ttf 随主题一起分发，换机器不用先往系统装字体
- **排版不动**：字号、字重、行高、段间距、代码块结构全部沿用 [redefine-light]，只换颜色与面板

## 安装

1. 下载 `ios-imitation.css` 和 `ios-imitation/` 文件夹（两者要放在同一层）
2. 一起放进 Typora 主题目录：

   ```text
   %APPDATA%\Typora\themes\
     ios-imitation.css
     ios-imitation\
       fonts\
         *.ttf
   ```

3. 重启 Typora，在「主题」菜单里选 `ios-imitation`

字体已经在主题文件夹里，不需要单独安装。

## 目录结构

```text
├─ ios-imitation.css        主样式
├─ ios-imitation\
│  └─ fonts\                19 个 SF Pro / SF Mono 字体文件
├─ docs\
│  ├─ 主题开发记录.md        设计决策、参数依据、排查记录
│  ├─ 主题测试.md            覆盖各类 Markdown 格式的测试稿
│  └─ 字体测试.md            字体对照与字重阶梯
├─ legacy\                  早期「液态玻璃」路线，留作沿革
├─ references\              参考项目的离线副本（见下方许可）
└─ screenshots\             预览图
```

## 细节说明

**为什么 CSS 必须放在 `themes\` 根目录**：Typora 只扫描该目录下的 `*.css`，不递归子文件夹。子文件夹（如 `ios-imitation\`）的唯一用途是被 CSS 用相对路径引用。

**为什么字体名带 `Local` 后缀**：与系统里已安装的 `SF Pro Text` 区分开。文件缺失时字体栈会回退到系统 SF，不会静默变成中文字体。

**已知限制**：纯白背景上 `backdrop-filter` 没有可模糊的内容，所以这层面板质感实际由描边与投影承担，不是真正的玻璃折射。

## 致谢与许可

- 基线排版：[redefine](https://github.com/Lixeon/typora-theme-redefine)（MIT）
- 面板结构参考：[nico-glass-kit](https://github.com/more-nico/nico-glass-kit)、[dsh-nico-theme](https://github.com/more-nico/dsh-nico-theme)（MIT），副本见 `references\`
- 字体：Apple **SF Pro** / **SF Mono**，取自 [blaisck/sfwin](https://github.com/blaisck/sfwin) 的 Windows TrueType 打包。字体版权归 Apple，仅限个人使用，商业使用请自行确认授权
- 主题本身：MIT
