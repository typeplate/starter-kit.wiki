This WIKI is where you can learn more about Typeplate and how to use it in your projects.

- **$Variables**
  - [_typeplate-vars.scss](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-vars.scss)
- **@functions**
  - [Context Calculator](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-functions.scss#L1-L9)
  - [Measure Margin](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-functions.scss#L12-L27)
- **@mixins**
  - *Hyphens*
  ```scss
    body { @include typl8-hyphens([ none | manual | auto ]); }
  ```
  - *Small Caps *
  ```scss
    abbr { @include typl8-smallcaps([$color][, $font-weight]); }
  ```
  - *Ampersand*
  ```scss
    p { @include typl8-ampersand([$fontfamily...]); }
  ```
  - *Definitions*
  ```scss
    dl { @include typl8-definition-list-style([lining][,dictionary-style]); }
  ```