# About
StructureTemplate module allows creating the structure that can be used multiple times for quick building. The structure templates can either be obtained as item in-game and just be used for quicker building.
***
![image](https://user-images.githubusercontent.com/47399602/56778080-2d0d9480-679a-11e9-882b-ab6163a93744.png)
<br/><br/>

## Part 1: User receives StructureTemplate from Command Prompt
1. create a new word with `StructureTemplate` mod enabled.<br/>
2. Press `f1` to open the in-game command prompt. <br/>
3. Type give `structuretemplateitem` in the command prompt.<br/>
4. User will receive a template <br/>
**verify:** user receives a white rectangle tool with a bold **T**.<br/>
5. Click right to place the template on the ground.<br/>
 **verify**: template will be placed on the ground & it will be the `origin` of template. <br/>
7.  press `E` while pointing at the `origin`. <br/>
**verify:** (options similar to the image above in about section appears)<br/>
4. press `Esc` to exit.<br/>


## Part 2: User is able to create a Structure Template file (json)
1. Press `E` while pointing at the `origin`. <br/>
2. choose `Record block addition`. <br/>
3. click `ESC` to exit from the menu. <br/>
4. Start building the desired structure.<br/>
**verify**: an outline will appear as you build.<br/>
5. Once the desired structure is built, press `E` pointing at the origin again. <br/>
6. click on `Select>copytoclickboard` to copy `jason` file. <br/>
7. Open the notepad, paste it and save at the prefab.<br/> 
(**path:** modules>StructureTemplate>asset>prefab).
<br/><br/>

## part 3: User is able to spawn the Structure Template
1. First, Complete part 2. <br/>
2. Click `E` pointing at the origin. <br/>
3. Disable `Record block addition`. <br/>
4. Click on `Create Structure Spawner` which will spawn the structure.<br/>
**verify**: user will receive a white rectangle with a script on it.<br/>
5. place template wherever necessary by right-clicking.<br/>
**Verify:** a whole structure will form by just one right click.

## part 4: User is able to record both the removal and addition of blocks
1. after placing the structure template on the ground, press `E`
2. check the `record block removal` and `record block addition`
3. press `ESC` to exit and start building the desired structure.
4. remove unintended blocks.
5. once you get the desired structure, press `E` point at `origin`.
6. copy the script and save it to the prefab
7. go back to the game and choose `create structure spawner` <br/>
**Verify:** you will see a white template in your item list.<br/>
8. The template will have the final version of the created structure.

## part 5: User gets only one structure template item at a time
1. create a new word with `StructureTemplate` mod enabled.
2. Press `f1` to open the command prompt.
3. Type give `structuretemplateitem` in the command prompt.
4. User will receive a template <br/>
**verify:** user receives a white rectangle tool with a bold **T**.<br/>
5. Click right to place the template on the ground.
6. Player only gets one structure template item. <br/>
**verify:** you won't see another structure template item in the list<br/>
7. press `Esc` to exit.<br/>

## part 6: User can modify the region box-shaped
1. create a new word with `StructureTemplate` mod enabled.
2. Press `f1` to open the command prompt.
3. Type give `structuretemplateitem` in the command prompt.<br/>
**verify:** user can see the template in the item list.<br/>
4. Click right to place the template on the ground.
5. press E pointing at `origin`.
**verify:** you can see option `edit region box-shaped`
6. press it to make changes in the size of the region.
7. press `esc` to exit.

## part 7: User is able to get structure template item from the menu
1. create a new word with `StructureTemplate` mod enabled.
2. Press `f1` to open the command prompt.
3. Type give `structuretemplateitem` in the command prompt.<br/>
**verify:** user can see the template in the item list.<br/>
4. Click right to place the template on the ground.
5. press E pointing at `origin`.
**verify:** you can see option `Create structure template item`
6. click on it
**verify:** user can see template on the item list.
7. press `Esc` to exit.

