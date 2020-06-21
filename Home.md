# Final Project - Monsters & Crops  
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
程式部分分為土地的行為，怪物行為，射擊，UI，# Final Project - Monsters & Crops  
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
程式部分分為土地的行為，怪物行為，射擊，UI，以及場景切換五大部分。  
### 土地行為  
在ground.cs上有一bool值判斷現在是否為種植模式(所有動作會暫停)描述土地在遇到怪時會被扣血，並根據儲存在planter.cs中該土地種植的作物種類判斷扣血的倍數，還有寫上在被怪物攻擊時土地會變成紅色，怪物被消滅時就會變回原來顏色。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/ground.JPG)  

在planter.cs中，會記錄上一個點到的土地的顏色以及該物件，土地在被點擊會射出ray，並且有射擊到土地的話將其變成綠色。而選擇其他土地後原來的土地應變回原來的顏色，若原來是被攻擊狀態則為紅色，因此需要紀錄該土地原來的顏色才能復原。  
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/planter02.JPG)  
另外還描述了plant這個function，在其他地方呼叫這個函式時會傳入一整數型的input，告知現在要種植的作物是哪種植物，並且記錄其種植時間，植物的物件，以及植物種類，然後再將其掛在該片土地之下，這樣土地或被怪物消滅植物可以連同一起消失。
![image](https://github.com/tragedymaker/ICG2020-FINAL_PROJECT/blob/master/img/planter01.JPG)  

### 
###