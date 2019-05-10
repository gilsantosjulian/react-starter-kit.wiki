```js
{
  /* 
   * Field contains your package’s name, and must be lowercase and one word, and 
   * may contain hyphens and underscores.
   */
  "name": "react-starter-kit",
  // Field must be in form x.x.x and follow the semantic versioning guidelines. 
  "version": "1.0.0",
  // Brief description of the project. It's useful when we want to upload the project to the NPM repositories
  "description": "starter kit for building web apps with react",
  // Main source project file or entry point. From this file, the rest of files are called 
  "main": "src/index.js",
  // Name of the project creator. If is an object, includes the following properties: {name, email, url}
  "author": {
    "name": "Luis Angel Barrancos Ortiz (luisbar)",
    "email": "luisbar180492@gmail.com"
  },
  /*
   * Same that the author param, but instead that be an object or string, it's an array that 
   * includes collaborators information
   */
  "contributors": [
    {
      "name": "Julian Gil Santos",
      "email": "gilsantosjulian@gmail.com"
    }
  ],
  // It is a string with a project URL
  "homepage": "https://gitlab.com/luisbar/react-starter-kit#README",
  /*
   * It is an object that specifies the repository type and URL where is located the project code. 
   * It's used the below format:
   */
  "repository": {
    "type": "git",
    "url": "git+https://gitlab.com/luisbar/react-starter-kit.git"
  },
  /*
   * It is a string with a valid URL where will be possible to report project problems. 
   * Usually the respository issues link
   */
  "bugs": {
    "url": "https://gitlab.com/luisbar/react-starter-kit/issues"
  },
  /*
   * It is a string that specify what type of licence we define to the use of this project, either by 
   * personal, comercial, open or private form.
   */
  "license": "ISC",
  /*
   * It is an object that specifies commands that we can run inside of our project, associated them 
   * one keyword in order to npm (or yarn) recognize them when we wants to execute them.
   * There are some predefined scripts in whole projects at moment to use npm, like: start, install, 
   * preinstall, pretest, test, and posttest among others.
   */
  "scripts": {
    "test": "jest",
    "commit": "git cz",
    "start": "webpack-dev-server --config ./config/webpack.dev.js",
    "build": "webpack --config ./config/webpack.prod.js",
    "prettier": "prettier 'src/**/*.{ts,tsx}' --write",
    "lint": "eslint --debug 'src/**/*.{ts,tsx}'",
    "lint:write": "eslint --debug 'src/**/*.{ts,tsx}' --fix"
  },
  /*
   * Husky basically let’s you Git hook. That means we can perform some certain actions
   * when you are about to commit or when you are about to push code to a branch.
   * So every time you commit or push, it will execute a certain script or command 
   */
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged" // This command is executed before committing our code.
    }
  },
  /*
   * Lint-staged helps you run linters on staged files, so that bad code doesn’t get 
   * pushed to your branch.
   * What this command will do is run the lint:write command first, run prettier and then add it in the 
   * staging area. It will run this command for only .ts & .tsx files, but we can do the 
   * same for other files as well if you want.
   */
  "lint-staged": {
    "*.(ts|tsx)": [
      "npm run prettier",
      "npm run lint:write",
      "git add"
    ]
  },
  /*
   * Same format that dependencies, but here we can include all libraries that don't be necessary 
   * to the project run on production, or when will be required or install inside other. With this
   * we save it to who import the project or have dependencies installed that can't be necessary to 
   * this works (for instance test tools).
   */
  "devDependencies": {
    "awesome-typescript-loader": "^5.2.1",
    "babel-eslint": "^10.0.1",
    "clean-webpack-plugin": "^2.0.1",
    "commitizen": "^3.0.7",
    "cz-conventional-changelog": "^2.1.0",
    "eslint": "^5.16.0",
    "eslint-config-airbnb": "^17.1.0",
    "eslint-plugin-babel": "^5.3.0",
    "eslint-plugin-import": "^2.17.2",
    "eslint-plugin-jsx-a11y": "^6.2.1",
    "eslint-plugin-react": "^7.13.0",
    "html-loader": "^0.5.5",
    "html-webpack-plugin": "^3.2.0",
    "husky": "^2.1.0",
    "lint-staged": "^8.1.5",
    "prettier": "^1.17.0",
    "source-map-loader": "^0.2.4",
    "typescript": "^3.4.3",
    "webpack": "^4.30.0",
    "webpack-cli": "^3.3.0",
    "webpack-dev-server": "^3.3.1",
    "webpack-merge": "^4.2.1",
    "workbox-webpack-plugin": "^4.3.0"
  },
  /* 
   * It is an object that save the names and versions of each dependency that we have installed
   * into project. Of this form, every time that somebody get a copy of this project, and run the
   * npm install command, will be install all dependencies that here are defined, so that we will
   * have not compatibility problems to run the project.
   */
  "dependencies": {
    "@types/react": "^16.8.13",
    "@types/react-dom": "^16.8.4",
    "navi": "^0.12.6",
    "react": "^16.8.6",
    "react-dom": "^16.8.6",
    "react-navi": "^0.12.6"
  },
  /*
   * It is an object that we can to pass values and use them like env variables inside of our project.
   * Any user that import this project, can be rewrite these variables with own values and use them 
   * the normal form
   */
  "config": {
    "commitizen": {
      "path": "./node_modules/cz-conventional-changelog"
    }
  }
}

```