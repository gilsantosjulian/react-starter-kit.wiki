```js
{
  /* We have set the value to false here because I don’t want the default editor 
   * configuration for file format to conflict with ESLint and Prettier.
   */
  "editor.formatOnSave": false,
  /* We have set the value to false here because we want not the installed plugin to work every 
   * time we hit save. Since ESLint is configured with Prettier configurations, every time 
   * you run npm commit command it will format and lint your code.
   */
  "eslint.autoFixOnSave": false
}

```