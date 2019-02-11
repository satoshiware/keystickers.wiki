The Keystickers' repository contains the IntelliJ project settings; however, the user settings are not stored as they are unique for each setup. Before the project can compile, debug, or run, some initial adjustments may be required. 


**In Project Structure -> Project Settings -> Project**
1. Select "Project SDK" of Choice
2. Set "Project Language Level" to 8
3. Configure "Project Compiler Output" to the "out" directory

![Project Structure](https://user-images.githubusercontent.com/905743/52595252-a8ea7880-2e0a-11e9-8838-d37cd15dcdfa.png)


**Create Run configuration for Main.main()**
1. Right Click on "Main" Java Class
2. Click "Create 'Main.main()'..."

![Main.main()](https://user-images.githubusercontent.com/905743/52597536-704d9d80-2e10-11e9-956c-1478901d112c.png)

3. Enter "-v" or "-s" for "Program Arguments" and click OK

![run configuration](https://user-images.githubusercontent.com/905743/52597996-c40cb680-2e11-11e9-96e3-f5fcc5300407.png)