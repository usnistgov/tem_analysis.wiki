Here are the steps I follow to create a distribution.

1. Log in to sparko.cam.nist.gov (Windows 7 machine in the VisLab)
2. Start a Qt 5.3 for Desktop (MinGW 4.8 32bit) shell (in the start menu under Qt -> 5.3)
2. Update tem_analysis (git pull)
3. cd centroid/build
4. mingw32-make
5. mkdir "TEM Analysis v\<VERSION\>"
6. cd "TEM Analysis v\<VERSION\>"
7. xcopy ..\\..\\deploy_dependencies\windows . /E
8. xcopy ..\\..\\..\\sdk\\ImageJ ImageJ /I /E
9. move plugins\platforms .
10. move bin\\\*.\* .
11. rmdir bin
12. copy ..\\plugins\\\*.dll plugins
13. copy ..\\centroid.exe .
14. cd ..
15. explorer .

Using the Windows Explorer window:

17. right-click on "TEM Analysis v\<VERSION\>"
18. 7-Zip -> Add to "TEM Analysis v\<VERSION\>.zip"
19. right-click on "TEM Analysis v\<VERSION\>.zip"
20. rename "TEM.Analysis.v\<VERSION\>.zip"

The zip file can then be uploaded to the release page on Github.