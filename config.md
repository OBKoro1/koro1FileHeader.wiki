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

### Custom annotation notation

#### User-defined comment symbol

**Language notes on custom annotation form**:
 
1.  **is the highest level, the configuration will cover plug-in annotation format [language](https://github.com/OBKoro1/koro1FileHeader/wiki/%E6%94%AF%E6%8C%81%E8%AF%AD%E8%A8%80)**
2. **any language/file (new language, special file), the user can set the corresponding annotation symbol, as long as the format in the chestnut is the same as above**.
3. There is a scene: as mentioned in [issue](https://github.com/OBKoro1/koro1FileHeader/issues/18),  **some libraries will have special request for the annotation format, for its identification, library will handle**. Plug-in standard annotation format doesn't meet the demand, at this time in ` config. Language ` add a configuration.

```js
/ / set
"fileheader.configObj": {
    "language": {
        "languagetest": {
            "head": "/$$",
            "middle": " $ @",
            "end": " $/"
        },
        "java": {
            "head": "/**",
            "middle": " * @",
            "end": " */"
        }
    },
}
```
**language setting**:

1. `language` the following attributes can be a file suffix, also can be language types, such as ` test.js `, ` js ` is file suffix, ` javascript ` is language types.
2. It is recommended to use the file suffix for setting, which is less prone to errors.

**comment result of the above Settings** :

` test. Languagetest ` file matching set of ` languagetest ` options:

```js
/$$
 $ @Author: OBKoro1
 $ @Github: https://github.com/OBKoro1
 $ @Date: 2019-01-19
 $ @LastEditors: OBKoro1
 $ @LastEditTime: 2019-01-19
 $ @Description: 头部注释
 $/
/$$
 $ @description: 函数注释
 $ @param {type} 
 $ @return: 
 $/
```
Cover the plugin's own ` Java ` file formats:

```js
/**
 * @description: 插件中是/*开头，这里设置成/**
 * @param {type} 
 * @return: 
 */
```

#### Default comment form:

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
     * @Description: head annotation
     */
    /*
     * @description: 
     * @param {type} 
     * @return: function annotation
     */

**configuration rules** :

Plug-in priority matching ` config. Language ` (users to set a custom symbol), and then match the plug-in [supported language](https://github.com/OBKoro1/koro1FileHeader/wiki/%E6%94%AF%E6%8C%81%E8%AF%AD%E8%A8%80), not when matching has supported languages, and ` use ` option to true, will use this configuration.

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

#### Current time/file creation time:

    "fileheader.configObj": {
       "createFileTime": true, // Set this to false and change to the current time the annotation was generated
     }
Header notes: ` createFileTime ` default file creation time, for this will be set to false the fields can be changed to the current annotation insertion time.

Function annotations: V3.0 function annotations also support the Date field, which generates the time when the function annotations are inserted.

#### Accurate to date:

``` js
"Fileheader. ConfigObj" : {
"TimeNoDetail ": false, // true to date
}
```
Set to false:

```js
* @ Date: 2019-01-19 21:29:11
```
Set to true:

```js
* @ Date: 2019-01-19
```


### 5. Insert content before the header comment：

```js
"fileheader.configObj": {
  "beforeAnnotation": {
    "py": "#!/usr/bin/env python\n# coding=UTF-8" // Py file default, can be modified
  }
}
```

** rule**：

1. **Fill in the corresponding file suffix**, such as ` py `.
2. To add the contents of the write directly into, newline ` \ n `

As these two [issue](https://github.com/OBKoro1/koro1FileHeader/issues/17) and [issue](https://github.com/OBKoro1/koro1FileHeader/issues/21)  referred to in the , ` python ` file head needs to be similar to the following two line necessary contents.

The above Settings, and finally in ` test.py` file according to the head annotation is the effect of the shortcut appears:

```
#!/usr/bin/env python
# coding=UTF-8
'''
@Author: OBKoro1
@Date: 2019-02-18 13:03:37
@LastEditors: OBKoro1
@LastEditTime: 2019-02-19 12:26:24
'''
```

### 6.Special fields allow customization

At present there are three special fields in the plug-in: ` Date `, ` LastEditTime `, ` LastEditors `

Similar ` Date ` fields, have their own defined fields in static blog (such as: ` updated_at `), not ` Date `.

```js
  "fileheader.customMade":{
    "Author": "OBKoro1",
    "Date": "Do not edit",
    "LastEditTime": "Do not edit",
    "LastEditors": "Do not edit"
  },
"fileheader.configObj": {
  "specialOptions":{
    "Date": "since",
    "LastEditTime": "lastTime",
    "LastEditors": "LastAuthor"
  }
}
```

1. Default to null object, that is, do not change the special field.
2. You can set only one field, or both.
3. When you change the special fields, the comments and plug-ins that use the old special fields have been processed and can be eaten safely.
4. **note**: if **is used by the team, team members are required to modify**. Otherwise, the last edit time/last editor will not be updated automatically, and the new special field will not be detected if the last edit time/last editor is opened. As a result, the plug-in will automatically add header comments.

The end result is:

```js
/*
 * @Author: OBKoro1
 * @LastAuthor: OBKoro1
 * @since: 2018-12-24 12:45:58
 * @lastTime: 2019-02-19 13:59:35
 */
```
