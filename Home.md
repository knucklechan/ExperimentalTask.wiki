# NPM Setup
In order to work behind the proxy 
1. List out the npm config  
*npm config list 
2. Set the ssl to false  
npm 
3. set the http proxy for npm  
 
# GIT Setup  
1. Replace the proxy  
*git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080  
2. Replace the download protocol  
*git config --global url.https://github.com/.insteadOf git://github.com/

# Project Setup
// 按指示初始化 NPM 設定檔 package.json
$ npm init 
// --save-dev 是可以讓你將安裝套件的名稱和版本資訊存放到 package.json，方便日後使用
$ npm install --save-dev babel-core babel-eslint babel-loader babel-preset-es2015 babel-preset-react html-webpack-plugin webpack webpack-dev-server