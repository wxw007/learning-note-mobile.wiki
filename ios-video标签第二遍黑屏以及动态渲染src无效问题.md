ios下如果视频是有隐藏显示这种效果控制的，在第一次视频播放完隐藏，再点开视频播放就会黑屏。
解决：用动态赋值刷新src可以播放。缺点，无法暂停后继续播放原先视频。

ios给video的src赋值失效问题：
解决：
``` var videoSrc = data.videoUrl;//新的视频播放地址
 document.getElementById("videoid").src=videoSrc ;
 document.getElementById("videoid").play();```
