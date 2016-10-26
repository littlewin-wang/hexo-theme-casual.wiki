# Hexo theme - casual support config and self definition

## Directory
- [Config](#Config)
  + [Add tags page](#Add_tags_page)
  + [Add about page](#Add_about_page)
  + [Modify avatar and favicon](#Modify_avatar_and_favicon)
  + [Add about me](#Add_about_me)
  + [Add social links](#Add_social_links)
  + [Modify post preview lines in home page](#Modify_post_preview_lines_in_home_page)
  + [Add comments](#Add_comments)
  + [Add swift_search](#Add_swift_search)
  + [Etc](#Etc)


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

### Add swift_search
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
