## Setting of the comment template

* default configuration:

    Search in the user preferences ` fileheader `, the default configuration is:

        "Fileheader.custommade ": {} // header annotation
        "Fileheader.cursormode ": {} // function annotation

* custom template:

    * in the user Settings, search ` fileheader `
    * copy the default configuration + modify the configuration and restart to take effect

        ![](http://ww1.sinaimg.cn/large/005Y4rCogy1fxa0frvwowj310s0iujwt.jpg)

    * As above, generate comments:

           // head
           /*
            * @Description: 
            * @Author: OBKoro1
            * @Github: https://github.com/OBKoro1
            * @Date: 2018-10-14 17:04:37
            * @LastEditors: OBKoro1
            * @LastEditTime: 2018-11-16 16:04:42
            */
            // function
            /**
             * @description: 
             * @param {type} 
             * @return: 
             */ 

### Automatic update of last edit time and editor:

To enable this feature, you need to fill in the corresponding properties in the preferences setting:

      "fileheader.customMade": {
        "Date": "Do not edit", // File creation time (unchanged)
        "LastEditors": "OBKoro1", // Editor at the end of the document
        "LastEditTime": "Do not edit" // File last edit time
      }
      // Close the corresponding function without filling in the corresponding attribute

### Plug-in configuration

Reference template set way, find the configuration items ` fileheader. ConfigObj `, modify the object.

## configuration:

### Date field time option:

` createFileTime ` default file creation time, for this will be set to false the fields can be changed to the current annotation insertion time.