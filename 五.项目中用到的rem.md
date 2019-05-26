    (function (documents, windows) {
       var domElement= documents.documentElement,
      resizeEvt = 'orientationchange' in window ? 'orientationchange' : 'resize',
      setRem= function () {
        var clientWidth = domElement.clientWidth;
        if (!clientWidth) return;
        if (clientWidth >= 750) {
          domElement.style.fontSize = '100px';
        } else {
          domElement.style.fontSize = 100 * (clientWidth / 750) + 'px';
        }
      };
      if (!documents.addEventListener) return;
      setRem();
      windows.addEventListener(resizeEvt, setRem, false);
      documents.addEventListener('DOMContentLoaded', setRem, false);})
     (document, window);


1. 至于文字，我们通常不用rem，因为由于不同的rem计算方式会产生很多奇怪的大小，使得文字出现糊掉或者模糊的情况，通常我们使用媒体查询事先设置好body的字体大小，这样来确保文字的正常显示。

可以参考
https://www.cnblogs.com/lonelybonze/
