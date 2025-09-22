# 前言

这是`kanadeblisst00`大佬开发的一个项目，但是只有0.0.3版本的。我是从PYPI上下载的。

当微信更新到`4.1.0.34`等版本，`wechat-ocr0.0.3`版本就不适用了。

新版本的微信路径下有`mmmojo_64.dll`，但是没有`mmmojo.dll`。因此需要修改源码。

# 安装

```bash
git clone https://github.com/Knighthood2001/wechat_ocr_pkg.git
cd wechat_ocr_pkg
pip install dist/wechat_ocr-0.0.4.tar.gz
```



# 使用

测试案例在tests/case.py[测试代码](tests/case.py)中。记得修改里面的wechat_ocr_dir，wechat_dir以及要识别的图片地址。


# 修改内容

我主要修改了src\wechat_ocr\xplugin_manager.py文件。


```python
    def __init__(self, wechat_path) -> None:
        def find_mmmojo_dll():
            for dll_name in ["mmmojo_64.dll", "mmmojo.dll"]:
                mmmojo_dll_path = os.path.join(wechat_path, dll_name)
                if os.path.exists(mmmojo_dll_path):
                    return mmmojo_dll_path
            return None
        mmmojo_dllpath = find_mmmojo_dll()
        if not mmmojo_dllpath:
            raise Exception("给定的微信路径不存在mmmojo_64.dll或者mmmojo.dll")
        self._dll = MmmojoDll(mmmojo_dllpath)
        self.m_cb_usrdata = self
        # 增加callback的引用计数，防止被垃圾回收机制处理
        self._callbacks_refer = {}
```

# 自己修改

当然，我目前没有经过多个设备的测试，如果你自己电脑上出现问题，可以自行修改源码。

然后进行构建

```shell
pip install build
```

执行构建，会在dist中生成*.tar.gz和*.whl文件

```shell
python -m build
```