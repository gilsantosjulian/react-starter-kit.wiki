## Webpack common

```js
// Node module for managing paths
const path = require('path');
// Plugin for deleting the dist folder before Webpack compiles your files
const CleanWebpackPlugin = require('clean-webpack-plugin');
// Plugin for creating an html for serving our bundle (compiled files by Webpack) created by Webpack
const HtmlWebPackPlugin = require('html-webpack-plugin');

module.exports = {
  output: {
    // Name of your bundle (compiled files by Webpack)
    filename: '[name].js',
    // Location where Webpack will put your bundle (compiled files by Webpack)
    path: path.join(__dirname, '../dist'),
    // Path for serving static your files e.g. http://luisbar.xyz/ourStaticFile.png
    publicPath: '/',
  },
  resolve : {
    // Type of files that Webpack will compile
    extensions: [
      '.js',
      '.ts',
      '.tsx',
      '.json',
    ],
    // With this option you can import a file from views folder as if the views were in node_modules e.g. 
    // import('views/home') instead of import('./views/home') or import('../../../views/home')
    alias: {
      config: path.resolve(__dirname, '../src/config/'),
      views: path.resolve(__dirname, '../src/views/'),
    },
  },
  // Here you can put configurations that Webpack will use for compile your files
  module: {
    rules: [
      {
        // Regular expression for tsx and ts files
        test: /\.tsx|.ts?$/,
        use: [
          {
            // Library that Webpack will use for compiling tsx and ts files
            loader: 'awesome-typescript-loader',
          },
        ],
        // Option in order to Webpack ignore files inside of node_modules folder
        exclude: /node_modules/,
      },
      {
        // Regular expression for js files
        test: /\.js$/,
        use: [
          {
            // Library that Webpack will use for compiling js files
            loader: 'source-map-loader',
          },
        ],
        // Option in order to Webpack ignore files inside of node_modules folder
        exclude: /node_modules/,
      },
      {
        // Regular expression for html files
        test: /\.html$/,
        use: [
          {
            // Library that Webpack will use for compiling html files
            loader: 'html-loader',
            options: {
              // Webpack will minimize your html files in order to reduce their size
              minimize: true,
            },
          },
        ],
        // Option in order to Webpack ignore files inside of node_modules folder
        exclude: /node_modules/,
      },
    ],
  },
  plugins: [
    new CleanWebpackPlugin(),
    new HtmlWebPackPlugin({
      // Template to be used in order to Webpack create a copy inside of your dist folder
      template: './public/index.html',
      // Name of your copy that Webpack will create inside of your dist folder
      filename: './index.html',
    }),
  ],
};
```

## Webpack dev

```js
// Node module for managing paths
const path = require('path');
// Library for merging Webpack configurations (objects)
const webpackMerge = require('webpack-merge');
// Common Webpack configuration
const commonWebPackConfiguration = require('./webpack.common');

module.exports = webpackMerge(commonWebPackConfiguration, {
  // Files that Webpack will compile
  entry: [
    path.join(__dirname, '../src/index.tsx'),
  ],
  // Enable Webpack modules for building a development bundle
  mode: 'development',
  devServer: {
    // Enable 'hot reloading'
    hot: true,
    // Compress the bundle
    compress: true,
    // Port where your app will run
    port: 3000,
    // Enable history API, without this option your router won't work
    historyApiFallback: true,
    // Option for open your app when it has been built
    open: true,
  },
});
```

## Webpack prod

```js
// Node module for managing paths
const path = require('path');
// Library for merging Webpack configurations (objects)
const webpackMerge = require('webpack-merge');
// Plugin for creating a service worker with Workbox, this service worker will be used in production for // redirecting all traffic to your index.html file, thus, the router library will work
const WorkboxWebpackPlugin = require('workbox-webpack-plugin');
// Common Webpack configuration
const commonWebPackConfiguration = require('./webpack.common');

module.exports = webpackMerge(commonWebPackConfiguration, {
  // Files that Webpack will compile
  entry: [
    path.join(__dirname, '../src/indexWithServiceWorker.ts'),
  ],
  // Enable Webpack modules for building a production bundle, so, the bundle will be minified with terser- 
  // webpack-plugin
  mode: 'production',
  plugins: [
    new WorkboxWebpackPlugin.GenerateSW({
      // Name of your service worker
      swDest: 'webpack-service-worker.js',
      // Instructs the latest service worker to take control of all clients as soon as it's activated
      clientsClaim: true,
      // Instructs the latest service worker to activate as soon as it enters the waiting phase
      skipWaiting: true,
      // Files to ignore
      exclude: [/\.map$/, /asset-manifest\.json$/],
      // Option for downloading Workbox
      importWorkboxFrom: 'local',
      // Option for redirecting all traffic to your index.html
      navigateFallback: '/index.html',
    }),
  ]
});
```