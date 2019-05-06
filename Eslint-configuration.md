```js
// Export file like a node module
module.exports = {
  /* An environment defines global variables that are predefined. The available 
   * environments — in our case it is es6 and browser. 
   */
  env: {
    es6: true,
    browser: true,
  },
  // An array of strings — each additional configuration extends the preceding configurations. 
  extends: ['airbnb'],
  // Plugins are basically linting rules that we want to use.
  plugins: [],
  // By default ESLint uses Espree, but since we are using babel, we need to use Babel-ESLint.
  // 'babel-eslint': Does a great job at adapting eslint for use with Babel.
  parser: 'babel-eslint',
  /* In the options we tell ESLint that ecmaVersion is going to lint version 6. 
   * Since we are writing our code in an EcmaScript module and not a script we 
   * specify sourceType as module.
   */
  parserOptions: {
    ecmaVersion: 6,
    sourceType: 'module',
    ecmaFeatures: {
      jsx: true
    }
  },
  /* All the rules that we have extended and added with our plugins, we can change or override. 
   * rules is the place where you do it. I have already put comments in the Gist against each 
   * rule and for your understanding.
   */
  rules: {
    'import/no-unresolved': 'off', // is to resolve imports
    'react/jsx-filename-extension': ['error', {
      extensions: ['.tsx']
    }], // allow .tsx extension
    'react/jsx-one-expression-per-line': 'off', // disable put jsx expressions in a new line, 
    'react/prefer-stateless-function': 1, // Only use function components 'Warning'
    'no-console': 1, // Don't use console.log() 'Warning'
    'no-alert': 1, // Don't use alert()'Warning'
    'space-before-function-paren': 0, // space between functions
    'max-len': ['error', 90, 2, {
      ignoreUrls: true,
    }], // max lenght is of 90
    'padded-blocks': 'off', // turn off padding between block and first line of code, ej between block class and first line after
    'class-methods-use-this': 'off', // is useful when we call methods on class components
    'comma-dangle': ['error', 'always'], // use always trailing comas
    'no-trailing-spaces': 'off', // allow trailing spaces
  },
};
```