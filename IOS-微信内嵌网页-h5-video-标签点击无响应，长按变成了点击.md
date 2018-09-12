
2018年06月15日 15:54:35 阅读数：157 标签： 微信h5 video ios微信坑  更多
个人分类： JS
<video  webkit-playsinline playsinline src="/b8f56f03-45be-4150-aed4-151065c5cb3b.mp4" poster="/img/video.png"></video>';
webkit-playsinline  playsinline 两个属性一定要加，才可以有点击事件
但是添加后变成了内嵌播放，需求是全屏播放，就是交给默认播放器去播放。

这时候只需要 <video></video> 内容加载完成，添加到html 完成后，再利用js 异常video的

webkit-playsinline  playsinline 
两个属性后，就可以响应点击事件，而且可以全屏。这个问题在ios10 上不存在，只是在ios11上