# 图片缩放方式

图片缩放方式和ImageView的ScaleType类似

包含以下方式：

* NONE
* CENTER
* CENTER_CROP
* CENTER_INSIDE
* FIT_CENTER
* FIT_START
* FIT_END
* FIT_XY
* FIT_AUTO

其中除了`NONE`和`FIT_AUTO`其他行为的和ImageView的ScaleType一致

NONE : 不缩放图片，图片靠左上角显示
FIT_AUTO : 根据图片宽高比例调整边框尺寸比例并充满边框


### 注意

其中的边框类似于ImageView，其宽高相当于ImageView的宽高，图片的宽高只是加载到内存中的尺寸信息（和实际显示的大小并没有绝对的关系，图片显示的大小由边框尺寸和ScaleType共同决定）
