## Building on LLNL Surface (CHAOS5) with existing TPLS


Clone Ascent:

```
git clone --recursive https://github.com/Alpine-DAV/ascent.git
```

Add CMake to your path:
```
export PATH=/usr/workspace/wsa/hmc_17/tpls/chaos_5_x86_64_ib/spack/opt/spack/linux-rhel6-x86_64/gcc-4.9.3/cmake-3.9.4-2wtqilrsopunhd55tjwvubux3v5k7yvy/bin/:$PATH
```

Configure and build Ascent using the ``host-config`` file that describes the compilers and dependencies:

```
cd ascent
mkdir build.debug
mkdir install.debug
cd build.debug
cmake -C /usr/workspace/wsa/hmc_17/tpls/chaos_5_x86_64_ib/surface86-chaos_5_x86_64_ib-gcc\@4.9.3-ascent.cmake -DCMAKE_INSTALL_PREFIX=../install.debug ../src
make
make install
```

Add Python to your path:
```
export PATH=/usr/workspace/wsa/hmc_17/tpls/chaos_5_x86_64_ib/spack/opt/spack/linux-rhel6-x86_64/gcc-4.9.3/python-2.7.14-fugu7bypo3viu73fx2fafi4si6lmbpdw/bin/:$PATH
```

Run a python example that uses Ascent:

```
cd ../
export PYTHONPATH=`pwd`/install.debug/python-modules
python install.debug/examples/python/ascent_python_render_example.py
```

If all goes well, ascent will render to the file ``out_ascent_render_3d.png`` 


Just in case it helps, you can read all about the build options in the Ascent docs:
http://ascent.readthedocs.io/en/latest/BuildingAscent.html

