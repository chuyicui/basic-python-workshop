# basic-python-training

## `Topic 0. Setting up Anaconda environment and managing packages`

### 1. Download and install anaconda (https://docs.anaconda.com/anaconda/install/index.html)

#### Why install Anaconda?

Instead of installing Python by itself, we are going to install Anaconda Navigator. Anaconda Navigator is a desktop graphical user interface (GUI) that allows users to launch applications and manage packages, environments and channels without using tons of command-line commands. Also, Anaconda Navigator comes with commonly used packages including SciPy, NumPy, Pandas, and Matplotlib, etc. 

Go to page Anaconda distribution: https://www.anaconda.com/distribution/ 

Choose your operation platform and download `Python 3`

<img width="600" alt="image" src="https://user-images.githubusercontent.com/38301063/211473747-816853a0-5ce6-4496-b4fc-907c0a50164b.png">

Make sure the directory here does not contain space

<img width="400" alt="image" src="https://user-images.githubusercontent.com/38301063/211473891-fe89d1b4-ec50-46ec-80d0-6e9c81c20d80.png">

<img width="400" alt="image" src="https://user-images.githubusercontent.com/38301063/211473932-598238de-4fe4-4bfa-9c01-47dc453c6a9d.png">

By default, Anaconda comes with the `-base` environment with hundreds of pre-installed packages.

<img width="900" alt="Screenshot 2023-01-17 at 2 49 07 PM" src="https://user-images.githubusercontent.com/38301063/213029812-a88cc6f6-0891-4c1b-8a78-fb2fd3e51804.png">


### 2. IDEs and their pro and cons in programming

An IDE (Integrated Development Environment) is a software suite that consolidates basic tools required to write and test programs. As the name implies, IDEs usually integrate several tools including:

- An editor designed to handle code (with, for example, syntax highlighting and auto-completion)
- Code execution, and debugging tools
- Console for displaying numerical results and figures
- more

Lauch Anaconda you will see multiple IDEs. There are more general or specific IDEs, for different languages. For this training, we will be focusing on two IDEs:

<img width="800" alt="image" src="https://user-images.githubusercontent.com/38301063/211473988-d9f126b5-22b8-40ff-abdc-1c072eacb5dd.png">

a.	Jupyter Notebooks
 
The Jupyter Notebook is an IDE that allows you to create and share documents that contain live code (similar to Matlab live script). We are going to develop our initial data analysis and regulotory tasks in Jupyter Notebooks. It is designed for checking results and visualizing data while executing code section by section. It is also great for document your codes in rich text. For further information, refer to https://jupyterlab.readthedocs.io/en/stable/


<img width="800" alt="image" src="https://user-images.githubusercontent.com/38301063/211474338-96221675-11a8-4a9f-946c-256bcdb2a81e.png">

b.	Spyder
Spyder is an IDE that’s optimized for data science workflows. This IDE we are going to cover in a later workshop. It is a great place to develop longer programs and modules, to review source codes in other people's packages, and to debug. For further information, refer to https://realpython.com/python-ides-code-editors-guide/

<img width="800" alt="image" src="https://user-images.githubusercontent.com/38301063/211474040-89caa3f2-8c29-4e3f-b8b7-50adf487db94.png">


### 3. Managing packages in Anaconda directory

1) use Anaconda GUI

Search packages and click Apply

<img width="900" alt="Screenshot 2023-01-17 at 2 50 48 PM" src="https://user-images.githubusercontent.com/38301063/213029467-140d54b6-18d4-4fb8-8870-4f026be495eb.png">


2) use `conda install` in terminal (mac) or anaconda prompt (win)

Apart from widely used packages that came with Anaconda, we often need to install other packages for specific use. Well developed packages would have prepared all different ways for installation, including `anaconda install`. 

3) use `pip install` (not recommended)

Some other packages may only support `pip install` in termimals. 

pip is the standard package manager for python, it can install packages inside and outside of Anaconda. So make sure you are using the pip with anaconda. Check and find out by `which -a pip`. Further info refer to https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-pkgs.html#installing-non-conda-packages 

<img width="500" alt="Screenshot 2023-01-12 at 6 16 54 PM" src="https://user-images.githubusercontent.com/38301063/212221725-a777a2a0-da5a-4a8d-af20-033ec83ddb18.png">


Now we are going to install packages in the following list:

- `FOOOF` https://pypi.org/project/fooof/
- `neo` https://neo.readthedocs.io/en/stable/install.html
- `emoji` https://pypi.org/project/emoji/
- `h5py` https://anaconda.org/anaconda/h5py



