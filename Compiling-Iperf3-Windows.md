Install Cygwin x64
Dev, wget, git


``wget https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg  ``
``install apt-cyg /bin  ``

apt-cyg install git nano make cmake extra-cmake-modules automake autoconf gcc-core gcc-g++ gdb binutils cygwin-devel w32api-headers w32api-runtime  libguile3.0_1 libisl23 libmpc3 libgc1  


cd iperf  
autoconf  
autoheader  
./configure  
add #define HAVE_TCP_KEEPALIVE 1 in .src/iperf_config.h  
make && make install  
whereis iperf3  
cygcheck iperf3  

C:\cygwin64\usr\local\bin\iperf3  
C:\cygwin64\bin\cygcrypto-1.1.dll  
C:\cygwin64\bin\cygwin1.dll  
C:\cygwin64\bin\cygz.dll  
