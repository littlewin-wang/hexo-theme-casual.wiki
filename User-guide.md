# Hexo theme - casual support config and self definition

- [Config](#config)
  + [Add tags page](#add_tags_page)
  + [Add about page](#add_about_page)
  + [Modify avatar and favicon](#modify_avatar_and_favicon)
  + [Add about me](#add_about_me)
  + [Add social links](#add_social_links)
  + [Modify post preview lines in home page](#modify_post_preview_lines_in_home_page)
  + [Add comments](#add_comments)
  + [Add swiftype search](#add_swiftype_search)
  + [Etc](#etc)
- [Personal definition](#personal_definition)
  + [Install the dependencies](#install_the_dependencies)
  + [Modify the structure](#modify_the_structure)
  + [Modify the style](#modify_the_style)
  + [Run build](#run_build)
  + [Hexo gernerate](#hexo_gernerate)


***

## Config
### Add_tags_page
- In blog root dir
```
$ hexo new page tags
```

- Modify source/tags/index.md
```
---
title: tags
layout: "tags"
---
```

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

### Modify_avatar_and_favicon
Add files to themes/casual/source/ and modify _config.yml
```
avatar: /avatar.png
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

### Add_swiftype_search
Set `true` in `swift_search` item in _config.yml
```
# Search
swift_search: true
```
then change the code in themes/casual/layout/partial/script.jade
```
//- swiftype search
- var ss = theme.swift_search
if ss
  script
    | (function(w,d,t,u,n,s,e){w['SwiftypeObject']=n;w[n]=w[n]||function(){(w[n].q=w[n].q||[]).push(arguments);};s=d.createElement(t);e=d.getElementsByTagName(t)[0];s.async=1;s.src=u;e.parentNode.insertBefore(s,e);})(window,document,'script','//s.swiftypecdn.com/install/v2/st.js','_st');

    | _st('install','TvAnFS4AVxjiJUvrZJRB','2.0.0');

```
More info pls refer to [search-engine-for-hexo-with-swiftype](http://www.jerryfu.net/post/search-engine-for-hexo-with-swiftype.html)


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