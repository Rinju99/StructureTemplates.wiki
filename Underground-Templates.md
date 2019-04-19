You can make an underground template for quicker underground building. In order to make such a template, you need to place the structure underground while editing it. You need to activate `Record Block Removal`. With this option active, any block removal you do will count result in the new air block being added to the template. Any block placement will result in the air block being removed from the structure template.
<br/><br/>

**Setups**
<br/>
1. Create a new world with `Structure Templates` enabled
2. Press `f1`and type `give structuretemplateitem` in the command which provides you a template ( a white block with black **T**)
3. Press `ESC` to get out of the command line
<br/><br/>

**steps:**
1. Place the template on the ground and that will be the so-called `origin`.
<br><br>
2. Press `E `while pointing to the `origin`. You will have different options.<br/> <br/>
![image](https://user-images.githubusercontent.com/47399602/56399566-65e6c000-6214-11e9-9b08-53808f197bec.png)

<br><br>
3. Select `Record Block Removal` and Start removing blocks by right click( make sure you are underground)
<br><br>
4. As you remove blocks, the air blocks are added to the template
<br><br>
**Verify**: You can see a structure being formed surrounded by a white line.<br/><br>
![image](https://user-images.githubusercontent.com/47399602/56399556-59626780-6214-11e9-9203-f0f1320a518d.png)

<br><br>
5. Once you are happy with your structure, go to the `origin `and press E point at it.
<br><br>
6. Select `Copy->clipboard` option and save the `JSON` code in the `prefab` of your `Structure template` module in Tersology.
<br><br>
7. Once you save the file, go back to the game and select `Create Structure Spawner` which gives you a script looking structure.
<br><br>
8. Now, you can place the structure underground by `right click` which places a structure filled with the air box.
<br><br>
![image](https://user-images.githubusercontent.com/47399602/56399562-62ebcf80-6214-11e9-9fe2-c86a0fcc5d51.png)

