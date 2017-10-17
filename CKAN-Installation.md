## Install CKAN on CentOS 7 tutorial
* Tutorial link: https://github.com/ckan/ckan/wiki/How-to-install-CKAN-2.x-on-CentOS-7
  * This only works for CKAN 2.4.1
  * CKAN may not works with the lastest Solr
  * If you are installing it in a private cloud platform, it's very likely the IP port has already been taken care of so ignore step 12.
  * Make sure all of file permissions are set right and disable the SElinux if necessary: https://stackoverflow.com/questions/46700708/500-internal-error-permission-denied-after-following-the-centos-7-installation
  * Make sure to replace the pass in the following line with the Postgres password
`sqlalchemy.url = postgresql://ckan_default:pass@localhost/ckan_default`
and add the following configuration
`ckan.site_url = http://default.yourdomain.com`
N.B. So far, it seems CKAN works best on Ubuntu.

## Install CKAN on Ubuntu through package
* Tutorial link: http://docs.ckan.org/en/latest/maintaining/installing/install-from-package.html
  * This usually works for the latest version of CKAN
  * In this tutorial, Apache works behind the Ngnix
  * Change it to https protocol if you see this unusual problem: https://stackoverflow.com/questions/46774582/everything-works-fine-with-ckan-through-vpn-but-when-accessed-from-the-public by following the link below:
    https://github.com/conwetlab/ckanext-oauth2/wiki/Starting-CKAN-over-HTTPs-using-Apache-and-Nginx
  * When you need key and crt file to restart the Ngix, refer to the following link:
    https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04
  * After changing it to https protocol, it is also necessary to updated `/etc/ckan/default/production.ini ckan.site_url` to use https:// ...
    * Reference: https://github.com/ckan/ckan/issues/1773
  * If you want DataPuser to continue working, you must modify the file `/etc/ckan/default/production.ini` and set the setting `ckan.site_url` properly:
  ```ckan.site_url = https://YOUR_SECURE_CKAN_INSTANCE_HOST:YOUR_SECURE_CKAN_INSTANCE_PORT```
  
  * Solution to the solr jsp problem: https://stackoverflow.com/questions/32047288/ckan-solr-jsp-support-not-configured



