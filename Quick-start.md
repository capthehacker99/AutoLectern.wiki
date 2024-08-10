# Add a goal
You may add a goal using the command `/autolec add` which has the following syntax:  
`/autolec add [enchant]? (([min_level] [max_level])|min|max|any) (([min_price] [max_price])|min|max|any)`  
  
Here's an example of adding mending at lowest price:  
`/autolec add minecraft:mending max min`  
  
Here's an example of adding mending at any price:  
`/autolec add minecraft:mending max any`  
  
Here's an example to add Sharpness V at any price:  
`/autolec add minecraft:sharpness 5 5 any`  
  
Here's an example to add Unbreaking of any level at the price of between 10-32 emeralds:  
`/autolec add minecraft:unbreaking any 10 32`  
  
Here's an example to add **ALL** enchantments at max level and minimum price.  
`/autolec add max min`  
# List goals  
You may want to know which goals you have already added.  
You may do this using the `/autolec list` command.  
![image](https://github.com/user-attachments/assets/ed2feb4c-968e-4d67-9490-7b1426f5769a)

# Prepare a suitable cycling area
Here's an example of a suitable cycling area:
![image](https://github.com/user-attachments/assets/48d42de4-c5ac-4588-9348-735db1c3a9f0)

# Prepare lecterns and axe(s)
For faster cycling speed, prepare many lecterns and put them in your offhand while putting the axe in your main hand.  
![image](https://github.com/user-attachments/assets/25fe16c0-6aee-41e9-8be0-cc6ec06bbd43)

# Settings for consideration
- Auto trade `/autolec autoTrade (CHEAPEST|ENCHANT|OFF)`
  - You may want to use auto trade to automatically trade the enchant or lock the enchant. To do this, you need to first put paper and or books and emeralds in your inventory as the mod with automatically trade those based on the settings:  
    - CHEAPEST - this will trade paper first, if there's no such trade or you don't have enough paper in your inventory, it will try to trade the enchant instead otherwise it will fail and won't trade.
    - ENCHANT - this will attempt to trade the enchant book. If it can't it will fail and won't trade.
    - OFF - this means it won't automatically trade for you.
- Break Cooldown `/autolec breakCooldown`
  - By default, Minecraft has a break cooldown. You may disable break cooldown while using AutoLectern by toggling **Break cooldown** to **OFF**.
- Logging `/autolec log`
  - By toggling this on, it will display log of trades in chat.
- Pre breaking `/autolec preBreak`
  - By toggling this on, it will make AutoLectern start breaking the lectern while waiting for villager trades, speeding up the cycling speed.
  - **IMPORTANT** if your tool is instant, you should turn pre breaking **OFF** since it will **CAUSE THE LECTERN TO BREAK WHILE WAITING FOR TRADES**.
- Preserve tool `/autolec preserveTool`
  - By toggling this on, it will cause AutoLectern to stop if your tool is about to break.
- Item sync `/autolec sync item`
  - By toggling this on, AutoLectern won't place a lectern until the broken lectern has been picked up, useful for when you don't have many lecterns.

# Start cycling
You may start cycling by **LOOKING AT THE LECTERN** and run the following command: `/autolec start`
![gif](https://github.com/user-attachments/assets/50cb4688-94ab-456d-8542-7d607267b618)

# Removing goals
After you got your enchant, you may remove your goal by:
- Clicking the **[REMOVE]** button in chat where it says `Goal met:`
- Clicking the **[REMOVE]** button in chat when you do `/autolec list`
- Using `/autolec remove [index]` where [index] is obtained from the number on the left in `/autolec list`