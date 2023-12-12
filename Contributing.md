Welcome to join Kanaries Open Source community! 

This doc is for people who are interested in contributing code to graphic walker. Remember, contribution can be in various ways besides coding. You can also contribute this project by answering others questions, building open source  projects based graphic walker, writing articles and tutorials or even make youtube videos!

## Pre PR
Before you make a PR to this repo, you may check whether there are similar issues related to yours, make sure you make a issue first.

### Why do I need to raise an issue first?

Well, sometimes there might be some history and extra context you need to know about an issue, it may influence the way you fix it, and the communication with kanaries team can provide you with suggestions and information you need to save more time. Developers like @observedobserver are even welcome to have an online meeting to discuss different approaches if you need.

## Style
graphic walker for now, does not have a set of lint rules for code format. Most of kanaries developers were trained by the most strict lint rules, and those had been written in their DNA even without a lint.

There are some different prettier formats special in Kanaries community:
1. tabsize = 4. Yes, it's 2023 now, everyone has a wide, high-resolution screen that can display more information in a line. You don't need to use tabsize = 2 to save space on your 4k screen.
2. printwidth > 120, same reason, please, it's 2023 now. do not use a print width of 80 like my grandpa.

## Local development
graphic walker is organized with yarn mono-repo. 
+ `packages/graphic-walker` is the core component of graphic walker
+ `packages/playground` is the demo app build with graphic walker