# 郑老师 · Mould AI Creator

[访问网站](https://mould-ai-creator.github.io/) · [编辑内容](https://mould-ai-creator.github.io/editor.html) · [提交记录](https://github.com/Mould-AI-Creator/mould-ai-creator.github.io/commits/main/)

这里记录我从模具工程到 AI 创作的实践。可以观看 M01 拆装、比较两种模具方案、试算单件模具费，也能查阅技术笔记。

![郑老师个人网站首页](preview.jpg)

## 如何更新网站

1. 用电脑打开上面的「编辑内容」。例如要发文章，点「笔记」，再新增笔记，填好标题、日期、分类和正文。别关闭页面，草稿不会自动保存。
2. 点「预览」检查网页，返回编辑后点「准备发布」。先下载一份留底，再点「复制完整 content.js」。
3. 用有仓库写入权限的账号登录 GitHub。点[编辑 content.js](https://github.com/Mould-AI-Creator/mould-ai-creator.github.io/edit/main/content.js)，确认没人刚刚更新过，点击文字区域，按 ⌘ A 全选、⌘ V 粘贴。Windows 用 Ctrl A 和 Ctrl V。
4. 点右上角的 **Commit changes…**，直接提交到 **main**，再点 **Commit changes**。等待 [Pages 部署](https://github.com/Mould-AI-Creator/mould-ai-creator.github.io/actions)出现绿色对勾后，刷新网站。每次新改动都从最新编辑页开始。

编辑器公开可见。只有能写入仓库的人才能发布。不要放入客户图纸、私人联系方式、授权码或其他不宜公开的内容。

## 讲师介绍

直接分享[关于我](https://mould-ai-creator.github.io/#about)、[讲师名片](https://mould-ai-creator.github.io/#speaker)或[演讲邀约](https://mould-ai-creator.github.io/#hello-speaker)。

- 在编辑器的「个人信息」里可以改姓名、职务、讲师身份、学历、认证、荣誉和寄语。「专业方向」每行一项，例如「材料选型｜平衡性能与成本」。
- 「成果」栏目可以分别修改数值、单位和说明。2025 年研发降本是团队成果。
- portrait.jpg 是网页上的讲师照片。speaker-preview.jpg 是名片预览，speaker.png 是供访客保存的名片原图。编辑文字不会改动图片，更新图片请替换对应的同名文件。

## 图片与视频

- 新项目可先从[上传文件](https://github.com/Mould-AI-Creator/mould-ai-creator.github.io/upload/main)上传封面，与首页放在同一层，再在编辑页填写完整文件名，例如 work-02.jpg。
- 头像为 avatar.jpg，微信二维码为 wechat.png。要替换时上传同名文件，确认更新后用另一台手机扫码核对。微信号文本只作补充。
- 项目内的演示与项目编号关联。编辑项目标题可保留演示。删除后新建的项目只显示普通图文和可选链接。
- 若改错，可从提交记录找到正确版本的 content.js，复制全文，按上面的步骤重新提交。无需删除仓库。

## 文件与运行

首页用 index.html、style.css 和 app.js。content.js 保存可编辑内容。editor.html 在本地浏览器生成内容文件，不保存账号或密钥。标题、搜索摘要及社交分享图在 index.html 的 head 里。页面无需构建，使用 GitHub Pages 的 main 分支根目录发布。图片、脚本和视频均在本仓库中，外部链接及线上发布需联网。

如需本机预览，安装 Python 3，在仓库根目录执行下方命令，然后打开 [本机首页](http://127.0.0.1:4173/)。

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

首页模具图是 AI 生成的结构示意。软件画面使用演示样件与练习数据，M01 为原创工业设计概念，视频内的波形和数值均为模拟内容。仓库未授予开源许可。
