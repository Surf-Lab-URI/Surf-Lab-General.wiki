You will first need to get Oceananigans running on GPU on SDSC Expanse. We will hopefully have a wiki page about that soon, but here's a [discussion post](https://github.com/CliMA/Oceananigans.jl/discussions/4796) about it for now.

Then you can try to run [Greg's Numerical Wave Tank Scripts](https://github.com/glwagner/NumericalWaveTanks.jl/blob/main/experiments/constant_waves.jl) scripts. [Here](https://github.com/glwagner/NumericalWaveTanks.jl/issues/1) is a thread detailing some of what I did to get that running. You may want to take Greg’s advice and try deleting the Manifest.toml file and see if you can get it to run with the latest version of Julia, or you could just use the older version that I got working. One thing not mentioned in that thread is that you will have to load an appropriate CUDA module before you start Julia if you want to be able to do stuff on GPU (see the [this](https://github.com/CliMA/Oceananigans.jl/discussions/4796) post for more details)

# Installing NumericalWaveTank.jl and updating dependencies
cd into the directory you would like to project to be in and run the command
```
git clone https://github.com/glwagner/NumericalWaveTanks.jl
```
Next, cd into NumericalWaveTanks.jl, and delete the manifest.toml
```
rm Manifest.toml
```
The manifest.toml is an auto generated document that holds all the version information for all the project dependencies. The current Manifest.toml holds dependencies running on Julia 1.9, NOT the most recent version. Deleting it creates room for Julia to compile the most recent versions of all the dependencies, rather than listening to the manifest and installing outdated ones. When activating the project, Julia identifies that there is no manifest.toml and will rewrite the script with the most recent versions.

To activate the project:
```
julia
using Pkg
Pkg.activate(".")
Pkg.instantiate()
Pkg.status()
```
When activating, Julia will rewrite both the Manifest.toml and the Project.toml. Pkg.status() is just to verify all the dependencies are loaded in correctly. 

As of now, I am still working through updating all the files, as they use an old version of Oceananigans -> more to come!
