# Install Sublime text

## Install IDE

`sudo snap install sublime-text --classic`


## Verify

![verify](https://github.com/sergidl/Markdown/blob/main/img/Sublime%20text/2022-01-10%2018_35_08-xubuntu_20.10_limpia_(Instant%C3%A1nea_1)_%5BCorriendo%5D_-.png)

## Install Packages

![](https://github.com/sergidl/Markdown/blob/main/img/Sublime%20text/2022-01-11%2017_53_51-xubuntu_20.10_limpia_(sublime)_%5BCorriendo%5D_-_Oracl.png)

`import urllib.request,os,hashlib; h = '817937144c34c84c88cd43b85318b2656f9c3fac02f8f72cbc18360b2c26d139'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)`

![](https://github.com/sergidl/Markdown/blob/main/img/Sublime%20text/2022-01-11%2017_58_04-xubuntu_20.10_limpia_(sublime)_%5BCorriendo%5D_-_Oracl.png)

## Run code

![Run Python](https://github.com/sergidl/Markdown/blob/main/img/Sublime%20text/2022-01-11%2017_59_22-xubuntu_20.10_limpia_(sublime)_%5BCorriendo%5D_-_Oracl.png)