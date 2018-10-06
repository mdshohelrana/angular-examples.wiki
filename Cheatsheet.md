# NPM
### Packages Installation
```bash
npm install or npm i
```
### New Packages Installation and save to package.json
```bash
npm install "your package name" --save-dev
npm install "your package name" --save
```
### Update NPM for new version
```bash
npm i npm
```
### NPM cache clean
```bash
npm cache verify
# if npm version is < 5 then use `npm cache clean`
```

# GIT
### Git clone
```bash
git clone "your repository name"
git clone "your repository name" --"your favorite name"
```
### Pull code from server
```bash
git pull -f origin master
```
### Push code to server
```bash
git add --all
git commit -m "Your messages"
git push -u origin master
```
### Git user name setting
```bash
git config --global user.name "Shohel Rana"
```
### Git email setting
```bash
git config --global user.email "email@example.com"
```

# Angular CLI
### Packages Installation
```bash
npm install -g @angular/cli
```
### Update Packages
```bash
npm uninstall -g @angular/cli
npm cache clean
npm install -g @angular/cli
```
### Creating Projects
#### Creates a new angular project in the current directory
```bash
ng new <pr­oje­ct-­nam­e> [options]
```
#### Creates a new angular project in the current folder
```bash
ng init <pr­oje­ct-­nam­e> [options]
```
#### Opti­ons:
```bash
--dry-run (Outputs results but does not create the project)
--verbose (Output all the things­!!!1!)
--skip-npm (Does not run npm commands after project creation)
--skip-git (Does not initialize the repo as a git repo
--dire­ctory (Specify the parent directory when creating the project)
```