### 获取scrollTop
var scrollTop = window.pageYOffset|| document.documentElement.scrollTop || document.body.scrollTop;

1. 若为容器(div等)，需要在容器上加上 overflow:auto才能滚动
2. 若要滚动整个文档,用 $(window).scrollTop();

***


