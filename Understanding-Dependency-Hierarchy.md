`js-coding-standards` installs some other WebDevStudio packages that control how JavaScript is linted. `js-coding-standards` does not contain any linting configuration, but instead simply requires the below configuration and plugin to install coding standards.

### Dependency Tree 

- `@webdevstudios/js-coding-standards` requires:
    + `@webdevstudios/eslint-config-js-coding-standards` requires:
        * `@webdevstudios/eslint-plugin-js-coding-standards`

By installing `js-coding-standards` you install `@webdevstudios/eslint-config-js-coding-standards` for a selection of common rules which utilizes a custom ESLint plugin `@webdevstudios/eslint-plugin-js-coding-standards` for custom rules.
