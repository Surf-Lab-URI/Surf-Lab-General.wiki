Start with this for install:
[Installing Oceananigans](https://github.com/CliMA/Oceananigans.jl/wiki/Installation-and-getting-started-with-Oceananigans)
Then try to get through this tutorial. You will need GPU for the second part of the tutorial, so that would require running on a supercomputer or a desktop computer with a nice GPU
[Quick Start Guide to Oceananigans](https://clima.github.io/OceananigansDocumentation/stable/quick_start/)

For info on running Greg Wagner's [Numerical Wave Tank Script](https://github.com/glwagner/NumericalWaveTanks.jl/blob/main/experiments/constant_waves.jl), see the wiki page for that.

# Running the Quick Start Oceananigans Test Programs
Once Julia and oceananigans are installed on expanse, run Julia
```bash
julia
```
Install the following packages required for quick start

CairoMakie:
```bash
using Pkg
Pkg.add("GLMakie")
```
CUDA:
```bash
pkg> add CUDA
```

Once installed, you can quit julia
```bash
exit()
```

From the login node, create new files containing the quick start programs found [https://clima.github.io/OceananigansDocumentation/stable/quick_start/ here.]

Next, request an interactive gpu node from expanse
```bash
srun --partition=gpu-debug --pty --account=uri107 --ntasks-per-node=10 --nodes=1 --mem=96G --gpus=1 -t 00:30:00 --wait=0 --export=ALL /bin/bash
```

You will know you are in the node, as your hostname will change from login to the node (ie. [csuper@login02 oceananigans] -> [csuper@exp-7-59 oceananigans]).

Next, load the modules needed for the programs
```bash
module purge
module load slurm
module load gpu/0.15.4
module load gcc/7.2.0
module load cuda/11.0.2
module list
```
The final line "module list" will display all the modules running, and should look like this:
```
1) slurm/expanse/23.02.7   2) gpu/0.15.4 (g)   3) gcc/7.2.0   4) cuda/11.0.2
  Where:
   g:  built natively for Intel Skylake
```

From here, you can run each file using
```bash
julia ./<file_name>
```

# Setting up Jupyter Notebooks with a Julia Kernel in VSCode
In VSCode, you need to have the following extensions added: Jupyter, Jupyter Cell Tags, Jupyter Notebook Renderers, Jupyter PowerToys, Jupyter Slide Show, Pylance, Python, Python Debugger, and Jupyter Keymap.

Julia needs to have the following packages installed to set up a Julia based Kernel for Jupyter Notebooks in VSCode:
```
pkg> add IJulia
pkg> add Conda
pkg> add Kernel Abstractions
```
These can all be added from the login node. 

Open a Jupyter notebook, and load a GPU node:
```
srun --partition=gpu-shared --pty --account=uri107 --ntasks-per-node=20 --nodes=1 --mem=96G --gpus=1 -t 01:00:00 --wait=0 --export=ALL /bin/bash
```

Load modules needed on the kernel:
```
module purge
module load gpu/0.15.4
module load gcc/7.2.0
module load cuda/11.0.2
```

Request a kernel:
```
~/.julia/conda/3/x86_64/bin/jupyter lab --no-browser --ip=0.0.0.0 --port=8888
```

To verify everything is loaded correctly, in your notebook, run 
```
gethostname()
```
The output should be the GPU node.

Next verify CUDA is compiled correctly
```
using CUDA
CUDA.versioninfo() |> println
```
The output should look something like this:
```
CUDA toolchain: 
- runtime 12.9, artifact installation
- driver 525.85.12 for 12.0
- compiler 12.9
CUDA libraries: 
- CUBLAS: 12.2.5
- CURAND: 10.3.10
- CUFFT: 11.4.1
- CUSOLVER: 11.7.5
- CUSPARSE: 12.5.10
- CUPTI: 2025.2.1 (API 12.9.1)
- NVML: 12.0.0+525.85.12
Julia packages: 
- CUDA: 5.9.0
- CUDA_Driver_jll: 13.0.1+0
- CUDA_Compiler_jll: 0.2.1+0
- CUDA_Runtime_jll: 0.19.1+0
Toolchain:
- Julia: 1.12.0
- LLVM: 18.1.7
1 device:
  0: Tesla V100-SXM2-32GB (sm_70, 31.736 GiB / 32.000 GiB available)
nothing
```

However, if the output looks something like this, 
```
[36m[1m[ [22m[39m[36m[1mInfo: [22m[39mPrecompiling CUDA [052768ef-5323-5732-b1bb-66c8b64840ba] (cache misses: target mismatch (2))
    SYSTEM: caught exception of type :MethodError while trying to print a failed Task notice; giving up
```
Thats ok, its an easy fix!

Back in the terminal run:
```
julia
using CUDA
exit()
```

This will allow Julia to precompile the dependencies for CUDA on the GPU node. Once completed, load modules again, request a new kernel, and run the two tests again. 

From here, I was able to run the Oceananigans test files all from the same notebook with no issues!
