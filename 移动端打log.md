方法一：
<ul id="content"></ul>
function log(msg) {
      var logPanel = document.getElementById('content');
      var logItem = document.createElement('li');
      var text = document.createTextNode(msg);
      logItem.appendChild(text);
      logPanel.appendChild(logItem);
    }
方法二：
vconsole调试：
https://blog.csdn.net/m0_37036014/article/details/80113635
<script src='vconsole.js'></script>
vconsole
