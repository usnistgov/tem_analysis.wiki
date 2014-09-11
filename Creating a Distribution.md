Here are the steps I follow to create a distribution.

1. Log in to sparko.cam.nist.gov (Windows 7 machine in the VisLab)
2. Start a Qt 5.3 for Desktop (MinGW 4.8 32bit) shell (in the start menu under Qt -> 5.3)
2. Update tem_analysis (git pull)
3. cd centroid/build
4. mingw32-make
5. cd build
6. mkdir "TEM Analysis v<VERSION>"
7. cd "TEM Analysis v<VERSION>"
8. xcopy ..\..\deploy_dependencies\windows . /E
9. xcopy ..\..\..\ImageJ ImageJ /I /E
10. move plugins\platforms .
11. move bin\*.* .
12. rmdir bin
13. copy ..\plugins\*.dll plugins
14. copy ..\centroid.exe .
15. cd ..
16. explorer .

Using the Windows Explorer window:

17. right-click on "TEM Analysis v<VERSION>"
18. 7-Zip -> Add to "TEM Analysis v<VERSION>.zip"
19. right-click on "TEM Analysis v<VERSION>.zip"
20. rename "TEM.Analysis.v<VERSION>.zip"

The zip file can then be uploaded to the release page on Github.