`@see` [#wdscodingstandards](https://twitter.com/hashtag/wdscodingstandards?src=hashtag_click&f=live) Follow along on Twitter.

---

## 09.29.2020

### TLDR

- Worked on Prettier integration with PHP, realized that you can only set one module in your `prettier` setting in `package.json` so created a middle-man module that will auto-load configs based on what coding standards package you have installed
- Implemented this on `js-coding-standards` a few times because of how the module works, but it's working completely with `js-coding-standards`

### Notes

- Released another patch version [1.2.1](https://github.com/WebDevStudios/js-coding-standards/releases/tag/1.2.1) that uses a [new module](https://www.npmjs.com/package/@webdevstudios/prettier-config-coding-standards) that will dynamically load configurations for other coding standards automatically if they are installed (done in preparation for the possibility that you may install CSS or PHP coding standard configs as well)
- Found that I had an error in `@webdevstudios/prettier-config-coding-standards` and issued another [patch](https://github.com/WebDevStudios/prettier-config-coding-standards/releases/tag/1.0.1) and published to npmjs.org
    + Released a new 1.0.1 version of this and it makes it's way into JS coding Standards automatically since PATCHES are allowed upstream now

See https://github.com/WebDevStudios/php-coding-standards/wiki/Captains-Log#09292020 for more information.

- Quick release of [1.0.1](https://github.com/WebDevStudios/prettier-config-js-coding-standards/releases/tag/1.0.1) (patch) of [WebDeStudios Prettier Shared Configurations](https://www.npmjs.com/package/@webdevstudios/prettier-config-js-coding-standards) that fixes issue where non-JS code was getting formatted with the config
- Updated [https://github.com/WebDevStudios/coding-standards-example-project](https://github.com/WebDevStudios/coding-standards-example-project) and the patch above came through automatically

---

## 09.28.2020

### TLDR

- JavaScript Coding Standards [1.2.0](https://github.com/WebDevStudios/js-coding-standards/releases/tag/1.2.0) was [released](https://www.npmjs.com/package/@webdevstudios/js-coding-standards) with [Prettier](http://prettier.io/) support!
- Found that somehow getting prettier to work with PHP is going to be a bit complicated, since the plugin is _not_ a composer package

### Notes

To catch everyone up, our initiative to publish a new version of [wd_s](https://wdunderscores.com/) soon has raised the priority of getting coding standards caught up, specifically around:

- [Prettier](http://prettier.io/) Integration
- Support for `@wordpress/scripts`
- [Husky](https://www.npmjs.com/package/husky) Integration

See [WebDevStudios/wd_s/issues/548](https://github.com/WebDevStudios/wd_s/issues/548) for more information.

#### Integrating Prettier with JS

---

## 09.25.2020

Worked on Prettier integration with JS Coding Standards, here are my updates for today:

- Published the new [WebDeStudios Prettier Shared Configurations](https://www.npmjs.com/package/@webdevstudios/prettier-config-js-coding-standards)
    + [Installed the new package on @webdevstudios/js-coding-standards](https://github.com/WebDevStudios/js-coding-standards/pull/12/files) for the next RELEASE
    + Gave this a quick test on the [example project](https://github.com/WebDevStudios/coding-standards-example-project), and it worked!
- Considered using `^` ranges for sub-packages of `js-coding-standards`, but came up with [why we shouldn't do that](https://github.com/WebDevStudios/js-coding-standards/wiki/Understanding-Dependency-Hierarchy#use--ranges)
- Release [1.2.0 of js-coding-standards](https://www.npmjs.com/package/@webdevstudios/js-coding-standards) with prettier support on npmjs.org
