# Blog

个人博客：[sfantasy.github.io/blog](https://sfantasy.github.io/blog/)

站点基于 Jekyll，通过 GitHub Pages 从 `gh-pages` 分支发布。

## 本地运行

需要 Ruby 3.2+、Bundler，以及 Node.js 20+。

```bash
bundle install
npm install
npm run css
bundle exec jekyll serve --watch
```

本地预览地址是 [http://127.0.0.1:4000/blog/](http://127.0.0.1:4000/blog/)。

样式源文件是 `media/scss/fantasy_v2.scss`。修改后执行 `npm run css`，或用 `npm run css:watch` 持续编译。

完整构建：

```bash
npm run build
```

## 目录

- `_posts/`：已发布文章
- `_drafts/`：草稿
- `_layouts/`、`_includes/`：页面模板
- `media/`：样式、图片和站点图标
- `examples/`：文章中引用的示例代码

## License

- 代码使用 [MIT license](LICENSE)
- 文章内容使用 [CC BY-3.0](http://creativecommons.org/licenses/by/3.0/)
