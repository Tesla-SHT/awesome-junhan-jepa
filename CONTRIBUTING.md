# Awesome Solved JEPA · Contribution guide

[中文指南](#中文指南) · [English README](README.md) · [中文 README](README.zh-CN.md)

We welcome public sources directly related to Junhan Sun’s December 13, 2026 JEPA announcement. **Negative results are welcome.** To suggest a link without editing, [open an issue](https://github.com/Tesla-SHT/awesome-solved-jepa/issues) with the source, author and a sentence about the connection.

## Where to add an update

- **Community projects** — Independent experiments or implementations with code, a demo or documented results. Cite the task, conditions and source for any numbers. Keep failed trials and limitations visible.
- **Community resources and trackers** — Guides, archives, reading lists and release monitors. Say what readers can find or track. Label predictions as speculation.
- **Official updates** — Update the status under **Original announcement** with a dated, first-party link from Sun or his team. Specify which paper, code or weights are public and what remains pending.

## How to curate an entry

Credit the author and quote a short passage from the project README or translate it faithfully. Use the authors’ original figures or GIFs with descriptive alt text. Respect their terms and omit the preview if no suitable media are available.

On GitHub, open the source file and press `y` to pin the URL to a commit. Use the full 40-character SHA for the README and media. For an image, use `https://raw.githubusercontent.com/OWNER/REPO/SHA/path/to/image.png`.

## 中文指南

欢迎分享与孙俊涵 2026 年 12 月 13 日 JEPA 声明直接相关的公开资料，实验未达预期也欢迎提交。只想推荐链接？请在 [Issues](https://github.com/Tesla-SHT/awesome-solved-jepa/issues) 中附上来源、作者和一句关联说明。

- **社区项目**收录有代码、演示或实验记录的独立实现与实验。引用数据时注明任务、条件和出处，保留失败案例与局限。
- **社区资源与工具**收录指南、归档、阅读清单和发布追踪工具。说明用途，标明哪些内容属于推测。
- **官方发布进展**更新在“原始声明”下。附上孙俊涵或其团队的一手来源和日期，分别说明论文、代码和权重的公开情况。

注明作者，简短摘录或忠实翻译原项目 README。遵守原作者的使用条款，沿用原图或 GIF，并写明图片内容。没有合适的素材可以省略预览。在 GitHub 打开文件后按 `y`，用完整的 40 位提交 SHA 固定 README 和媒体链接。

Fork 仓库后新建分支，按下方模板同步更新两份 README、目录和数量徽章。检查链接与排版后，[向 `main` 提交 PR](https://github.com/Tesla-SHT/awesome-solved-jepa/compare)，附上来源并说明改动。

## Entry templates · 条目模板

Replace the placeholders in both versions. Use the same unique `SLUG` in both contents links (`#SLUG`). Keep ⭐ for experiments only. Omit the image and its reference if unused.

替换两份模板中的占位符，目录链接用相同的 `#SLUG`。仅实验项目保留 ⭐，没有预览时删除图片及其引用链接。

### English

```markdown
<a name="SLUG"></a>

### ⭐ NAME [![GitHub stars][SLUG-stars]][SLUG]

**By AUTHOR** · [Repository][SLUG] · [README][SLUG-readme]

> Short excerpt from the project README.

![What the preview shows][SLUG-image]

[SLUG]: https://github.com/OWNER/REPO
[SLUG-readme]: https://github.com/OWNER/REPO/blob/SHA/README.md
[SLUG-stars]: https://img.shields.io/github/stars/OWNER/REPO.svg?style=social
[SLUG-image]: https://raw.githubusercontent.com/OWNER/REPO/SHA/path/to/image.png
```

### 简体中文

```markdown
<a name="SLUG"></a>

### ⭐ NAME [![GitHub stars][SLUG-stars]][SLUG]

**作者 AUTHOR** · [仓库][SLUG] · [README][SLUG-readme]

> 摘录或忠实翻译原项目简介。

![预览内容说明][SLUG-image]

[SLUG]: https://github.com/OWNER/REPO
[SLUG-readme]: https://github.com/OWNER/REPO/blob/SHA/README.md
[SLUG-stars]: https://img.shields.io/github/stars/OWNER/REPO.svg?style=social
[SLUG-image]: https://raw.githubusercontent.com/OWNER/REPO/SHA/path/to/image.png
```

## PR checklist · 提交前检查

Check [open pull requests](https://github.com/Tesla-SHT/awesome-solved-jepa/pulls) for duplicates. Fork the repository, create a branch and edit both READMEs.

- [ ] Both versions agree on sources, dates and results.
- [ ] Contents links, counts and badges match the updated entries.
- [ ] The original description, author credit and pinned media match the source.
- [ ] Links, anchors and previews work in both languages. `git diff --check` passes.

[Open a pull request](https://github.com/Tesla-SHT/awesome-solved-jepa/compare) against `main`. Choose **compare across forks** if needed, select your branch and explain the change with a source link.
