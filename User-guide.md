# Hexo theme - casual support config and self definition

- [Config](#config)
  + [Add about page](#add_about_page)
  + [Modify favicon](#modify_favicon)
  + [Add about me](#add_about_me)
  + [Add social links](#add_social_links)
  + [Modify post preview lines in home page](#modify_post_preview_lines_in_home_page)
  + [Add comments](#add_comments)
  + [Add local search](#add_local_search)
  + [Etc](#etc)
- [Personal definition](#personal_definition)
  + [Install the dependencies](#install_the_dependencies)
  + [Modify the structure](#modify_the_structure)
  + [Modify the style](#modify_the_style)
  + [Run build](#run_build)
  + [Hexo gernerate](#hexo_gernerate)


***

## Config

### Add_about_page
- In blog root dir
```
$ hexo new page about
```

- Modify source/about/index.md
```
---
title: About me
layout: "about"
---
//Add personal info you'd like to add
```

### Modify_favicon
Add files to themes/casual/source/ and modify _config.yml
```
favicon: /favicon.png
```

### Add_about_me
Just modify _config.yml
```
aboutme: 朝着前端打怪升级中 | 目前从事闪存产品的固件和测试工具开发工作 | 多特蒙德死忠
```

### Add_social_links
Just modify _config.yml
```
social:
  github: http://github.com/littlewin-wang
  twitter: http://twitter.com/littlewin_wang
  weibo: http://weibo.com/fredinweibo
```

### Modify_post_preview_lines_in_home_page
In the post add `<!-- more -->` tag, the contents of the above will be on the home page preview.

### Add_comments
Modify disqus(or duoshuo) items, value is your disqus(or duoshuo) id.
```
# Comment
# e.g disqus: seansun
disqus:
duoshuo: littlewin
```

### Add_local_search
In blog root _config.yml
```
# Search
search:
  path: search.xml
  field: all
```

### Etc
#### Modify the site set up time
Add `startyear` items in theme config


***

## Personal_definition
### Install_the_dependencies
In the theme dir, install the dependencies
```
$ npm install
```

### Modify_the_structure
Change jade files in `casual/layout`

### Modify_the_style
Change scss files in `casual/source/scss`

### Run_build
In the theme dir, run `npm run sass`

### Hexo_gernerate
Then remove the `node_modules` under the the theme dir.
In the blog dir, run:
```
$ hexo g
$ ...
$ hexo s
```
Enjoy