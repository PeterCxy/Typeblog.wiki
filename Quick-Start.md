Before continuing
---

Please remember that Typeblog is not a commercial project and that Typeblog is originally created only for me myself maintaining my own blog. There is no warranty if you choose to follow this guide and set up your own blog. CONTINUE AT YOUR OWN RISK!

Example blog
---

See <https://github.com/PeterCxy/typeblog.net> for a working example following this guide and <https://typeblog.net> for a live one. Note that you will need to initialize and synchronize the submodules before diving into that example.

Prerequisites
---

* A Linux VPS or PC (not tested on other platforms)
* Node.js >= 4.0.0
* Npm
* Git

Diretory structure
---

```
/
- deps - for dependencies of the blog (The main Typeblog program will be installed into this folder also).
- posts - to store blog posts
- config.json - configuration of the blog
- package.json - define the blog as an Npm package for convenient installation and redistribution
```

Our blog will be a valid Npm package which we can run `npm install` to quickly set up the working environment for the entire blog. If willing to do so, it is also possible to put that whole blog into a Git repository just like what typeblog.net did.

Now let's start.

Initial configuration
---

We'll first clone the dependencies into the `deps` folder by `git clone`

1. Clone `https://github.com/PeterCxy/Typeblog` into `deps/Typeblog`
2. Clone `https://github.com/PeterCxy/typeblog-diaspora` into `deps/diaspora`

Set up Git submodules if you're using Git to manage your blog.

Edit `package.json` and type

```json
{
  "name": "typeblog.net",
  "version": "1.0.0",
  "description": "Source code of typeblog.net",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "./node_modules/.bin/typeblog"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/PeterCxy/typeblog.net.git"
  },
  "author": "PeterCxy",
  "license": "CC-BY-SA-4.0",
  "bugs": {
    "url": "https://github.com/PeterCxy/typeblog.net/issues"
  },
  "homepage": "https://github.com/PeterCxy/typeblog.net#readme",
  "dependencies": {
    "typeblog": "file:deps/Typeblog",
    "typeblog-markdown": "file:deps/Typeblog/plugins/markdown",
    "typeblog-highlight": "file:deps/Typeblog/plugins/highlight"
  }
}
``` 

Change the package name, the description, the author and the URLs to your own.

In the section `dependencies`, I have imported for you the main program and two plugins: `markdown` and `highlight`. The `markdown` module is used to parse Markdown contents in your blog, and the `highlight` module is used to attach highlight to code in your blog posts.

Now save and run `npm install`. Every time you upgrade the blog or change the configuration files, you'd better re-run `npm install` to ensure that the dependencies are also updated.

Edit `config.json` and type

```json
{
  "title": "Typeblog",
  "description": "Thoughtcrime does not entail death, thoughtcrime IS death",
  "url": "https://typeblog.net",
  "template_arguments": {
    "cover": "url_to_your_cover_file",
    "disqus_username": "your_username",
    "social": [
      {
        "url": "https://twitter.com/PeterCxy",
        "icon": "twitter"
      },
      {
        "url": "https://github.com/PeterCxy",
        "icon": "github-circle"
      }
    ],
    "navigation": [
      {
        "label": "About",
        "url": "/about/"
      },
      {
        "label": "Links",
        "url": "/links/"
      }
    ]
  },
  "plugins": [
    "npm://typeblog-highlight",
    "npm://typeblog-markdown"
  ],
  "posts": []
}
```

Change the title, description, cover (image url), disqus_username and home URL of the site. The `social` section are social icons shown on the top of each blog post, and the icon name are CSS classes in MaterialDesignIcons.com. See their website for all the icons. Edit the navigation menu, too.

The `posts` is a JSON array (separated with commas but no comma allowed for the last element) to store location of all the posts. We are now going to add the first post.

Hello, world
---

TO BE CONTINUED