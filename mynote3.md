* 第三周筆記
## 運用各式各樣邏輯閘，建構電腦

## css排版語言
美感也很重要

```html
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: lightblue;
}

h1 {
  color: blue;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 30px;
}
</style>
</head>
<body>

<h1>hello</h1>
<p>ya</p>

</body>
</html>

```
body > 主視窗   
統一設計x 對所有x下指令  
```html
<!DOCTYPE html>
<html>
<head>
<style>
#para1 {
  text-align: center;
  color: yellow;
}
</style>
</head>
<body>

<p id="para1">good</p>
<p>no!</p>

</body>
</html>
```
用#鎖定，後用id來使用，如上程式碼

```html
<!DOCTYPE html>
<html>
<head>
<style>
.center {
  text-align: center;
  color: blue;
}
</style>
</head>
<body>

<h1 class="center">blue and center-aligned heading</h1>
<p class="center">blue and center-aligned paragraph.</p> 

</body>
</html>
```
用.鎖定，用class來啟用
class可以套在多個，id盡量套一個，套兩次會誤用id

## 老師的小統整
無  tag  ->h p a   <br/> 
使用# -> id  <br/> 
使用. -> class  <br/> 
使用* -> 對於所有節點 <br/>
ex:h1.www <br/>
必須同時符合 h1 , www才會顯示
## css儲存3地點
1.外部:使用.css文件放入
2.標頭:使用head加入css定義
3.句中:使用style加入css的各種要素
## 背景透明度
使用opacity:x(0.0~1)來加入 <br/>
使用rgb的方式 background:rgb(0,128,0,(0.0~1))
## 背景圖片
需要慎選圖片，使用url加入背景圖片 <br/>
background-repeat: repeat-x;僅x重複 <br/>
background-repeat: no-repeat;不重複 <br/>
background-position: right top;指定圖片右上角 <br/>
background-attachment: fixed;圖片位置固定 <br/>
background-attachment: scroll;圖片跟隨滑鼠滾輪滾動 <br/>