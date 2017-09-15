Welcome to the yuany.gihub.io wiki!

## anaconda:
搜索包,使用`conda search name`

`conda search python=3.5.0`

`conda search rasterio`

安装包使用 `conda install name`

`conda install python=3.5.0`

`conda install -c conda-forge python3`

卸载包：

`conda uninstall name`

windows系统tensorflow只支持windows 64

使用pyinstaller 编译 windows exe:

ImportError: cannot import name 'is module satisfies'是因为包中没有is module satisfies 模块。

将其hook-botocore.py 中

`from PyInstaller.compat import is_py2, is_module_satisfie`s 

替换为

`from PyInstaller.utils.hooks import is_py2,is_module_satisfies`

