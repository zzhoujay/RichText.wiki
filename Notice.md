# 注意

* 如果需要手动取消任务，可以手动调用`clear`方法，可以在Activity onDestory方法中调用手动取消任务回收内存
* gif图片播放在API12以下需要手动调用recycler，不然直到应用退出gif图片都会一直刷新
* 目前只能自动通过src的后缀识别是否为gif图，可以通过设置ImageFixCallback对某个特点的图片设置为GIF
，例如：`holder.setImageType(ImageHolder.GIF)`
* 解析Html文本时只支持Html.fromHtml能够解析的标签，自定义标签的支持后续会跟上的
* 在RecyclerView和ListView中使用Gif图目前存在bug,如需使用可以把Gif的autoPlay关闭