    export UVCDAT_BUILD="/root/uvcdat-build/"
    export UVCDAT_INSTALL="/usr/local/uvcdat/14-29-10/"
    export UVCDAT_ANONYMOUS_LOG="yes"  (added to -->/bin/setup_runtime.sh)
    source /usr/local/uvcdat/14-08-12/bin/setup_runtime.sh

    cd /var/www/uvcdat-cdatweb-build/
    cmake -DUVCDAT_DIR="${UVCDAT_INSTALL}" -DParaView_DIR="${UVCDAT_BUILD}/build/ParaView-build" /var/www/uvcdat-cdatweb
    make

    cd /var/www/uvcdat-cdatweb
    pip install -U -r requirements.txt
        
    /var/www/uvcdat-cdatweb-build/bin/uweb-server 
    killall Python 
    ps aux | grep -i manage
    