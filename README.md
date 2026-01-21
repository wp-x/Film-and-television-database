# 影视数据库

一个静态网页,用来管理和查找影视资源。数据存在 JSON 文件里,前端用 HTML 渲染。

## 功能

- 搜索影视标题
- 分页浏览,每页 50 条
- 复制提取码
- 直接打开资源链接
- 键盘快捷键(左右箭头翻页,`/` 聚焦搜索框)

## 技术栈

就三个东西:

- HTML/CSS/JavaScript (原生,没用框架)
- Tailwind CSS (CDN 引入)
- JSON 数据文件

没有后端,没有数据库,没有构建工具。

## 本地开发

克隆项目后,用任意 HTTP 服务器打开就行。

Python 3:
```bash
python3 -m http.server 8000
```

或者用 npm 的 serve:
```bash
npx serve
```

然后访问 `http://localhost:8000`

## 部署到 Vercel

### 方法一:通过 Vercel CLI

1. 安装 Vercel CLI
```bash
npm i -g vercel
```

2. 在项目目录运行
```bash
vercel
```

3. 按提示操作,选择项目名称和配置

4. 部署完成后会得到一个 URL

### 方法二:通过 Git 仓库

1. 把代码推到 GitHub/GitLab/Bitbucket

2. 登录 [Vercel](https://vercel.com)

3. 点击 "New Project"

4. 导入你的 Git 仓库

5. Vercel 会自动识别为静态网站,直接点 "Deploy"

6. 等几秒钟就部署好了

### 方法三:拖拽部署

1. 登录 [Vercel](https://vercel.com)

2. 直接把项目文件夹拖到浏览器窗口

3. 完成

## 配置说明

`vercel.json` 文件配置了:
- 静态文件托管
- 缓存策略(HTML 缓存 1 小时,JSON 缓存 24 小时)

如果你的数据文件很大,可以考虑:
- 压缩 JSON 文件
- 使用 CDN 托管数据文件
- 分片加载数据

## 数据格式

`cleaned_data.json` 的结构:

```json
[
  {
    "title": "影片名称",
    "links": [
      {
        "platform": "平台名",
        "code": "提取码",
        "url": "资源链接"
      }
    ]
  }
]
```

替换这个文件就能更新数据。

## 自定义

想改样式就编辑 `index.html` 里的 `<style>` 标签。

想改每页显示数量,修改 JavaScript 里的 `pageSize` 变量。

想改搜索逻辑,找到 `searchInput.addEventListener` 那段代码。

## 注意事项

- JSON 文件不要太大,超过 10MB 加载会慢
- 提取码和链接要确保格式正确
- 部署后记得测试搜索和分页功能

## License

MIT
