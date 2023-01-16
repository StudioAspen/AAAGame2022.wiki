# Intro
The player needs a way to see their objectives given to them by either the game or NPCs

# Requirements
1. Quests need to be displayed to the player 
1. Quests are removed from the display when reaching certain conditions

## Specifications
1. Giving quests
    1. Giving a quest should be triggerable by collision (i.e. when the player reaches a certain area the game gives them a quest)
    1. [[NPC]] can give quest (not a priority since it is no involved in screen play)
1. Removing quests
    1. Triggerable by collision, end of combat, end of cutscene

# Implementation
1. Have an `QuestSystem` class that controls all the quests that the player accepted