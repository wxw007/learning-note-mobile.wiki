### 获取scrollTop
var scrollTop = window.pageYOffset|| document.documentElement.scrollTop || document.body.scrollTop;

1. 若为容器(div等)，需要在容器上加上 overflow:auto才能滚动
2. 若要滚动整个文档,用 $(window).scrollTop();

***
以上效果只在谷歌浏览器有效，在其他浏览器，移动端均无效，作废。

正确做法： 1.别把body作为滚动容器，用div.wrap包裹作为滚动容器。（特别注意）
          2.容器设置overflow:auto
          3.var scrollTop = $(".wrap").scrollTop();//获取滚动的高度





