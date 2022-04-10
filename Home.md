[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# 基本使用

```
RichText.from(text).into(textView);
```

# 设置数据源类型

### 直接设置

```
// 设置为Html
RichText.fromHtml(text).into(textView);

// 设置为Markdown
RichText.fromMarkdown(text).into(textView);
```

### 使用type方法设置

```
RichText.from(text).type(RichText.TYPE_MARKDOWN).into(textView);
```

# 高级

```
RichText
       .from(text) // 数据源
       .type(RichText.TYPE_MARKDOWN) // 数据格式,不设置默认是Html,使用fromMarkdown的默认是Markdown格式
       .autoFix(true) // 是否自动修复，默认true
       .autoPlay(true) // gif图片是否自动播放
       .showBorder(true) // 是否显示图片边框
       .borderColor(Color.RED) // 图片边框颜色
       .borderSize(10) // 边框尺寸
       .borderRadius(50) // 图片边框圆角弧度
       .scaleType(ImageHolder.ScaleType.FIT_CENTER) // 图片缩放方式
       .size(ImageHolder.MATCH_PARENT, ImageHolder.WRAP_CONTENT) // 图片占位区域的宽高
       .fix(imageFixCallback) // 设置自定义修复图片宽高
       .fixLink(linkFixCallback) // 设置链接自定义回调
       .noImage(true) // 不显示并且不加载图片
       .resetSize(false) // 默认false，是否忽略img标签中的宽高尺寸（只在img标签中存在宽高时才有效），true：忽略标签中的尺寸并触发SIZE_READY回调，false：使用img标签中的宽高尺寸，不触发SIZE_READY回调
       .clickable(true) // 是否可点击，默认只有设置了点击监听才可点击
       .imageClick(onImageClickListener) // 设置图片点击回调
       .imageLongClick(onImageLongClickListener) // 设置图片长按回调
       .urlClick(onURLClickListener) // 设置链接点击回调
       .urlLongClick(onUrlLongClickListener) // 设置链接长按回调
       .placeHolder(placeHolder) // 设置加载中显示的占位图
       .error(errorImage) // 设置加载失败的错误图
       .cache(Cache.ALL) // 缓存类型，默认为Cache.ALL（缓存图片和图片大小信息和文本样式信息）
       .imageGetter(yourImageGetter) // 设置图片加载器，默认为DefaultImageGetter，使用okhttp实现
       .imageDownloader(yourImageDownloader) // 设置DefaultImageGetter的图片下载器
       .bind(tag) // 绑定richText对象到某个object上，方便后面的清理
       .done(callback) // 解析完成回调
       .into(textView); // 设置目标TextView
```

### 释放资源

必要时可调用RichText对象的clear方法释放资源，但很多情况不需要这样做

```
// 加载富文本
RichText.from(text).bind(activity).into(textView);

// activity onDestory时
RichText.clear(activity);
```

在应用退出时调用`RichText.recycle()`

# 其它

### [RichText参数详细介绍](https://github.com/zzhoujay/RichText/wiki/参数介绍)

### [点击事件](https://github.com/zzhoujay/RichText/wiki/点击事件)

### [ImageHolder](https://github.com/zzhoujay/RichText/wiki/ImageHolder)

### [LinkHolder](https://github.com/zzhoujay/RichText/wiki/LinkHolder)

### [图片缩放](https://github.com/zzhoujay/RichText/wiki/ImageScaleType)

### [手动调整图片](https://github.com/zzhoujay/RichText/wiki/手动调整图片)

### [手动调整链接](https://github.com/zzhoujay/RichText/wiki/手动调整链接)

### [自定义图片加载器](https://github.com/zzhoujay/RichText/wiki/自定义图片加载器)

### [注意事项](https://github.com/zzhoujay/RichText/wiki/注意事项)

### [已知问题](https://github.com/zzhoujay/RichText/wiki/已知问题)
