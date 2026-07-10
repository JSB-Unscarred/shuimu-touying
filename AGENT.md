# Agent Notes

## Shuimu-Touying 版本发布流程

发布新版本时，优先参考官方提交指南：
https://github.com/JSB-Unscarred/typst-packages/blob/main/docs/README.md

本仓库是 Typst Universe package，发布目标目录在本地 fork：

```text
/Users/mason/Downloads/typst-packages/packages/preview/shuimu-touying/<新版本号>/
```

### 1. 更新开发仓库版本

在本仓库 `/Users/mason/Downloads/shuimu-touying` 中更新：

- `typst.toml` 的 `[package].version`
- `README.md` 中所有 `@preview/shuimu-touying:<版本号>`
- 需要同步给用户的模板示例和文档

版本号遵循 SemVer，目录名、`typst.toml` 里的版本、README 示例里的版本必须一致。

### 2. 本地编译验证

先用本仓库源码验证模板可编译：

```sh
typst compile template/main.typ /tmp/shuimu-touying.pdf
```

如果更新了缩略图或预览图，也要确认图片能正常显示，且 README 链接没有断。

### 3. 准备 Typst packages 发布目录

进入本地 fork：

```sh
cd /Users/mason/Downloads/typst-packages
git checkout main
git checkout -b shuimu-touying-<新版本号>
mkdir -p packages/preview/shuimu-touying/<新版本号>
```

把本仓库中应发布的文件复制到新版本目录。应包含：

- `typst.toml`
- `lib.typ`
- `README.md`
- `LICENSE`
- `template/`
- 包运行或模板初始化所必需的 assets
- README 中引用的轻量文档图片

不要提交：

- `.git/`
- `.DS_Store`
- 测试脚本、构建产物、临时文件
- README 没有引用且包运行不需要的文件

### 4. 调整发布目录中的模板 import

官方要求 template package 开箱可编译。发布目录里的 `template/main.typ` 必须使用包式绝对 import：

```typst
#import "@preview/shuimu-touying:<新版本号>": *
```

不要在提交到 `typst-packages` 的模板里保留：

```typst
#import "../lib.typ": *
```

相对 import 可以用于本仓库开发验证，但不能用于最终提交到 Typst Universe 的版本目录。

### 5. 检查 manifest 和资源

确认发布目录里的 `typst.toml`：

- `[package].name` 是 `shuimu-touying`
- `[package].version` 等于新版本目录名
- `entrypoint = "lib.typ"`
- `license` 与 `LICENSE` 文件一致
- `repository` 指向开发仓库
- `categories` 至少包含一个分类
- README 或 Universe 展示用图片用 `exclude` 排除，当前约定是 `exclude = ["assets/docs"]`
- `[template].path`、`entrypoint`、`thumbnail` 路径正确

模板缩略图需要是 PNG 或无损 WebP，长边至少 1080 px，文件不超过 3 MiB。

### 6. 在发布仓库中验证

从发布仓库目录验证新版本目录中的模板：

```sh
typst compile packages/preview/shuimu-touying/<新版本号>/template/main.typ /tmp/shuimu-touying-release.pdf
```

更严格的验证方式是把本地 packages fork 暴露给 Typst 本地包目录，然后用 `typst init` 初始化全新项目：

```sh
mkdir -p "$XDG_DATA_HOME/typst/packages"
ln -s /Users/mason/Downloads/typst-packages/packages/preview "$XDG_DATA_HOME/typst/packages/preview"
typst init @preview/shuimu-touying:<新版本号> /tmp/shuimu-touying-init-test
typst compile /tmp/shuimu-touying-init-test/main.typ /tmp/shuimu-touying-init-test.pdf
```

如果 symlink 已存在，不要覆盖用户已有本地包目录；先检查当前链接指向。

### 7. 提交和 PR

在 `/Users/mason/Downloads/typst-packages` 中检查 diff，确认只新增新版本目录：

```sh
git status
git diff --stat
git add packages/preview/shuimu-touying/<新版本号>
git commit -m "shuimu-touying:<新版本号> update"
git push -u origin shuimu-touying-<新版本号>
```

然后向 `typst/packages` 创建 PR。官方文档说明：PR 合并且 CI 完成后包即可使用，但 Typst Universe 页面最多可能延迟约 30 分钟显示。
