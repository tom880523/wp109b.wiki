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
  color: white;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 20px;
}
</style>
</head>
<body>

<h1>My First CSS Example</h1>
<p>This is a paragraph.</p>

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
  color: red;
}
</style>
</head>
<body>

<p id="para1">Hello World!</p>
<p>This paragraph is not affected by the style.</p>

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
  color: red;
}
</style>
</head>
<body>

<h1 class="center">Red and center-aligned heading</h1>
<p class="center">Red and center-aligned paragraph.</p> 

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
