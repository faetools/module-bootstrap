Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-bootstrap
```

and have the pages render the `head/css` partial of [module-css-bundler](https://github.com/faetools/module-css-bundler) in their head, as the [example site](exampleSite/layouts/_default/baseof.html) does. Bootstrap's classes then work on every page:

```html
<div class="alert theme-primary">Hello world!</div>
```

The version is the one `go.mod` names, Bootstrap 6 for now, which is still an alpha release. It renames classes of Bootstrap 5: `alert theme-primary` was `alert alert-primary`.
