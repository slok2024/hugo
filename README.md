重新编译了win7下使用的版本，并通过python制作了一个简单的UI界面！！！

<img width="1082" height="936" alt="image" src="https://github.com/user-attachments/assets/e29355ea-e700-4371-b4e1-45a665312a4d" />



Hugo 是目前世界上最快的静态网站生成器（Static Site Generator，简称 SSG）。它由 Go 语言（Golang）编写，以惊人的生成速度、极简的安装过程和强大的功能体系而闻名。

简单来说，Hugo 的工作就是把你的**内容（通常是 Markdown 文件）和模板（HTML 布局）**结合起来，瞬间喷吐出一个完整的、可以直接部署到服务器上的 HTML 网站。

1. 核心特点
极速编译：这是 Hugo 的杀手锏。相比于 Hexo（Node.js）或 Jekyll（Ruby），Hugo 的编译速度通常快上 10 到 100 倍。生成拥有上千篇文章的网站只需几秒钟。

单二进制文件：Hugo 是绿色软件。它不需要安装复杂的运行环境（如 Python、Node.js、Ruby），只需要一个 .exe 文件就能跑起来。

跨平台：完美支持 Windows、macOS 和 Linux。

内置功能丰富：它内置了多语言支持、复杂的菜单管理、图像缩放处理、短代码（Shortcodes）系统以及强大的分类（Taxonomies）系统。

内容管理方案：支持各种内容类型，无需插件即可实现复杂的逻辑。

2. Hugo 的工作流程
创建内容：你使用 Markdown 编写文章，放置在 content 文件夹下。

配置与设计：你选择或编写一个主题（放在 themes 文件夹），在 hugo.yaml 或 toml 中设置网站标题、菜单等。

本地预览：运行 hugo server，它会启动一个实时预览服务器，你修改文件，浏览器会自动刷新。

构建部署：运行 hugo 命令。Hugo 会在 public 文件夹中生成纯 HTML/CSS/JS 文件。你只需将这个文件夹上传到 GitHub Pages、Vercel 或任何 Web 服务器即可。
