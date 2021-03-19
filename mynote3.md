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
無  tag  ->h p a   <br> 
使用# -> id  <br> 
使用. -> class  <br> 
使用* -> 對於所有節點 <br>
ex:h1.www <br>
必須同時符合 h1 , www才會顯示
## css儲存3地點
1.外部:使用.css文件放入
2.標頭:使用head加入css定義
3.句中:使用style加入css的各種要素
## 背景透明度
使用opacity:x(0->1)來加入 <br>
使用rgb的方式 background:rgb(0,128,0,(0.0->1))
## 背景圖片
需要慎選圖片，使用url加入背景圖片 <br>
background-repeat: repeat-x;僅x重複 <br>
background-repeat: no-repeat;不重複 <br>
background-position: right top;指定圖片右上角 <br>
background-attachment: fixed;圖片位置固定 <br>
background-attachment: scroll;圖片跟隨滑鼠滾輪滾動 <br>

##邊線
border-style:dotted -虛線邊框  <br>
border-style:dashed -虛線邊框  <br>
border-style:solid -實線邊框  <br>
border-style:double -一個雙邊框  <br>
border-style:groove-3D溝槽邊框  <br>
border-style:ridge-3D棱形邊框  <br>
border-style:inset-3D嵌入邊框  <br>
border-style:outset-3D起始邊框  <br>
border-style:none -沒有邊界  <br>
border-style:hidden -隱藏的邊框  <br>
margin,padding可調上下高度與寬度直

## 文字
color:yellow;顏色 <br>
text-align: (center,lift,right);至中,左,右 <br>
text-decoration: (over,under)line(-through);線的位置 <br>
text-transform:給定一個文字的型態 <br>
letter-spacing:x px;文字間距 <br>
line-height: x(可小數點);段落間距 <br>
text-shadow: x px x px x px color;文字的位移，會保留原文字，利用第二文字位移的效果，製造出陰影感，color可換顏色，第三個px設定模糊的強度
## 自體
font-style;字體的形式 <br>
font-weight;段落間距 <br>
font-size:x px;大小指定 <br>
可以全部用一個font 全部寫後面 <br>

## 連結也可調整顏色
hover當手指一上去會變色 <br>
visited點即完成後變色 <br>
active點下去瞬間變色 <br>
a:visited {
  color: white;
}點完變白 <br/>
也可以背景，文字特效等等，適用相同作法
## table 線條
框框的線條，預設兩條線，要改成一條線 <br/>
border-collapse: collapse加入此程式碼
## 網頁配置
static:靜態
relative:照原本的排下來(相對位置)
fixed:固定的
absolute:絕對的
sticky:跟隨滑鼠滑動
div.sticky {
  position: sticky;
  bottom: 2;
  right: 0;
  width: 200px;
}
## overflow
浮在字的上面也可設定框線
## combinators
div ~ p:在div外的所有<p>套用
div + p:在div框框外的第一個<p>套用
div   p:在div中有<p>類型即套用。外面可加，例如:div  p{<h1><p>ddd</p></h1>} <br>
div > p:在div中單獨的<p>類型即套用