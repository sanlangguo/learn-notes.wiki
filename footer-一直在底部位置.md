# 方式一
    <!doctype html>
    <html>
      <head>
        <meta charset="utf-8">
        <title>让footer固定在页面底部</title>
        <style>
          html,body,div,p {
            padding: 0;
            margin: 0;
          }
          html {
            height: 100%;
          }
          body {
            position: relative;
            min-height: 100%;
          }
          .foot {
            position: absolute;
            bottom: 0;
            width: 100%;
            line-height: 150px;
            text-align: center;
            color: #fff;
            font-size: 48px;
            background: #222;
          }
    </style>
    </head>
      <body>
         <div class="box">
           <h3>CSS-Sticky-Footer</h3>
        </div>
        <div class="foot">这是底部</div>
     </body>
    </html>
# 方式二

    <style>
      .Site {
         display: flex;
         min-height: 100vh;
         flex-direction: column;
       }
      .Site-content {
       flex: 1;
      }
    </style>
    <body class="Site">
      <header>…</header>
      <main class="Site-content">…</main>
      <footer>…</footer>
    </body>
    
  