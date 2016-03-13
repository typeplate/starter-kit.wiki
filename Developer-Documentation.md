This WIKI is where you can learn more about Typeplate and how to use it in your projects.

- **$Variables & Config**
  - [_typeplate-vars.scss](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-vars.scss)
- **Author @functions**
  - [Context Calculator](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-functions.scss#L1-L9)
  - [Measure Margin](https://github.com/typeplate/starter-kit/blob/master/scss/_typeplate-functions.scss#L12-L27)
- **Author @mixins**
  - *Font Size Adjust*
  ```scss
    body { @include typl8-font-size-adjust([none | <number>]); }
  ```
  - *Ampersand*
  ```scss
    p { @include typl8-ampersand([$fontfamily...]); }
  ```
- **Author Utilities**
  - *Drop Cap*
  ```scss
    p.typl8-drop-cap
  ```
  - *Dictionary Styles*
  ```scss
    dl.typl8-dictionary-style
    dl.typl8-lining
  ```