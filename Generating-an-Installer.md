iTrace uses an update site to let people install the latest version. in order to add a new version to the site, follow these steps:

1. pull code from dev branch
2. ivy>resolve
3. Change the version of the plugin to the proper number
4. make a new feature project called "iTrace_Eclipse_Plugin"
5. add the iTrace Plugin, make sure that it is the correct version (eclipse likes to change it)
6. update the information for the license and description of the plugin
7. Make a new update site project called "iTrace_site"
8. add the iTrace feature project you just created, then click build all

The update site has now been created, simpply place the folder of the update site project in an accessible place online and people will be able to download from it.

### Enabling Previous Releases

This process will not preserve previous versions of the plugin by default. In order to do this, you will need to take the contents of the folders in the new iTrace_site project and merge them with the old site, which will allow both versions to be downloaded by users