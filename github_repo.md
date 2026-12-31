> git init

add .gitignore

> git branch -m master main

Create folder `.github/workflows`

Add java_gradle.yaml to `.github/workflows`

Add checkstyle.xml to `.github/workflows`

Add jacoco.gradle to the project root

Add `apply from: 'jacoco.gradle'` to `build.gradle`

> git add .

> git commit -m "initial commit"
> 
> 
> Create an online repo on Github
> 
> 
git remote add origin git@github.com:andrewoid/schwimmer-weather-2023.git
git branch -M main
git push -u origin main