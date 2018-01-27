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

## Running your own Python Script in Cloverleaf 3D

Note: Our tutorial docs provide a more detailed example: http://ascent.readthedocs.io/en/latest/Tutorial.html#demo-4-custom-python-extracts

Cloverleaf installs to:

```
install.debug/examples/proxies/cloverleaf3d
```

cd into this directory, and change the default ``ascent_actions.json`` file contents to:

```
[
  { "action": "add_extracts",
    "extracts":
    {
      "e1":
      {
        "type" : "python",
        "params":
        {
          "file" : "my_python_extract.py"
        }
      }
    }
  },
  {
    "action": "execute"
  },
  
  {
    "action": "reset"
  }
]
```

Create file ``my_python_extract.py``, with the following:
```
#
# most basic python example 
#
v = ascent_data()
print(v["state"])
```

Then run cloverleaf:

```
srun -n 2 cloverleaf3d_par
```

Every 10 cycles, you should see something like the following printed: 

```
{
  "time": 6.86995026218656,
  "domain_id": 0,
  "cycle": 200
}

{
  "time": 6.86995026218656,
  "domain_id": 1,
  "cycle": 200
}
```

This script is executed on each MPI task, ``input()`` provides each task's published data. 
This is a Conduit Node that conforms to the mesh blueprint. 

You can change ``my_python_extract.py`` to execute your logic

### Using MPI in your python script

```
#
# basic python example that uses mpi
#
from mpi4py import MPI
comm = MPI.Comm.f2py(ascent_mpi_comm_id())
# comm is an mpi4py communicator instance 
print('Mpi Comm Size = {}'.format(comm.Get_size()))

v = ascent_data()
print(v["state"])
```
