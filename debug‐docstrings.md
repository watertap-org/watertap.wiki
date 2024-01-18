# How to debug docstrings

For the sake of example, let's assume that we're getting errors or warnings from a Sphinx build about the docstring of the class `watertap.property_models.cryst_prop_pack.NaClParameterBlock`.

## Display docstring after processing by Pyomo/IDAES

```sh
python -c "from watertap.property_models.cryst_prop_pack import NaClParameterBlock as obj; print(obj.__doc__)"
```

## Verify that docstring is valid ReStructuredText

There are tools such as [rstcheck](https://github.com/rstcheck/rstcheck) that can check whether a given string is valid ReStructuredText format.

> [!Warning]
> At the time of writing (2024-01-18), `rstcheck` is **incompatible** with WaterTAP because of its dependency on `pydantic>=2`. Installing `rstcheck` in the same environment where WaterTAP is installed will likely **make that environment unusable**. Until this incompatibility is addressed, it is recommended to create a separate environment for `rstcheck` and use the full executable path.

```sh
conda create -n rstcheck-env python=3.11
conda activate rstcheck-env
pip install "rstcheck[sphinx]"
# use this command to get the full path to the rstcheck executable, e.g. /opt/conda/envs/rstcheck-env/bin/rstcheck
python -c "from shutil import which; print(which('rstcheck'))"
conda activate watertap-dev
python -c "from watertap.property_models.cryst_prop_pack import NaClParameterBlock as obj; print(obj.__doc__)" | /opt/conda/envs/rstcheck-env/bin/rstcheck -
```

```