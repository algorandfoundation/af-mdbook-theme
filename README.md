# AF mdbook Theme

Shared AF theme for mdbook documentation

## Getting started

### Add as a submodule
- From the root of your mdBook repo run: `git submodule add git@github.com:af/af-mdbook-theme.git theme`
- Point mdBook at the theme by adding to `book.toml`:
  ```
  [output.html]
  theme = "theme"
  ```
- Commit the updated `.gitmodules` and the new `theme` folder reference.

### Override theme styles
- Create a file named `theme-override.css` in your mdBook repo (outside this repo).
- Add it to `book.toml` so mdBook loads it after the theme CSS:
  ```
  [output.html]
  additional-css = ["theme-override.css"]
  ```
- Put any overrides in that file; mdBook will merge them after the theme’s styles.
