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