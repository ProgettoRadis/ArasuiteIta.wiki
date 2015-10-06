# Requirements
- [Ubuntu](http://www.ubuntu.com/) OS or derivate (we use [Linux Mint](http://linuxmint.com/) 17.1 Rebecca 32 bit)
- [Eclipse](https://eclipse.org/) (we use Eclipse Luna 4.4.2)

# Steps
## Get the source
- Download [Arasuite](https://github.com/ProgettoRadis/ArasuiteIta) source from github and import in Eclipse workspace 

## Compile Projects in Eclipse
- Run with Ant AraWord/build.xml (it creates folder "Araword" in the project "AraWord" in your workspace)
- Run with Ant galleryManager/build.xml (it creates a folder "release" in the project "galleryManager" in your workspace)
- Run with Ant TICO/build.xml (it will be create a folder "TICO" in the project "TICO" in your workspace)

## Create the folder structure of the package
- Create a folder in your user Folder (my root is `/home/jebbo`) and rename the new folder in "ArasuiteIta"
- Copy the folder "[DEBIAN](https://github.com/ProgettoRadis/ArasuiteIta/tree/master/AraWord/DebianPackage/DEBIAN)" contained in project AraWord folder "DebianPackage", in `/home/nameOfUser/ArasuiteIta`
- Copy the folder "[usr](https://github.com/ProgettoRadis/ArasuiteIta/tree/master/AraWord/DebianPackage/usr/share)" contained in project AraWord folder "DebianPackage", in `/home/nameOfUser/ArasuiteIta`
- Create the folder "opt" in `/home/nameOfUser/ArasuiteIta`
- Create the folder "Arasuite" in `/home/nameOfUser/ArasuiteIta/opt`

## Copy the compiled files
- Copy the folder "AraWord" (inside the project AraWord of your workspace only if you run with Ant the build.xml) in `/home/nameOfUser/ArasuiteIta/opt/Arasuite`
- Copy the folder "release" (inside the project galleryManager of your workspace only if you run with Ant the build.xml) in `/home/nameOfUser/ArasuiteIta/opt/Arasuite` **and rename the folder in "GalleryManger"**
- Copy the folder "TICO" (inside the project TICO of your workspace only if you run with Ant the build.xml) in `/home/nameOfUser/ArasuiteIta/opt/Arasuite`

The structure at the end of the previous steps it will be (i show only the folders):

* /home/nameOfUser/ArasuiteIta
** |_ opt
***   |_ Arasuite
***     |_ AraWord
***     |_ GalleryManager
***     |_ TICO
** |_ usr
***   |_ share
****     |_ Applications
*****     |_ icons

## Launch the command for create the package
- open the Terminal and launch `dpkg --build ArasuiteIta/ arasuiteita_1.0.deb`

## RESULT
In your User folder (`/home/nameOfUser/`) you find the file result "arasuiteita_1.0.deb"


  