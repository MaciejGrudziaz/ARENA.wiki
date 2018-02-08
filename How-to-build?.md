### Requirements

- Windows OS
- Windows SDK toolkit
- Microsoft Visual Studio [optionally]

In this tutorial I will be using Microsoft Visual Studio 2017 and the Windows 10 SDK [10.0.15063.0]

### Creating project

1. Clone the ARENA repository to your local machine.

2. Create blank project in Visual Studio:

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/TUTORIAL/tutorial_1.PNG)

3. Add HEADERS, SRC, LOGS, MODELS and RESOURCES catalogues to the same catalogue as the *.vcxproj* file is located.

4. Add all header files from HEADERS catalogue and source files from SRC to the project.

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/TUTORIAL/tutorial_2_1.PNG)
![](https://github.com/MaciejGrudziaz/ARENA/blob/master/TUTORIAL/tutorial_2_2.PNG)

5. Add HEADERS catalogue to the search path for include files.

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/TUTORIAL/tutorial_3.PNG)

6. Add additonal libraries *opengl32.lib*, *glu32.lib*, *dinput8.lib* and *dxguid.lib* to the project.

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/TUTORIAL/tutorial_4.PNG)

7. Now you can successfully build the project!
   - If you want to run the game through the .exe file from the *Debug* or *Release* catalogues created by visual Studio you have to add also LOGS, MODELS and RESOURCES catalogues there!





