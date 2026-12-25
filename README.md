# 我的博客

网址：https://aizhang453-hash.github.io/

## 在网站上写文章

打开 https://aizhang453-hash.github.io/admin/ （网站最下面的「管理」），登录以后：

1. 点「文章」，再点新建。
2. 写标题、标签、正文，要插图片就点图片按钮。
3. 点保存。等一两分钟，文章就会出现在首页。

没写完可以先关掉「在网站上显示」再保存。注意这个仓库是公开的，关掉以后别人还是能在 GitHub 上找到这篇。

「关于我」和「作品」也能在后台的「其他页面」里改。界面是英文的话，点右上角头像，在设置里换成中文。

## 第一次登录后台

1. 先藏好邮箱：打开 https://github.com/settings/emails ，勾上 **Keep my email addresses private**。
   不然每次保存，你的真实邮箱都会出现在公开的修改记录里。
2. 生成钥匙：打开[这个链接](https://github.com/settings/personal-access-tokens/new?name=blog-admin&expires_in=366&contents=write)，有几项已经帮你填好了。
   - Repository access 选 **Only select repositories**，再选 `aizhang453-hash.github.io`，只选这一个。
   - Permissions 里只要有 **Contents: Read and write** 就够了（Metadata 会自动加上）。
   - 点 Generate token，复制那一长串字。它只显示这一次。
3. 回到后台，点用 token 登录的按钮，把它贴进去。

钥匙等于密码：不要发给别人，不要写进文章，不要在公用电脑上登录。
丢了、泄露了或者一年后过期了，就到 https://github.com/settings/personal-access-tokens 删掉旧的，再生成一把。

## 在电脑上写文章

在 `_posts` 文件夹里新建一个文件，名字是 `年-月-日-英文短名.md`，比如 `2027-01-01-new-year.md`：

```
---
title: 新年快乐
date: 2027-01-01 10:00
tags:
  - 生活
---

正文从这里开始。
```

标题里有英文冒号 `:` 时，要用引号包起来：`title: "Python: 第一课"`。
如果在网站上写过文章，改电脑上的文件之前要先 `git pull`，把最新的拿下来。

## 常用的排版记号 (Markdown)

| 想要的效果 | 这样写 |
| --- | --- |
| 小标题 | `## 小标题` |
| 加粗 | `**加粗**` |
| 列表 | 每行开头写 `- ` |
| 链接 | `[显示的字](https://网址)` |
| 图片 | 把图片放进 `assets/uploads` 文件夹，再写 `![图片说明](/assets/uploads/图片名.jpg)` |

## 想改什么，去哪个文件

| 想改的东西 | 文件 |
| --- | --- |
| 博客名、首页上的那句介绍 | `_config.yml` |
| 「关于我」 | `about.md` |
| 「作品」 | `_data/projects.yml` |
| 颜色、字号 | `assets/style.css` |
| 每一页的顶部和底部 | `_layouts/default.html` |
| 写作后台有哪些格子 | `admin/config.yml` |

## 草稿

没写完的文章放进电脑上的 `_drafts` 文件夹，它不会上传。
这个仓库是公开的，上传过的东西 (包括后来删掉的) 别人都能看到。
