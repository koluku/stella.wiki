# 開発方針に関して

開発方法について以下のルールに従って行う。

## フォルダ構造

[]はフォルダを示す。

- [root]
  - [php]
    - index.php
    - single.php
    - page.php
    - tags.php
    - categories.php
    - search.php
    - header.php
    - comments.php
    - footer.php
  - [html]
    - [font]
      - 各種必要なフォント
    - [image]
      - 各種必要な画像
    - [jade]
      - index.jade
      - single.jade
      - page.jade
      - tags.jade
      - categories.jade
      - search.jade
      - _header.jade
      - _comments.jade
      - _footer.jade
    - [scss]
      - style.scss
      - _normalize.scss
      - _mod.scss
      - _var.scss
      - _mixin.scss
      - _layout.scss
      - _base.scss
    - index.jade
      - single.html
      - page.html
      - tags.html
      - categories.html
      - search.html
  - .gitignore
  - gulp.js
  - package.json
  - README.md
  - LICENSE.md
  - config.rb