_Adapted from the [PCL Documentation](http://pointclouds.org/documentation/tutorials/using_pcl_with_eclipse.php#using-pcl-with-eclipse)._

    sudo gedit /usr/lib/eclipse/eclipse.ini

Change the values in the last lines:

    org.eclipse.platform
    --launcher.XXMaxPermSize
    1024m
    --launcher.defaultAction
    openFile
    --launcher.appendVmargs
    -vmargs
    -Dosgi.requiredJavaVersion=1.7
    -XX:MaxPermSize=512m
    -Xms1024m
    -Xmx1024m

Restart Eclipse and go to `Windows > Preferences`, then `C/C++ > Indexer > Cache Limits`. Set the limits to [50% | 512 | 512].

If the `eclipse.ini` file is at a different location, you can find it as follows ([source](http://docs.joomla.org/Configuring_Eclipse_IDE_for_PHP_development/Linux)):

* Open Eclipse as you normally do.
* Click `Help -> About Eclipse`
* Click `Installation Details`
* Go to the `Configuration` tab
* Find `eclipse.home.location=file:PATH`. `PATH` is where the `eclipse.ini` is installed.