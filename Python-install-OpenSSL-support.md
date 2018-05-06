
make sure OpenSSl install under shared mode
'''
export CFLAGS=-fPIC
./config shared --prefix=$HOME/yourlocaldir
make
make install
'''
Then install Python

in python setup.py
'''
search_for_ssl_incs_in = [
    '/home/hujas/yourlocaldir/lib/',
    '/home/hujas/yourlocaldir/include'
    ]

./configure --prefix=$HOME/yourlocaldir
make 
make install

'''