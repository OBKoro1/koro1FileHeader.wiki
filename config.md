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

           // head shortcuts: window：ctrl+alt+i,mac：ctrl+cmd+i
           /*
            * @Description: 
            * @Author: OBKoro1
            * @Github: https://github.com/OBKoro1
            * @Date: 2018-10-14 17:04:37
            * @LastEditors: OBKoro1
            * @LastEditTime: 2018-11-16 16:04:42
            */
            // function shortcuts：window：ctrl+alt+t,mac：ctrl+cmd+t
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

### 2. Automatically add file header comments (optional):

    "Fileheader. ConfigObj" : {
      "AutoAdd ": false, // set this option to true to turn on
    }

**configuration rules** :

This option is for those (like myself) who always forget to add header comments to their files.

When this option is turned on, the plug-in will detect if the currently saved file has a header comment, and if not, it will automatically add a header comment (as if you pressed a shortcut to the header comment).

**rules for detecting whether a file has header comments**:

1. The first 15 lines have no comments entered into the language/custom
2. Enter the comments, there can be no ` LastEditors `, ` LastEditTime `, ` Date ` three fields

**this means that you don't have these three fields in your comment template, so don't turn on this feature, because it will add header comments indefinitely**.

**in this plug-in, all three Settings have their own functions, so these three fields are the detection criteria**

If both conditions are met, the plug-in will view the file as having no header comments and automatically add header comments to the file when it is saved.

### autoAlready: already allows header comments to be automatically added to only supported languages

    "Fileheader. ConfigObj" : {
       "AutoAdd ": true, // autoAdd header comment can only be added automatically if it is turned on
       "AutoAlready ": true, // is turned on by default: only supported languages can automatically add header comments. False: all files can automatically add header comments
    }

**why did you add this configuration?**

* like ` .json ` this type of file, the file can not add a comment

* there are some language, plug-in without support, add [comments default](https://github.com/OBKoro1/koro1FileHeader/wiki/config#custom-annotation-notation), may not be fit, can lead to problems.

So plug-in opened automatically add comments after the head, **the default only to support [language](https://github.com/OBKoro1/koro1FileHeader/wiki/Support-language) automatically adds header comment**.

But this is also optional, **turn autoAlready off, that is, automatically add header comments to all files, the option is in your hands**.

### 3. The header comments which line to insert：

    "fileheader.configObj": {
      "headInsertLine": {
        "php": 2 // PHP suffix to the file, insert the file header comment in the second line
      }
    }

**The rules**：

* the default is to insert header comments into the first line
The * format is shown above.
* number of lines inserted: the number of lines in the file is insufficient. The comment will be inserted into the last line (as shown below).

**demo**：

Original file (two lines) :

    <?php
    ?>

Insert the header comment into the second line:

    <?php
    /*
     * @Author: OBKoro1
     * @Github: https://github.com/OBKoro1
     * @Date: 2018-12-21 10:49:35
     * @LastEditors: OBKoro1
     * @LastEditTime: 2018-12-21 17:06:07
     * @Description: 
     */
    ?>
Insert header comment into line 3, ** insufficient number of lines demo ** :

    <?php
    ?>/*
     * @Author: OBKoro1
     * @Github: https://github.com/OBKoro1
     * @Date: 2018-12-21 10:49:35
     * @LastEditors: OBKoro1
     * @LastEditTime: 2018-12-21 17:12:46
     * @Description: 
     */


### 4. Date field time option:

    "fileheader.configObj": {
       "createFileTime": true, // Set this to false and change to the current time the annotation was generated
     }
Header notes: ` createFileTime ` default file creation time, for this will be set to false the fields can be changed to the current annotation insertion time.

Function annotations: V3.0 function annotations also support the Date field, which generates the time when the function annotations are inserted.