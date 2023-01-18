This is a port of the [OpenCV ColorMap](https://docs.opencv.org/5.x/d3/d50/group__imgproc__colormap.html).\
By default [Google's Turbo](https://ai.googleblog.com/2019/08/turbo-improved-rainbow-colormap-for.html) is used.

### Usage
```python
core.julek.ColorMap(vnode clip [, int type=20])
```
### Parameters:

- clip\
    Clip to process.\
    Only Gray8 format is supported.
 
- type\
    Color map type, 22 types are available, can be found in the image below, or in OpenCV doc.



<details>
  <summary>ColormapTypes image</summary>
  
![ColormapTypes](https://i.imgur.com/rsJyjAt.png)
  
</details>
