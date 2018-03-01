## website structure of mydata.network


[diagram on coggle.it](https://coggle.it/diagram/WnP8_kqE7gAB-xCO/t/mydata-network-%E5%AE%A3%E8%A8%80%E4%B8%AD%E6%96%87) 

![](https://i.imgur.com/xjm9PNZ.png)


#### 說明
(1), (2) 網站上可放的資料

(3) 建議可以關心留意的個資問題，或可先準備整理一些台灣現況的基礎資料，涉及的官方單位或企業，可能遇上的問題
有無合適的人選,可以分工負責各議題的推進?
 - 網路使用記錄
 - 財務資料
 - 健康資料 

(4) 想像中長期全方位的工作推動與合作（監督）對象


###
CMS: jekyll on netlfity

Nameserver: cloudflare, netlify or ....

### 
[demo site:](https://mydata-cms.netlify.com/): https://mydata-cms.netlify.com/

repo: https://github.com/twngo/mydata-cms

#### 待處理問題:
1. jekyll 版面調整(依貼文或文章性質分類 /_layouts/)
 - header.html 右側 menu 調整成可下拉式選單(jQuery)
   - 關注議題(三個子選單: 網路,財務,健康)
     - layouts/list.html ??
   - 資源工具(二個子選單)
     - layouts/form.html ??
   - 本站介紹(三個子選單) 
     - layouts/page.html

2. netlify CMS 設定: 方便多人管理者直接在網站後台進行發文或修改
 - 目前已弄好了 netlify CMS 後台,但還需針對不同文章類別性質增加集件(collection / layout)設定, 文章出現的顯示連結等等
 - 測試多人/權限管理編文(教學文稍後提供)

3. 中英雙語版
 -  最後再來弄這個
4. 請大家再對樣式或內容要放什麼給予意見

