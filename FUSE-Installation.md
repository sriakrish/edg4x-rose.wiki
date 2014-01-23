### Software Requirements
***
* **SIGHT**
* **ROSE**
 * gcc 4.2 or gcc 4.4 (required by ROSE edg4x)
 * boost 1.47 or less
 * dot
 * latex
 * autotools

***

### Installing SIGHT
* SIGHT is a debug logging software used within FUSE
* Clone from the following url 
`git clone https://github.com/bronevet/sight.git sight`
* Run `make` inside sight folder
* The libraries `libsight_layout.a libsight_structure.a` will be created

***

**Building FUSE**
* Create a new builddir
* <code> cd builddir </code>
* Configure rose with the following options
<pre><code>/path/to/configure --with-boost=/path/to/boost/install --with-CXX_DEBUG=-ggdb3 --with-CXX_WARNINGS=-Wall --with-java=no --with-fortran=no --with-sight=/path/to/sight </pre></code>
* <code> make builddir/src </code> builds ROSE src
* <code> make builddir/projects/fuse </code> builds FUSE
* <code> make builddir/projects/fuse/src check-fuse </code> to check the installation
* For detailed instructions on installing ROSE please refer to the [manual](http://rosecompiler.org/ROSE_UserManual/ROSE-UserManual.pdf)
