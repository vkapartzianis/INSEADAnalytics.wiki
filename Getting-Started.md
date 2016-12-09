## Set up your work environment

Go with the default options, in every step below, unless otherwise stated. **Note**: although R and Git are required for proper operation of RStudio, we won't be using them individually.

1. Download and install R. For Windows, select "install R for the first time" when presented with additional options.<br>
   https://cloud.r-project.org/

2. Download and install Git.<br>
   https://git-scm.com/downloads

3. Download and install RStudio.<br>
   https://www.rstudio.com/products/rstudio/download/

4. Create an account on Github. You can skip this step if you already have such an account.<br>
   https://github.com/join

<br>
## Set up your own copy of the course

This is a two-step process. You have to "fork" (clone) the course on Github, and then create a local copy of your forked project.

### Fork the course on Github

Go to the project home at https://github.com/InseadDataAnalytics/INSEADAnalytics and click "Fork" at the top left corner. Note the url of your forked project at this point, it should be in the form of `https://github.com/<username>/INSEADAnalytics`.<br><br>
![image](https://cloud.githubusercontent.com/assets/1918344/21057275/aa40a546-be41-11e6-90d0-c2da000081af.png)

### Create a local copy in RStudio

1. Select "New Project" from the dropdown project menu.<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21047873/f28edaf2-be14-11e6-934a-eabe81ba0b88.png)

2. Click "Version Control" as the project source.<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21047923/342c2a28-be15-11e6-99ea-060d8e4926d8.png)

3. Click "Git" for the version control option.<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21047949/5235882a-be15-11e6-9f4e-b39b7f109106.png)

4. Enter the url of your forked project, as noted earlier, and click "Create Project". **Note** The path `~/R` represents a folder under "My Documents" on Windows and your home folder on OSX.<br>΄<br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21047978/7b37d444-be15-11e6-8c2a-02b4b61ced90.png)

<br>
## Commit your first R script

We'll be working in Rstudio from now on.

1. Select "R Script" from the dropdown "new file" menu.<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21048128/44e84562-be16-11e6-8999-60debfbae8ba.png)

2. Enter some sample code, for example `print("hello world")` and save the script (click the disk icon) as "MyTest.R".<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21048236/e55874f4-be16-11e6-943c-7bb12283d5d3.png)

3. Select to stage the file in the "Git" panel (click the check box next to "MyTest.R"), and click "Commit".<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21048264/12dd0dae-be17-11e6-980c-0dc3714baca3.png)

4. You have the opportunity to review your changes at this point, and enter a descriptive commit message. Do so, and click the "Commit" button.<br><br>
   ![image](https://cloud.githubusercontent.com/assets/1918344/21048289/3aae8cae-be17-11e6-8a4c-7e575a6a3ab2.png)

5. Your local copy of the project is ahead of your remote one by 1 commit. Click "Push" (the green up arrow), either in the "Review Changes" popup or in the "Git" panel, to push your changes to the remote repository. Enter your Github username and password when prompted.<br><br>
  ![image](https://cloud.githubusercontent.com/assets/1918344/21048338/743f8360-be17-11e6-834e-062a87558576.png)

