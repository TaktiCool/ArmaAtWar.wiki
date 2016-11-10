# Install the tools
+ Install latest version of ArmA3 
+ Install latest version of ArmA3 tools
+ Make sure you can run a P-Drive
+ Install latest verions of [Mikero-Tools](https://dev.withsix.com/projects/mikero-pbodll/files)
+ Install [Sourcetree](https://www.sourcetreeapp.com/) or similar software & clone the git

# Setup the P-Drive and the hardlinks
+ Mount the P-Drive and create a folder named "pr"
+ Create a folder named "pr" in your A3 mainfolder
+ Open your console as admin and create the two following hardlinks:
    ## Win 7/Vista
    `mklink /D "[YOUR ARMA3 MAINFOLDER]\pr\PRA3" "[PRA3 PROJECT FOLDER]\serverAddons\PRA3"`

    `mklink /D "P:\pr\PRA3" "[PRA3 PROJECT FOLDER]\serverAddons\PRA3"`

    `mklink /D "C:\Users\[YOUR USERNAME]\Documents\Arma 3\MPMissions\PRA3" "[PRA3 PROJECT FOLDER]\mission"`

    `mklink /D "[YOUR ARMA3 MAINFOLDER]\MPMissions\PRA3" "[PRA3 PROJECT FOLDER]\mission"`

    ## Win 8 or higher
    `mklink /D /J "[YOUR ARMA3 MAINFOLDER]\pr\PRA3" "[PRA3 PROJECT FOLDER]\serverAddons\PRA3"`

    `mklink /D /J "P:\pr\PRA3\" "[PRA3 PROJECT FOLDER]\serverAddons\PRA3"`

    `mklink /D /J "C:\Users\[YOUR USERNAME]\Documents\Arma 3\MPMissions\PRA3" "[PRA3 PROJECT FOLDER]\mission"`

    `mklink /D /J "[YOUR ARMA3 MAINFOLDER]\MPMissions\PRA3" "[PRA3 PROJECT FOLDER]\mission"`