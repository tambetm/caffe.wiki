= How to run Caffe in EENet =

== 1. Install protobuf ==

EENet has most of the prerequisites already installed, only protobuf is an old version. To install recent version of protobuf:

<pre>wget https://github.com/google/protobuf/releases/download/v2.6.1/protobuf-2.6.1.tar.gz
tar xzf protobuf-2.6.1.tar.gz
cd protobuf-2.6.1
./configure --prefix=$HOME
make
make install</pre>

I’m happy to have all stuff installed to <code>$HOME/lib</code> and <code>$HOME/bin</code>. If you want something else, use <code>./configure --prefix=$HOME/protobuf</code> or similar.

Add those directories to corresponding paths in your <code>.bash_profile</code> or <code>.bashrc</code> '''before''' standard path:

<pre>export PATH=$HOME/bin:$PATH
export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH:/opt/opencv-2.4.10/lib</pre>

While we are at it, I added OpenCV as well. Log out-in so they take effect.

== 2. Install Caffe ==

<pre>git clone https://github.com/tambetm/caffe.git
cd caffe
cp Makefile.config.example Makefile.config</pre>

Now change following lines in Makefile.config: 
<ol style="list-style-type: decimal;">

<li><p>Comment out lines 26-27:</p>
<pre>
#             -gencode arch=compute_50,code=sm_50 \
#             -gencode arch=compute_50,code=compute_50
</pre>

<li><p>To make use of Intel Math Library for faster matrix operations change lines 33, 37 and 38:</p>
<pre>BLAS := mkl
...
BLAS_INCLUDE := /opt/intel/mkl/include
BLAS_LIB := /opt/intel/mkl/lib</pre></li>

<li><p>Change line 48 to point to Numpy installation in your virtualenv '''sandbox''':</p>
<pre>              $(HOME)/sandbox/lib64/python2.7/site-packages/numpy/core/include</pre></li>

<li><p>Add protobuf and OpenCV directories to library and include paths at lines 62-63:</p>
<pre>INCLUDE_DIRS := $(PYTHON_INCLUDE) $(HOME)/include /usr/local/include /opt/opencv-2.4.10/include
LIBRARY_DIRS := $(PYTHON_LIB) $(HOME)/lib /usr/local/lib /usr/lib /opt/opencv-2.4.10/lib </pre>
<p>'''NB!''' Protobuf includes and libraries must go '''before''' <code>/usr/local</code>!!!</p></li></ol>

In addition you need to change the line 228 in Makefile to:
<pre>
        LIBRARIES += boost_thread-mt stdc++
</pre> 

Then it is useful to push compilation to cluster nodes:

<pre>srun --cpus-per-task=8 make all -j8
srun --cpus-per-task=8 make test -j8
srun --gres=gpu:1 --constraint=K20 make runtest
srun make pycaffe</pre>

== 3. Testing the installation ==

Activate Python virtualenv and install missing dependencies:

<pre>source ~/sandbox/bin/activate
pip install jinja2
pip install tornado
pip install pyzmq
pip install jsonschema
pip install ipython
pip install matplotlib
pip install protobuf
pip install pyyaml
pip install scikit-image</pre>

Then run IPython notebook on GPU server, without browser and listening all interfaces:

<pre>cd examples
srun --gres=gpu:1 --constraint=K20 ipython notebook --no-browser --ip='*'</pre>

Now you have to figure out, on which node your code runs. Use <code>squeue</code> command in other window for that. Once you have figured that out, open in your browser something like http://idu41.grid.eenet.ee:8888.

'''NB!''' Leaving that IPython notebook open without any security for long time is potentially dangerous!