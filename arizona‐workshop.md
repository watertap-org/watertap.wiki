# WaterTAP at University of Arizona

## Getting Started

1. Install Miniconda for your system from this website [(link)](https://docs.anaconda.com/free/miniconda/miniconda-install/). The installer will guide you through the options. If prompted, use the default options.
  TODO: add screenshot
2. Open a terminal window using "Anaconda Prompt"
3. Create the Conda environment that will be used for the tutorial:
    ```sh
    conda create --yes --name watertap-arizona -c conda-forge python=3.10 git
    ```
4. Activate the `watertap-arizona` environment: `conda activate watertap-arizona`. This command will need to be run every time you open another window. The name of the active environment should be shown at the bottom right before the prompt. TODO: add screenshot showing `(watertap-arizona)`
5. Download ("clone") the WaterTAP repository from GitHub by running the following commands:
    ```
    git clone https://github.com/watertap-org/watertap
    cd watertap
    ```
6. Install WaterTAP plus the dependencies needed to run the Jupyter notebook tutorials (TODO: check if this set of dependencies is enough for all the tutorials we want to show/run):
    ```
    pip install --editable ".[notebooks]"
    ```
7. Install the IDAES solvers:
    ```
    idaes get-extensions --verbose
    ```
8. Run the following command to configure Jupyter to recognize the current WaterTAP environment (TODO: check if this conflicts in any way with the kernelspec embedded in the `.ipynb` files:
    ```
    python -m ipykernel install --user --name watertap-arizona
    ```
9. Run the following command to set a password for the Jupyter server: `jupyter server password`. The password doesn't need to be highly secure, since the Jupyter server run entirely on your local machine, cannot be accessed from the network, and will only be active for the duration of this tutorial (TODO: decide if we want/need to keep this last bit with the security "disclaimer". Jupyter now makes it harder to run without a password so I've found that setting a password is pragmatically the simplest way to avoid headaches)
10. Start the Jupyter server from the current directory, specifying the starting notebook (TODO: verify or replace the name of the notebook to open when starting):
    ```
    jupyter lab tutorials/introduction.ipynb
    ```
  