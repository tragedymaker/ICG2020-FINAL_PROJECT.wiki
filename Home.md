# Final Project - Monsters & Crops  
## Game Link
http://homepage.ntu.edu.tw/~r07522113/?fbclid=IwAR1gVbwC0xzijF2YqasWHtGpCSLTP2kXkb6kTKlnkTKpZH_lOEN5SJ8--K8  
## Introduce Video  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/introduce.gif)  
## Game Introduction  
透過射擊怪物以消滅他們的方式保衛自己的莊園，並且在自己的莊園種植不同種的植物，收成後換取現金以實現不同種的目的，直到正中間的樹成長到最大就能贏下遊戲。  

![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/start.JPG)  

### How to Control  
在這個遊戲下有兩種模式，一個是種植模式，另一個是射擊模式。  
 
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/plant_mode.JPG)  
按下空白鍵可以切換種植模式，而方向鍵可以切換回射擊模式中的任一視角。  
在種植模式中，以滑鼠選擇欲對其操作的土地並搭配UI按鍵即可，另有快捷鍵ZXC分別可以將所有剩餘土地種植同一種作物以節省種植時間，右上角可以確認目前的金錢數以及所選擇土地的血量。 
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/shooting_mode.JPG)  
在射擊模式中以方向鍵切換不同視角並直接以滑鼠射擊怪物。  

### Tips  
最大限度的種植作物，並依據目前土地的血量決定欲種植的作物(因為報酬高的受到攻擊時傷害也高)，剩下就是比拚手速。  

## Code  
程式部分分為土地的行為，怪物行為，射擊，中央樹，UI以及遊戲場景切換  
 
### 土地行為  
在ground.cs上有一bool值判斷現在是否為種植模式(所有動作會暫停)描述土地在遇到怪時會被扣血，並根據儲存在planter.cs中該土地種植的作物種類判斷扣血的倍數，還有寫上在被怪物攻擊時土地會變成紅色，怪物被消滅時就會變回原來顏色。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/ground.JPG)  

在planter.cs中，會記錄上一個點到的土地的顏色以及該物件，土地在被點擊會射出ray，並且有射擊到土地的話將其變成綠色。而選擇其他土地後原來的土地應變回原來的顏色，若原來是被攻擊狀態則為紅色，因此需要紀錄該土地原來的顏色才能復原。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/planter02.JPG)  
另外還描述了plant這個function，在其他地方呼叫這個函式時會傳入一整數型的input，告知現在要種植的作物是哪種植物，並且記錄其種植時間，植物的物件，以及植物種類，然後再將其掛在該片土地之下，這樣土地或被怪物消滅植物可以連同一起消失。
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/planter01.JPG)  

### 中央樹  
在遊戲一開始便藉由centertree.cs在正中央的土地種植一顆樹，而只要不是在種植模式下便會自動扣時間直至零為止。而每過50秒樹便會長大一開始大小的0.2倍。另外在此script中也掛上商店中的灌溉功能，加速中央樹的成長速度。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/centertree.JPG)  

### 怪物行為  
由於一共有三種怪物，且其速度以及血量初始值還有最初的角度都不同，因此為求方便直接做三個scripts分別描述與紀錄他們的資訊，但內容大同小異。  
在monster_XX.cs中，主要是先定義怪物一開始進場需要轉到面向土地的位置，並且描述不同動畫間的切換，包括行走中以及攻擊。有趣的一點是，若是怪物在被消滅後直接destory它的話，土地無法感應到接收到ontriggerexit，因此會一直呈現在trigger的狀態，因此我們讓怪物在血量歸零時會先位移到畫面外再destory，這樣土地就會先觸發ontriggerexit了。另外由於一些不清楚的原因雖然怪物會先被移開再destroy，但有時土地依然會沒有接收到ontriggerexit，因此我們重複使其迭代兩次(bool died與died2)才克服這個困難。而怪物在破壞其眼前的土地後會轉而朝向(0,0,0)繼續前進。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/monsterbehavior.JPG)  
另外我們也會在trigger時判斷觸發的對象是否為ground，若為ground則停止其行動，若否則表示撞到其他怪物，無視該處發並繼續前進。  

而在monster_generator.cs中，時間一到便會產生一個隨機數，並在四個角落的底線地方以那個隨機數作為怪物的初始位置。決定怪物的生成種類也是依一定比例隨機生成一個float並判斷其區間，同時根據關卡不同，怪物的比例會改變，生成時間亦會加快。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/monster_generator.JPG)  

### 射擊  
在picker.cs當中，如果在射擊模式下點擊滑鼠就會射出一道ray，並透過getcomponent去偵測是否射擊到三種怪物，若有射擊到怪物就會扣除怪物的血量。原先有做怪物被射擊到時會變紅色，但將怪物改成動畫後便無法更改顏色，最後我們改用血量條來讓玩家知道是否射擊到怪物。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/picker.JPG)  
  
### UI  
UI的部分寫得較雜亂一點。在show_money以及show_blood分別各開一個script讓該text顯示金錢以及所選擇的土地(若有)的血量。
而call_show_reward以及call_show_store中，根據玩家在dropdown中所選擇到的項目，將欲給出的提示送到show_reward後在下面的畫面中給予相對應的提示。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/call_show_reward.JPG)  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/call_show_store.JPG)  
在GameUI.cs中，則處理包括種植鍵會在我們選定土地後才會在遊戲畫面上出現，以及按下種植和花費鍵後分別call相對應的函式去執行我們要執行的事。而花費鍵又需要判斷目前剩餘的金錢數量是否大於欲花費的金錢數量，若否則在下面通知玩家目前金錢數量不足。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/gameUI.JPG)  
在花費的項目(store)裡面，我們利用dropdown做了三種，分別是灌溉中央的樹、提高攻擊怪物的一次點擊扣血量，每次升級要花現在等級*200的錢提高難度。    
利用scroll rect將tip可以顯示在有限的範圍裏面，可以讓畫面較乾淨。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/store-dropdown.jpg)  
在四個面的camera下裝上Canvas，將模式(UI Scale Mode)調整成跟隨camera，顯示四個camera目前是在上、下、左或右側的畫面。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/uptoright.jpg)  
UI這裡有時候輸出的時候，雖然有注意Pivot和Anchor的數值，但有時候畫面還是會被切掉，後來把值都調到0.5之後，才能順利在各個螢幕畫面大小下都能玩。
字形的部分，去下載了Jazz的字形，畫面較美觀。

### 怪物動畫和血條  
我們在怪物的prefab上掛上Animator,新建一個animator controller，創建待機、走路和攻擊的狀態(state)，連接三個狀態(transition)，設定兩個bool，分別掛入各monster控制的script，當他生成之後，walk的bool=true，而當碰觸到農地的時候，walk則false且bool attack=true。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/animator-controller.jpg)  
為了可以讓玩家清楚知道有點擊到怪獸，且怪獸的血量還剩下多少，我在怪獸的prefab裡面掛上Canvas，將血量條及血量框以image載入，並且設定image的fill type為filled且為橫向，則寫HP script，讀出當下怪物的血量，換算成比例顯示在filled的bar上。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/HP.jpg)  

### 畫面切換
在開始畫面(Start Scene)裡，在Button(start)上掛上Go To Scene On Click的script，在File>>Build Settings>>Scenes In Build中將各畫面編號，利用UnityEngine的SceneManagement，讓點擊按鈕的時候，可以跳到指定的場景，Win和Lose失敗的畫面也差不多是同一個邏輯做出來的。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/Scene.jpg)  
在執行檔中，我們在End Game用Application.quit可以順利結束，但在網頁版上就只能Restart。

## 分工
魏士傑：遊戲主要架構程式部分，包含怪物生成、怪物動作、植物種植、植物收成、金錢應用、相機、射擊  
邱筠雅：場景佈置、遊戲構想、怪物血條的程式部分、遊戲畫面切換程式部分、怪物動畫