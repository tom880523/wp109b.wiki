* 第二周筆記
## 網頁設計: style

Use color for text colors  <P>
Use background-color for background color <p>
Use font-family for text fonts   <P>
Use font-size for text sizes   8px or 300%<P>
Use text-align for text alignment(對齊)  right or left and center  <P>
```html
<!DOCTYPE html>
<html>
<body>

<h2>HTML Image</h2>
<img src="img_girl.jpg" alt="Girl in a jacket" width="40" height="50">
<p style="color:blue;">An girl <p>
<p style="color:#ff0000;">in a jacket. <p>
</body>
</html>

```
示意圖：
![沒有圖片](https://lh3.googleusercontent.com/48KNgAFKMZfqqdmPovlwA4bsaCtTIFJxTe6GjPLogO62FL36ie7KYUBsrwl4b435IwyPSN53-1sJbiyMBMkhnOw4jifoX0edHnSf8jUs-9bTJtqPBns9ragO61A_YnXJ0G_1UKnTxb4-wwC2yN07HXhZCmc3Ze9qQZgRTqVSqX2uyAMiDOF6plkptaycsqObyuHx-cBwjLypz-euGwP-PhjB3NTssHQAtFdwJfsXyrb8FQVYeV-RgJEgBlo0j0w7l1sa-kOJf6RKdfXZGxSgNDFYnEDl5FHH2-cHPkb2zDenwxvRuZRZxtUX9AcqRw9DvSCcsW8NAxIBRyypN3t7qoK3ThubAVBvZaIQLeknnkQ3yYhaf820DSxJupzDTpW4uckRUrCOV5Bja5TVz4ySh4cR8s3C0mTFcDP5fqNIhqQVkYTDQbn8_aR7iko9UP4dSxKp03ol5ihkcj64HeFUC9sjTrEy_BGlbpY2Wyxnk8ej0Hj0Y-ZjLGmHh8XNOkdt1372dlsLkqc5pbGIqpsKfhw1X8i3mYG1YGd3ipJQ-9zev9lzG95ozVydCqB3nSt1iS7AWdn9wQlknIUBazzOGgkeG2mYo89-p8hucsvHEGW8FXiH75KH3n0PiVqxN4fjufpDym6fGUJIvRwV53yCnoZRrkfMREic-44air1-x8vshpdsLcRNk79qxPZk=w366-h270-no?authuser=0)

## 引號重要性

如需使用中間有空白鍵之斷句，使用""將所述文字包起來，將不會出錯。


##  段落與文字 

使用"pre"將所要保持原樣之文字包起來
使用"p"強制換行,製造出段落感

```html
<!DOCTYPE html>
<html>
<body>

<p>
When you see this page, you had be already in this website
</p>

<pre>
This website
contains    a lot of picture
</pre>

<p>
<a style=color:red;> 如果想了解更多，請點擊連結</a>
<a style=color:#0000ff;>know.com.tw. </a>
</p>

</body>
</html>
```
示意圖：

![沒有圖片](https://lh3.googleusercontent.com/agQgvwrm4qPscsU6eVQINNClwsNLE4El-Gusvyx6nvOzr7_385_1FgZOjkKB1fZQdjflFqLUelL2dx54hGiGJ-FZjTnhURYJlMh65H3TAIrYBzyzfAd4AtTi1jAX3i9oPA_sOJ8F4XWp4CR7xJBhcFHdvM48H3PIgUJx4Ow6Go-3MGbMlPip5W4tOyMRij0tMs6QESLxuGSnRZ3SrcqBTa5tzzZv6JYxGqk8EF5F8IAPHFfQV04P5QLxJLy0BRp35SZ4o7oDPsVZuhfA70Q27LhTrKz5eq8pI34_3vL0mFBHQPHsCZGm5YyI7WeagO8wpxGG_FtC0qrKhTT2ANW38q5Eoa8K8yUFIYR0bUfsOZ9ZIR-VAujRBojLHT3xw4V0LN2K11xelABVEWBNwimVnCbRvEbEJh6sgr90oacmaoUstUInDNgijaBXIE0GqEcpLSLIBxn1GUmnWHSi_OIpfIW6oRV66U0dP6hpaT5EjMqh2GRu_Dj86pGPWEvBAP4sfbsLCFfvHEwOZOWYqeg0RQQJdhN9aW6g34pVXHXABQEtIWFeJJE2sh65UumJjzSDWYIsyiad2NeA3BlJDhv-Bzun3yd-_XFCXG77xUUMbLSeKbEFtYqNaz8y1PbYtdJLhxRj1YtQJgOFY90WA2cDNApyUGGwePVuuZLAuf1UF-ahUG0US7Vb3LZKPhez=w570-h233-no?authuser=0)

## FORMAT  字型設計

<b> - Bold text    <p>
<strong> - Important text   <p>
<i> - Italic text    <p>
<em> - Emphasized text  <p>
<mark> - Marked text  <p>
<small> - Smaller text  <p>
<del> - Deleted text  <p>
<ins> - Inserted text  <p>
<sub> - Subscript text  <p>
<sup> - Superscript text  <p>


## Quotation  段落配置

```html
<!DOCTYPE html>
<html>
<body>

<p>Browsers usually indent blockquote elements.</p>

<blockquote cite="https://www.nqu.edu.tw/cht/index.php?">
這是金門大學
</blockquote>

</body>
</html>
```

示意圖：

![沒有圖片](https://lh3.googleusercontent.com/XWz0NRYFsunjrz3agCst76towU6fiaT_tii4rFoUB5--R54DsaSWGb2JNXbpLL1gFI2Zt_yN_axOkJjPcoje57RTaMiScv5qWnbhh1MW1bKLp2dv_c-l7xfUNiEcNLM2Iwcserluct72OdZX8OVOv1JOaCjz4XK-ZF6PNBT1AxTrLTmc2nv6Vlddy3dq7WnA52L-UqsESZBlizSFdnvRUQthcdSj0y6X8ducmiILeK2-zeKSfAo3G1yiXhorHDs2Gr0WQgariBYUghuOrNOUQsapBQj8O7CfDoDiiDdPcTuFPbEIpVCRkb76Pb_n-WtQ_-VtSGyl5WEgZi9FxIlYFgeH2D7RuD98CKQPlFJvxBsajeACYzIIvTipxuAvR6djHR-va90e0_ZGJw-lSCRE32ApfaKYj6XJvwgYXH6yTgtaYZhrqC4pj2GZYCMXI_nsWnE8ULOo4OEF5HYTSyMLxgBKuqPrTeUW0u_Po9Jg0pA6jYwtjzKSj3eSsrEajMVui7qHwon5fXPX2vMoZJC5BR6uMUYhrZpuy_rf565w-dE-f_XmH3hW3xITRlW0DRfqpbKNVMnKbS9ZoRKEq6D1MMO2mwxr8aDJdGvL4T6obqRa2k5otW__qF2vIeadXgXCxEv1BT7-p_doqK8C9hX7P65C_35PWPGSSmN4T5UeaRuXjuoeOsUL477wJtti=w385-h139-no?authuser=0)

## color 不同顏色色碼

```html

<!DOCTYPE html>
<html>
<body>

<h1 style="background-color:DodgerBlue;">Hello World</h1>
<h1 style="background-color:rgb(255 23 58);">Hello World</h1>
<h1 style="background-color:hsl(88, 52% , 66%);">Hello World</h1>
<p style="background-color:Tomato;">
Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat.
Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.
</p>

</body>
</html>
```
示意圖：

![沒有圖片](https://lh3.googleusercontent.com/KmG_lgGlwFR08ArgA6evV8XMMDKKNaFh14LQT4NjQigfpRYPNSk4PkpmBG70Zp0iwarhliZ592JrdUjPX5lRc9ktT3j-Nkwqlau-jVg_0MmHwS_zoSNOcroqWR1YfppU8n0ijX6CJFW2tp7hOspgE9Tgrw2-u78v09fxgZbap00Doo70uIfj9jKx-PIKe07jZIOCRI_fVitTlsPEOflrQx3FWO8WGoX_3lYi3VqAZ_17NRLSBCEKv6QA-XD1y2GBkV_0ArTmlnV9USKQhTSVDz6kda2F4ggR5g9fWROZCd2grYMhCc3Z5VynhivmDKN8JAs75HAIL-1wK5rtpdKIuggdl7zEyM1SdJXwKbNjreqZQtD78lu-IKs31EDWEM_CKlKoRn3JvA3i0FzaipcMkzve5A0r2tYoKIMdyplKOT-ihSBe3OQV9rohPVVLFicdANt72Ru7ngdUXzIf3z3UlyHYlG1S4Z_RsFMLWMiS-gbQXclp2h_ZGUVW0fgPkBw6ERo6-sOxZKxa3Y7vTbnFk4Q6gGe30gvpIXCWHo0CYMAvQkk1jdrl43IB6-PnhAdJWvGS5JgNMjxINxc_e8aisuroKRlb0nTjCndngJdlSl_JjoXowiUD5-Q7huo8Zmlr2Jfx4FYfme-dlcXMxwJIgRKCXh9pR_IyqWVz4LiXq0ZT6QBPOMGbrBXOjc7r=w531-h372-no?authuser=0)


## css 對於所有相同目標使用

```html
<!DOCTYPE html>
<html>
<head>
<style>
h1 {
  color: red;
  font-family: verdana;
  font-size: 200%;

}
p  {
  color: rgb(20 220 66);
  font-family: courier;
  font-size: 120%;
}
</style>
</head>
<body>

<h1>h1字體與顏色</h1>
<p>p字體與顏色</p>

</body>
</html>
```


示意圖：

![沒有圖片](https://lh3.googleusercontent.com/cVM2iRNUinO8_LArCUDMplvLsDn-99pS2ljkDBrfYrYnB5LzT2tHonp0sN2SYiGD84tBRpRC7tUIMW_kO8kZIwZizljCdY27_Zas-CTXdSQ1UL4xInPFgtKqUoI5Q9gLrwFlKBvC7iO6yqD9kZ69oWxv7BMS_aTOWPKgQHzn_wImYVvWBONo_sE5cAJ3503ebURRWJMacI4xvrtB7ZKW5Iyjgp3E0gDrdY00bSJN8Rx9_DvWdrzV1K7sQL_0CutxbuS73IRUqCOB1crhTcri9EdxwAn0j7wajyz-O21vt5bP7Pz0db_iU9IDiVy-SoIcAziTrD3t6YWdkdq5LaCYei9L8taUp_qUh02Ye-i9lz69zMvLPFDIE0bmB5pIq_1Y75UzDJkkVo7waQwhJafA8X-4O6ZCtP6NhXUXNeOYpvtm1dCtlfV8xV2LmuaO9ZBWMz1mN1L047lHLhBHbIZHVMoOhfM7wM40![沒有圖片](https://lh3.googleusercontent.com/1PATpK0V2DVSU7XPBFKKZY64oWvTDheuJcEpV7fGwAV-1j7GnG_m6vm3MimFOOxdE8MnO1j1QWFUFahyLaLoNLnogRC4TyudWCTkNOmPK-GNHUnS-lIJvDHfbdFLS0amQEX3hBbOimMKXu8819zoBitrU74x0Rv-3F65G2pLDAPwCpXO8yYT5RO-EnlnRH-oanYfM5DYBejXdJZ6VkqbFPGJbEHiSOCJyPZzn2fElLrWkij6vlwQIDI5gguQxEo0X2kAi8J6MabMSr26pjj-4H1cu3wICZi0kVDe_AMlibUcnosxTrTameY5njdVHqMyNtLgvee-qHV5P1wUfGpYMuCz-5opZBHsuGxtj2RfJwHFnQME4at1mOvnTTiBTTaeVjWExhO2uBEhYZ287kJYSWbdTrE25hwC53q5mtrv1NYVcAeqP3zZWa3K-BAM2dP4-_gpWd0_jEwra7qNB0iDZhpVF7DCxjplJtTa2a666tu01JWIhPuseYKePcS1WcSH-yaqVU5MjqFk1zGIGRgWz6uyHSH2XAoSdcenOVAe24vIr0o27d-_d_0yJ1aZd6kCzYTQxnzIJadUzXw5PXmSWyDzrqHoqhfJbOGqKvAqv-nLuZtQibjzDn1MHO-HxxtXiz9uxP87V9D3Oc34iFj_ucyt3HqBh6qhTCt9IcFPCKapFGIR3ZzVFj8S1D1l=w530-h484-no?authuser=0)a5mG7ep9XI5besPAPMIsIdM56HUgDY1o3gWIexzI6VpxakyMzov4RZvanJkx48ozGP8i2zwQ3UrRqzY9eGXiLwxz5enqbA5bfrqPq3ORyyr7gsRq4DXc6GFhfduqSlCKF_BonBstYScOhETQhYcni2mtxj2Gtas7GMuaghrYq9IGEEjQmSoz1lmxd6CKaCd5H7Xo1DjSRWPIunl35ZJkoJiDVtNZ=w362-h194-no?authuser=0)

border是最外圈的，padding是中間的框框，margin是最內圈。

```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  border: 2px solid powderblue;
  padding: 40px;
  margin: 50px;
}
</style>
</head>
<body>

<h1>This is a heading</h1>

<p>This is a paragraph.</p>
<p>This is a paragraph.</p>
<p>This is a paragraph.</p>

</body>
</html>
```

示意圖：

![沒有圖片](https://lh3.googleusercontent.com/B2pCFpksTBAeuWPoo1-h0NTwr3WrATPLzVoiWP4RgnXPxpVPZXHRGikm3Vy8cWNjdcaW8sCEg040YjAap_GdxSiJBt2OOOaWf349Xuq7fCBBtqCqLaR1Re8ML3X6lK-i4fXWWgoRkMzumxlwrS67JHrQb24OPb1Cyi4Ct7Xm_YrK9NRNnp7nxdVxnHfpb9_RVnmhFQm1250hXaBS0CZiObYOwON2YB68T3E37_1oWG3RiMqYHZc_aNWVSmRLJeU44iPjYEFLO7LLwlPV3pb4HpG29YvdE-jmddPkvOoXDhLoe5Yr_Dby1L5Cqz5QAi0lS1JxjMsZ1J2DC9vzIqiUu9GsMestlQNG7ahV7wN55VZqwqZxw2geivVow4S8LWqFcuUhZeEeYoW16Q-KT_slcHbWXrrltfjc11Lsl4EEdohitm2TkttzhXqgttvNs7joO_htcHJl70BcFZfZM33f71VY-7cHiFolPuYudvl3rPt8OWNTgoktMYch_VCWarOPEwjMn9oPHqyLXLY7HowxN2Phfh96lGmj8lW8-fqC-inDz1NrP0kvBcsic4q2jxha6AmB8I3v785_FKDfkS9wHkwzPUFmqmKe93Z8gaObhljddtExG-wFHpHya75nVmn4C2wieXW-49oHyo-y0MP7PpVzKjivfPa8g58QDN6lUMqVWMJ7--JiQNUtYRU8=w504-h663-no?authuser=0)



## html使用符號

<a href="https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/533294/">連結點此 </a>


## 圖片超連結

```html
<!DOCTYPE html>
<html>
<body>

<h2>HTML Image</h2>
<a href="https://www.nintendo.tw/switch/new_super_mario_bros_u_deluxe/pc/action/?nt_redirect_referrer=https%3A%2F%2Fwww.google.com%2F&rd">
<img src="https://www.nintendo.tw/switch/new_super_mario_bros_u_deluxe/files/img/main/chara_mario.png" alt="no" width=300px height=300px></a>

</body>
</html>
``` 

示意圖：

![沒有圖片](https://lh3.googleusercontent.com/ZYBV4aMcMgRBOrUBCDxeg6zHpEWZMUlh_ttp7fR5Kgteeaoa3aErZ9bwIFGaUV3T1b5_uyPaB4TI21fe7HlzqWP97UMeUf6w2W9aUk1B2PQavgGr1IYUt6fEOs7KAgeLurPLB85d1devDLnqT3brr86U9rJxt5dgoHylLL3RwPsvLVHqH1gTDkHKJSeNxgdpcBIyICH7ySopl3oKfSnw0AdtiEo5o-t3sBh9lDPtQA3Y76rVBAjnvngCxGNCKwUx5-2aIT977JVG9nqlpIO1fBdJidxX8oYmKpWShmIfvI0feqd9v4oDt_4IUkbFdYvU7wQp3sXXyr0Pk-4jX79dE_GB6HHVOiBC-3qxtGRS5sDi5oRvbwLzbOINMBLv4JPL3Fl_0gLl1xNbCtd9tpT7gNsyBhhsRgJSyoE3hjtS6kDLAQhKL5pz-fnSNiDo5ltnONdcLs2XGp9ke0jQ1PQqnEpHba2xIOUlNLzQcxKRP25OV9RfZOEqqFaR11QKxCV77J7ftzzCUeWyCyY5ADdZ1tV_ZLODSMD6RrDaAvzrgcPqKQ_-Z5iGoqR1i0L5FjzXgnELMw83gAdhsJ75sTWRu7AQZQ_KKCwcqHgQH_PfCgs_BeSWT6Qakq-1krrTxvK-cDuOKYBFp_7oDKScGMsa9IG7qS5V2UdTHD93ZeFWa2tOPSfAFFXyqsSjP_-R=w467-h504-no?authuser=0)

指定位置
```html
<!DOCTYPE html>
<html>
<body>

<h2>Image Maps</h2>
<p>Click on the computer, the phone, or the cup of coffee to go to a new page and read more about the topic:</p>
<img src="workplace.jpg" alt="Workplace" usemap="#workmap" width="400" height="379">

<map name="workmap">
  <area shape="rect" coords="34,44,270,350" alt="Computer" href="computer.htm">
  <area shape="rect" coords="290,172,333,250" alt="Phone" href="phone.htm">
 <area shape="circle" coords="337,300,44" alt="Cup of coffee" href="coffee.htm">
</map>
</map>

</body>
</html>
```

選擇方形或圓形，設定座標(方形需兩個點左下右上)(圓形需一個點和半徑)可以指定點到哪會有連結


## 標籤和選單
```html
<!DOCTYPE html>
<html>
<body>

<h2>定義視窗</h2>
<p><strong>請選擇</strong> 勾選(複選):</p>

<form action="/action_page.php">
  <input type="checkbox" id="status1" name="status1" value="studnet">
  <label for="vehicle1"> 我是學生</label><br>
  <input type="checkbox" id="status2" name="status2" value="working">
  <label for="vehicle2"> 我有工作</label><br>
  <input type="checkbox" id="status3" name="status3" value="retire">
  <label for="vehicle3"> 我已退休</label><br><br>
  <input type="submit" value="提交">
</form> 

</body>
</html>

```
示意圖：

![沒有圖片](https://lh3.googleusercontent.com/09HlEQMOXemzD3GsmVKiQZAy1XBUe8GLw_bNwoxNJLyMxbvGdpcASOWOWndjQDbpKXp1wtUADFXJz4GVYMiMV0YrwoY4k-1rmgbi_sVc7GkWHoebuG9oJbarDJDjVlomJhCQP_4KoESbvOwtKf3iMtmwgaltV90ZWfHD8MB1h0mGYxO2A2vf9tStovkGHrcQjubvWgd5WPC3UBKLHIl8j3keNYiiIDU53-jIhHVEid5zy0dIVfhbD4We7daQZekDk5vSQQ-eDWPu_dyC1b5NAOg10I33JH34M1SFbMGQ7Iruwj1i6lNKn7jPxIz8MMqGSPPTNEZfM3QSRZeYHVIWIDsQDOw2H14JajbcOGtjI6GoZ5PyT5j0YzfT8-zzTDH5A0h6RW5r2_0S8ACLUDZbax-f4ixolpMkrEd-Q_4F5zLeEbeZJsfjuuuewFoQiCtPsRfUuUoIPSSgreW2FjCNzJtKsNazebbRw0FPyZ2iqe6jKXTGknIhDSmQoDMBdVcMHSCyZzbc7Ni3fRLduFpbLqpa4fjLYwhrhQTNqI2Mwe6o03JuB5P37BhfoSsjlaDay5loA8EqAR62DcHHThEalEtGDPGGCX9uq7R0yfblIWZUN6EqeAKyckIZRpb6U10s7RSYKLG-XCOGYxdmazcjAOZn-4iVKtW94Alki_uC52hEtA9nNmZFcmmxp0hv=w332-h317-no?authuser=0)

點選提交(勾選1和2)

![沒有圖片](https://lh3.googleusercontent.com/1PATpK0V2DVSU7XPBFKKZY64oWvTDheuJcEpV7fGwAV-1j7GnG_m6vm3MimFOOxdE8MnO1j1QWFUFahyLaLoNLnogRC4TyudWCTkNOmPK-GNHUnS-lIJvDHfbdFLS0amQEX3hBbOimMKXu8819zoBitrU74x0Rv-3F65G2pLDAPwCpXO8yYT5RO-EnlnRH-oanYfM5DYBejXdJZ6VkqbFPGJbEHiSOCJyPZzn2fElLrWkij6vlwQIDI5gguQxEo0X2kAi8J6MabMSr26pjj-4H1cu3wICZi0kVDe_AMlibUcnosxTrTameY5njdVHqMyNtLgvee-qHV5P1wUfGpYMuCz-5opZBHsuGxtj2RfJwHFnQME4at1mOvnTTiBTTaeVjWExhO2uBEhYZ287kJYSWbdTrE25hwC53q5mtrv1NYVcAeqP3zZWa3K-BAM2dP4-_gpWd0_jEwra7qNB0iDZhpVF7DCxjplJtTa2a666tu01JWIhPuseYKePcS1WcSH-yaqVU5MjqFk1zGIGRgWz6uyHSH2XAoSdcenOVAe24vIr0o27d-_d_0yJ1aZd6kCzYTQxnzIJadUzXw5PXmSWyDzrqHoqhfJbOGqKvAqv-nLuZtQibjzDn1MHO-HxxtXiz9uxP87V9D3Oc34iFj_ucyt3HqBh6qhTCt9IcFPCKapFGIR3ZzVFj8S1D1l=w530-h484-no?authuser=0)
