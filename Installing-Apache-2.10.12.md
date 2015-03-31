Installing httpd 2.10.12

1. Work Space

        mkdir devtools
        cd devtools
        mkdir tars

2. Clean up

        yum erase apr httpd httpd-devel

3. Install APR

        wget http://mirror.metrocast.net/apache//apr/apr-1.5.1.tar.gz
        tar zxvf apr-1.5.1.tar.gz 
        cd apr-1.5.1/
        ./configure
        make && make install
        cd ../
        apr-1.5.1.tar.gz tar/

4. Install APR-UTIL

        wget http://www.motorlogy.com/apache//apr/apr-util-1.5.4.tar.gz
        tar zxvf apr-util-1.5.4.tar.gz 
        cd apr-util-1.5.4/
        ./configure --with-apr=/usr/local/apr
        make && make install
        cd ../
        mv apr-util-1.5.4.tar.gz tar/

5. Install APR-ICONV

        wget http://mirror.metrocast.net/apache//apr/apr-iconv-1.2.1.tar.gz
        tar zxvf apr-iconv-1.2.1.tar.gz 
        cd apr-iconv-1.2.1/
        ./configure --with-apr=/usr/local/apr
        make && make install
        cd ../
        mv apr-iconv-1.2.1.tar.gz tar/

6. Install PCRE

        wget http://sourceforge.net/projects/pcre/files/pcre/8.36/pcre-8.36.tar.gz
        tar zxvf pcre-8.36.tar.gz 
        cd pcre-8.36/
        ./configure
        make && make install
        ../
        mv pcre-8.36.tar.gz tar/

7. Install HTTPD

        wget http://mirrors.koehn.com/apache//httpd/httpd-2.4.12.tar.gz
        tar zxvf
        cd httpd-2.4.12
        ./configure --with-apr=/usr/local/apr --with-pcre=/usr/local/bin/pcre-config
        make && make install
        mv httpd-2.4.12.tar tar/

8. Testing and Config

        vim /usr/local/apache2/conf/httpd.conf 
        /usr/local/apache2/bin/apachectl -k start
