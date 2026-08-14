

# imageTools

批量导入/导出主机上的docker images

## 导出镜像

```python
python dockersave.py
```

注：脚本默认仅导出镜像名以 `ufleet` 开头的镜像。如需导出其他镜像，请自行修改 `dockersave.py` 中的正则表达式。

## 导入镜像

```python
python dockerload.py Images.tar.gz
```

## 参考文章

[小工具：批量导入导出主机上的docker镜像](http://www.cnblogs.com/ksir16/p/8865525.html)
