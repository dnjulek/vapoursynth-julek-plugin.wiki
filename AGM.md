## Adaptive Grain Mask.
This is a C++ version of [Adaptivegrain-rs](https://github.com/Irrational-Encoding-Wizardry/adaptivegrain).

Differences from Adaptivegrain-rs:
- No need to use ``std.PlaneStats()``.
- A bit faster in float clips.
- Don't remove the frame props.

### Usage
```python
core.julek.AGM(vnode clip [, float luma_scaling=10.0])
```
### Parameters:

- clip\
    Clip to process.\
    YUV/Gray format and int 8-16 bit depth or float sample type of 32 bit depth is supported
 
- luma_scaling\
    Lower values will make the mask brighter overall.