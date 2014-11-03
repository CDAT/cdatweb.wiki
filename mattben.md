.bashrc
 
   #Python
    PIP_CERT="/etc/pki/tls/certs/cspca.crt"
    export PIP_CERT

    #UVCDAT
    export GIT_SSL_NO_VERIFY=1 
    export QT=/usr/local/uvcdat/Qt/4.8.4/bin
    export PATH=$PATH:$QT

    #CDATWeb
    export UVCDAT_BUILD=/root/uvcdat-build
    export UVCDAT_INSTALL=/usr/local/uvcdat/14-29-10
    export UVCDAT_VISTRAILS= /usr/local/uvcdat/14-29-10/vistrails/vistrails
    export UVCDAT_PARAVIEW=/root/uvcdat-build/build/ParaView-build
    export UVCDAT_ANONYMOUS_LOG="yes"
    source /usr/local/uvcdat/14-29-10/bin/setup_runtime.sh

install uvcdat first, now cdatweb

    cd /var/www/uvcdat-cdatweb-build/
    cmake -DUVCDAT_DIR="${UVCDAT_INSTALL}" -DParaView_DIR="${UVCDAT_PARAVIEW}" /var/www/uvcdat-cdatweb
    make

set up the project 
* use uvcdat python
* use uvcdat pip

    cd /var/www/uvcdat-cdatweb
    pip install -U -r requirements.txt

find and install libxml2-python-2.6.21.tar.gz

    tar -xvf libxml2-python-2.6.21.tar.gz
    cd libxml2-python-2.6.21
    python setup.py install 
        
run the project

    /var/www/uvcdat-cdatweb-build/bin/uweb-server 

stop the project

    killall python 
    ps aux | grep -i manage
    

###ToDo
* install vtk_web
* install paraview_web