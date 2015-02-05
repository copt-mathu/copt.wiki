# Installation
<p style="text-align: justify;">
C++-based open source library COPT is still under development now. 
Here we only provide installation guide on platform Os X and Linux Ubuntu.
The usage on other platforms is not carefully tested, thus we only provide some hints.
In all, COPT depends on three third party libraries: BLAS, LAPACK and SparseSuite and COPT itself only needs header files. 
</p>
## Os X
<p style="text-align: justify;color:red;">
Fortunately, BLAS and LAPACK are built-in libraries in Os X. The only thing you have to do before using COPT is to install SparseSuite. At first if you do not have command line tool you can download and install it from App Store. Then you download the source code of SuiteSparse on http://faculty.cse.tamu.edu/davis/suitesparse.html. You can install it based on the guide of SuiteSparse. Here we introduce our procedure. First we rename the “SuiteSparse_config_mac.mk” to “SuiteSparse_config.mk” in the dictionary 'SuiteSparse-config' and then we type make and sudo make install in terminal. After that SuiteSparse is successfully installed. To use COPT, you just need to contain the path of 'include' in COPT and include the file 'Core' in your project. 
</p>
## Linux Ubuntu
<p style="text-align: justify;">
LAPACK is built in Ubuntu and you can install BLAS by typing the command sudo apt-get install libblas-dev. The installation of SuiteSparse is similar with that on Os X. A little difference is that you do not need to rename the file and just type 'make' and 'sudo make install'. 
</p>
## Windows
<p style="text-align: justify;">
So far, we have not written any code on Windows but here we provide some hints to use COPT in visual studio.
You need to have the binaries of BLAS, LAPACK and SuiteSparse which can be done by visiting the homepage of these great libraries. Then you include the path of our library in your project and then our library should work now.
</p>