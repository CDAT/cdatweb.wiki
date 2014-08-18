    export UVCDAT_BUILD="/Users/harris112/Build/uvcdat/"
    export UVCDAT_INSTALL="/usr/local/uvcdat/14-08-12/"
    export UVCDAT_ANONYMOUS_LOG="yes"  (added to -->/bin/setup_runtime.sh)
    source /usr/local/uvcdat/14-08-12/bin/setup_runtime.sh

    cd ~/Build/cdatweb/
    cmake -DUVCDAT_DIR="${UVCDAT_INSTALL}" -DParaView_DIR="${UVCDAT_BUILD}/build/ParaView-build" ~/Projects/uv-cdat/cdatweb/
    make

    cd ~/Projects/uv-cdat/cdatweb
    which pip 
    /usr/local/uvcdat/14-08-12/Library/Frameworks/Python.framework/Versions/2.7/bin/pip
    pip install -U -r requirements.txt
    pip install simplejson
    
    cd ~/Build/cdatweb 
    ./bin/uweb-server 
    killall Python
    
