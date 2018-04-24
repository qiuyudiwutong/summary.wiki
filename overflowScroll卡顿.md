场景：<br/>
  js动态添加li列表，在安卓及ipad场景卡顿。<br/>
  环境：支付宝<br/>

问题表现：<br/>
  1. ipad 屏幕旋转后 列表及其卡顿 <br/>
  2. 安卓机 打开列表即表现卡顿<br/>

解决办法： <br/>
  针对1： 添加属性 -webkit-overflow-scrolling : touch;<br/>
  针对2： 在滚动窗添加 transform:translate3d(0,0,0)； 开启GPU渲染加速 <br/>

参考网址：http://blog.bingo929.com/transform-translate3d-translatez-transition-gpu-hardware-acceleration.html
