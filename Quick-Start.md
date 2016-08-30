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


TO BE CONTINUED