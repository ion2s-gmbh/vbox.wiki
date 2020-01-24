# How to use the vbox as a submodule
The cool thing following this approach is, that you can easily update to a new version of vbox. Your vbox is under version control.

## Steps
1. Create a new folder/project
1. Initialize a new git repo
   ```bash
   git init
   ```
1. Add ion2s-gmbh/vbox as a submodule.
   ```bash
   git submodule add git@github.com:ion2s-gmbh/vbox.git
   ```
1. Copy the box.sample.yml file and name it box.yml
   ```bash
   cp configure/box.sample.yml configure/box.yml
   ```
1. Change the box.yml according to your needs.  
   Most relevant are these configs:
   ```yaml
   BOX_NAME: <your-name>
   HOST_SRC_FOLDER: ./src
     # ./../     # -> place your code beside the vbox folder
     # ./../src  # -> place your code in src folder beside the vbox folder.
   ```
   If you don't change it, you get presented the php info page which is served from the src folder inside of vbox
1. Vagrant up the box for the first time.