Welcome to the docs wiki!

### Issues and fixes:

***

1. While installing Compass (Ruby) on Windows got the following error:
Unable to download data from https://rubygems.org/ - SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed
Fix:
http://stackoverflow.com/questions/19150017/ssl-error-when-installing-rubygems-unable-to-pull-data-from-https-rubygems-o/27298259#27298259
(cert external CA Root pem file needs to be added in ssl_certs dir)
