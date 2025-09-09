# WaterTAP Tutorial Installation Guide

## Getting Started

### 1. Installing Miniconda

Download Miniforge for your system from this [(website)](https://conda-forge.org/download/). The "latest" version is recommended.

<img width="1636" height="890" alt="Miniforge Download" src="https://github.com/user-attachments/assets/1f3e2dd2-137f-42ee-8be4-ada8fbddd3ac" />

Run the downloaded installer to start the guided installation process. When prompted to choose options, it is OK to use the default (i.e. already selected) value(s).
  
<img width="632" height="755" alt="Miniforge Install" src="https://github.com/user-attachments/assets/7150509a-7f2c-4305-a785-09fa86216107" />

### 2. Opening a terminal window

Open a terminal window by searching for and running the "Anaconda Prompt (Miniconda3)" program.

![Screenshot 2024-05-18 045849](https://github.com/watertap-org/watertap/assets/48035537/e7a6e49a-11ac-4045-8661-bb41b770b2d4)

### 3. Create the Conda environment

At the terminal prompt, run the following command to create the Conda environment that will be used for the tutorial:

```sh
conda create --yes --name watertap-arizona -c conda-forge python=3.10 git
```

<img width="1406" height="33" alt="Create Environment" src="https://github.com/user-attachments/assets/fe59fad2-2a65-4599-b55e-84ebd3912c8d" />

### 4. Activating the Conda environment

Run the following command to activate the newly created `watertap-arizona` environment:

```
conda activate watertap-arizona
```

The name of the active environment should be shown at the bottom left before the prompt:

![Activate Environment with Highlight](https://github.com/user-attachments/assets/f8bd6ba2-a4ab-49fe-8c0b-dd28d436df51)

> [!IMPORTANT]
> The environment will need to be reactivated every time you need to open another terminal window.

### 5. Cloning (downloading) the WaterTAP repository locally

Download ("clone") the WaterTAP repository from GitHub by running the following commands:
    
```
git clone https://github.com/watertap-org/watertap
cd watertap
```

<img width="1333" height="230" alt="Clone Repo" src="https://github.com/user-attachments/assets/f7790552-fa7a-4b26-b06d-1b86d69c17bc" />

### 6. Installing the WaterTAP Python package and dependencies

Run the following command to install WaterTAP plus the dependencies needed to run the Jupyter notebook tutorials:

```
pip install --editable ".[notebooks]"
```

### 7. Installing the IDAES solvers

Run the following command to install the IDAES solvers:

```
idaes get-extensions --verbose
```

<img width="1453" height="692" alt="IDAES Solvers" src="https://github.com/user-attachments/assets/2b8130bf-3417-4a61-859d-4e856a473940" />

### 8. Registering the WaterTAP Conda environment with Jupyter

Run the following command to configure Jupyter to recognize the current WaterTAP environment:

```
python -m ipykernel install --user --name watertap-arizona
```

### 9. Setting a password for Jupyter

Run the following command to set a password for the Jupyter server:

```
jupyter server password
```

The password doesn't need to be highly secure, since the Jupyter server runs entirely on your local machine, cannot be accessed from the network, and will only be active for the duration of this tutorial.


### 10. Starting the Jupyter server

Run the following command to start the Jupyter server from the current directory, specifying the introductory tutorial as the starting notebook:
    
```
jupyter lab tutorials\introduction.ipynb
```

<img width="1461" height="690" alt="image" src="https://github.com/user-attachments/assets/2b4a7300-c9f9-492c-afa5-2a552c68af07" />

Depending on your system, a browser window should open up, showing a password prompt. Enter the password chosen in the previous step. After confirming, the Jupyter Lab interface should be shown.

### 11. Selecting the WaterTAP kernel to use to run the notebook

In the "Select Kernel" pop-up menu, select the `watertap-arizona` entry (which corresponds to the registration command in Step 8).

<img width="1910" height="902" alt="image" src="https://github.com/user-attachments/assets/1f78a14e-2c61-46d8-83ea-d642be69387b" />

> [!IMPORTANT]
> You might have to repeat this selection and/or ensure that the `watertap-arizona` kernel is being used when launching (opening) other notebooks.

### 12. Testing the installation

As a way to quickly test if the installation process above was successful, you can run the `introduction.ipynb` notebook automatically (i.e. not interactively). To do so, select `Kernel > Restart Kernel and Run All Cells` from the menu bar.

<img width="1043" height="558" alt="Restart and Run" src="https://github.com/user-attachments/assets/64a2734b-946c-461d-bd2f-f38bade50dae" />

- The notebook should take a few minutes to finish running
- While running, the kernel indicator near the top-right corner will become "busy" (solid gray circle); when finished, it will switch back to the "idle" state (white with gray border)
- If there are no errors, all the cells of the notebooks should be populated with various outputs
- If there are errors, error messages (typically in red color) will be shown instead
- To "reset" the notebook to the initial empty state, select `Kernel > Restart Kernel and Clear All Cells` from the menu bar