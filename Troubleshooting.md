This page lists known issues and common mistakes made with PEWO.

### PEWO crashing after the 'taxit' command

**Issue**

This bug is related to the 'taxtastic' package, which is necessary to build pplacer 'reference packages'. It may appear when a local installation of 'pip3' is conflicting with the 'pip3' encapsulated in Anaconda environments. Unexpected interactions between local pip installation and Anaconda installation are a known issue in Anaconda.  

**Solution**
1. Remove the taxtastic package from your local 'pip3' packages :
```
conda deactivate
pip3 uninstall taxtastic
```
2. Remove the taxtastic package from your conda 'pip3' installation :
```
conda activate PEWO
pip3 unistall taxtastic
pip3 install taxtastic
```
