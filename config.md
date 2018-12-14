## Setting of the comment template

* default configuration:

    Search in the user preferences ` fileheader `, the default configuration is:

        "Fileheader.custommade ": {} // header annotation
        "Fileheader.cursormode ": {} // function annotation

* custom template:

    * in the user Settings, search ` fileheader `
    * **copy the default configuration + modify the configuration** 
    * **Restart the editor to take effect**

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

### Custom annotation notation：

    "fileheader.configObj": {
        "annotationStr": {
            "head": "/*", // Customize comment headers
            "middle": " * @", // Customize the middle portion of the comment (note the whitespace, which is also part of the final comment generation)
            "end": " */", // Customize the end of the comment
            "use": false // Whether to use custom annotation notation
        }
    }

This configuration is the default configuration and, if used (use:true), the generated annotation is：

    /*
     * @Author: OBKoro1
     * @Github: https://github.com/OBKoro1
     * @Date: 2018-12-12 18:50:10
     * @LastEditors: OBKoro1
     * @LastEditTime: 2018-12-13 15:54:05
     * @Description: 
     */

**configuration rules** :

Plug-in will give preference to have supported languages, when matching has supported languages, and ` use ` option to true, will use this configuration.

**The significance of this configuration is**：

in case the project is not maintained in the future, new popular languages will appear and the annotation form will be different. Users can also customize the symbol to be annotated.

See here, I really so well-meaning, avoid the upper right corner to watch me a **Star ⭐**?

### Date field time option:

Header notes: ` createFileTime ` default file creation time, for this will be set to false the fields can be changed to the current annotation insertion time.

Function annotations: V3.0 function annotations also support the Date field, which generates the time when the function annotations are inserted.