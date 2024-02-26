First: create **a new conda environment**.
```
conda create --name langchain01 python=3.9.18
conda activate langchain01
```

After having activated it, execute the following commands:
```
pip install jupyterlab
pip install langchain -U
pip install langchainhub
pip install pandas
pip install numpy
pip install tqdm
pip install oracledb-2.0.0.dev20231121-cp39-cp39-macosx_10_9_universal2.whl
pip install oci -U
conda install -c conda-forge ipywidgets
pip install gradio
```