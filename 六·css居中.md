# 水平居中元素：通用方法，元素的宽高未知
     .parent {
       position: relative;
     }
    .child {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
     }