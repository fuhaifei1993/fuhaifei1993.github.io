# fuhaifei1993.github.io

我的个人博客，使用 [Fuwari](https://github.com/saicaca/fuwari) 模板，部署在 Cloudflare Workers 上。

## 写文章

在 `src/content/posts/` 下新建 `.md` 文件，或运行：

```sh
pnpm new-post 文件名
```

推送到 `main` 分支后会自动构建和部署。

## 本地运行

```sh
pnpm install
pnpm dev      # http://localhost:4321
pnpm build    # 构建到 dist/
```

站点标题、头像和导航在 `src/config.ts` 里修改。

## 许可

模板代码采用 MIT 许可，见 [LICENSE](LICENSE)。
