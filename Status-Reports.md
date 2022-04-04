## 4/4/2022
This week I used inheritance to have Pose as a base class and MarkerOffset as a derived class, inheriting its properties and functions. I updated the PR and I am waiting for it to be reviewed by both the project lead and the other developer on the team.

## 3/28/2022
This week I combined MatMathUtils and MarkerUtils, and cleaned up some of the code where duplicated code existed. I also opened a draft PR as I will continue to finish up this work and then get it reviewed by the project lead.

## 3/21/2022
This week I read up on some of the code related to some classes that we use, as one of our goals this semester is to clean up functions and classes. Specifically, I looked at MatMathUtils and MarkerUtils, which are 2 separate classes, with the intent to combine the two into one.

## 3/14/2022
This week I finished setting up my development environment and updated README accordingly as there were some discrepancies that caused issues with the installation. I also talked with the development team to see what we could work on first.

## 3/7/2022
This week I continued setting up my development environment as I found out that the prior installation was just installing OpenCV. I also pushed a setup guide detailing how to install OpenCV for future developers.

## 2/28/2022
This week I setup my development environment for the project. I'm using IntelliJ for my IDE, and downloaded related packages to the project, such as OpenCV, Apache Ant, etc.

## 2/21/2022
This week I saw something interesting in class that could be somewhat applied to my project. The professor mentioned Eigen, which is a library that contains algorithms pertaining to linear algebra (https://gitlab.com/libeigen/eigen). Since our project (https://github.com/alexcwu1121/stress_in_beams_AR) uses linear algebra, I thought this would be of interest, something we could integrate into the project and use instead of manually making our own algorithms. However, Eigen is C++ and our project uses Java, so this wouldn't be a good fit.