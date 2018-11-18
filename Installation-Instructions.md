# Installation instructions 

These installation instructions are meant for Ubuntu Linux, and have been tested on a new install of Ubuntu 18.04 with updates.
There are three methods offered for installation: 1) from conda packages 2) with Docker 3) from source files
The first two are meant for production and for unexperienced users. With time we will decide for one of the other method. 

### installation from conda package 

The installation uses Miniconda Python. A shell script automates installation of miniconda, creation of a virtual environment, installation of score and copying of some auxiliary files to the necessary locations. 
If you have previous versions of miniconda on your system, you are advised to remove them prior to start installation. For example, from a terminal window, type 
```
rm -rf ~/miniconda
```

1) Download the installation script from [this link](https://raw.githubusercontent.com/MemDynLab/score/master/install_scripts/install_score.sh)
and save it in your home directory. Or from a terminal window, type
```
cd
wget https://raw.githubusercontent.com/MemDynLab/score/master/install_scripts/install_score.sh
```

2) Run the installation script. From a terminal window type
```
cd
bash install_score.sh
```
3) open *a new* terminal window, as the new shell will have some needed initialization. To run score type
```
conda activate score
score
```

An example csv sheet is copied in `~/score_example`. You can use that for initial tests.

To upgrade score (when a new version becomes available) type 
```
conda activate score 
conda upgrade -c memdynlab score
```