# vue 中的行内样式
      <div id="birthday-party" :style="{ height: height + 'px' ,backgroundImage: 'url(' + bgImage + ')' }"></div>
      
      data(){
         height: 22,
         bgImage: 'http://wechat-static.shapejoy.com/image/png/birthday-party-bg.png'
      }
