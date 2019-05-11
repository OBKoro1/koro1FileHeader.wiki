# Change log

### [V3.7.0]

* new[ afterAnnotation configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/%E9%85%8D%E7%BD%AE#%E5%A4%B4%E9%83%A8%E6%B3%A8%E9%87%8A%E5%90%8E%E9%9D%A2%E6%8F%92%E5%85%A5%E5%86%85%E5%AE%B9), rear annotation is used to add configuration, the scene is similar to [issue](https://github.com/OBKoro1/koro1FileHeader/issues/32)
* repair ` Date ` and ` LastEditTime ` the sequence of the fields with the [order](https://github.com/OBKoro1/koro1FileHeader/issues/38) in the configuration (always inserted into the last)
* repair custom annotations have extra space, cannot automatically update the time [bugs](https://github.com/OBKoro1/koro1FileHeader/issues/27)
* default in ` py ` file comments add content to remove in front of the head, [need to add](https://github.com/OBKoro1/koro1FileHeader/issues/21).

### [V3.6.0]

* [Fix the bug](https://github.com/OBKoro1/koro1FileHeader/issues/23)

### [V3.5.0]

* [Add content in front of the file header comments](https://github.com/OBKoro1/koro1FileHeader/wiki/config#5-insert-content-before-the-header-comment), ` py ` file front generally want to add two lines, such as:

```
#! The/usr/bin/env python
# coding = utf-8
' ' '
@ the Author: TavisD
@ Date: 2017-10-16 13:03:37
@ LastEditors: TavisD
12:26:24 @ LastEditTime: 2019-01-11
@ the Description: the file content
' ' '
```

* special fields: ` Date `, ` LastEditTime `, ` LastEditors `, [allows the user to custom](https://github.com/OBKoro1/koro1FileHeader/wiki/config#6special-fields-allow-customization).


### [V3.4.0]

* custom language annotation, for more details, see [configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/%E9%85%8D%E7%BD%AE#%E7%94%A8%E6%88%B7%E8%87%AA%E5%AE%9A%E4%B9%89%E6%B3%A8%E9%87%8A%E7%AC%A6%E5%8F%B7), here are some guidelines:
1. **is the highest level, the configuration will cover plug-in annotation format [language](https://github.com/OBKoro1/koro1FileHeader/wiki/%E6%94%AF%E6%8C%81%E8%AF%AD%E8%A8%80)**
2. **any language/file (new language, special file), the user can set the corresponding annotation symbol**
3. There is a scene: as mentioned in [issue](https://github.com/OBKoro1/koro1FileHeader/issues/18), **some libraries will have special request for the annotation format, for its identification, library will handle**. Plug-in standard annotation format doesn't meet the demand, at this time in ` config. Language ` add a configuration.

* custom time format, two forms:
1. ` 2019-01-19 21:29:11 `
2. ` 2019-01-19 `

### [V3.3.0]

  * The new configuration [autoAlready](https://github.com/OBKoro1/koro1FileHeader/wiki/config#autoalready-already-allows-header-comments-to-be-automatically-added-to-only-supported-languages) : Open the [automatically add comment function head](https://github.com/OBKoro1/koro1FileHeader/wiki/config#2-automatically-add-file-header-comments-optional), the default only to support [language](https://github.com/OBKoro1/koro1FileHeader/wiki/config#custom-annotation-notation) file automatically add comments head .

    And this is necessary because it turns out that there are problems. Understand [configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/config#autoalready-already-allows-header-comments-to-be-automatically-added-to-only-supported-languages)

### [V3.2.0]

  * Plug-in [support according to the file suffix, comments inserted into the head counterparts](https://github.com/OBKoro1/koro1FileHeader/wiki/config#3-the-header-comments-which-line-to-insert), such as ` PHP ` :

        <?php
        // The first line need to ` <? PHP ` annotation will not take effect
        /*
         * @Author: OBKoro1
         * @Github: https://github.com/OBKoro1
         * @Date: 2018-12-21 10:49:35
         * @LastEditors: OBKoro1
         * @LastEditTime: 2018-12-21 13:12:37
         * @Description: 
         */
        ?>

  * Plugins add support ` md ` suffix file head, results are as follows:

        <!--
        * @Author: OBKoro1
        * @Github: https://github.com/OBKoro1
        * @Date: 2018-12-20 13:43:44
        * @LastEditors: OBKoro1
        * @LastEditTime: 2018-12-20 13:48:36
        * @Description: 
        -->
    I usually write ` markdown ` is more, can be used to record ` md ` creation date and modification date.

  * The plug-in supports online modification of data in the configuration, modification of the configuration, and no need to restart VsCode again!

  * Update the default configuration function annotations, ` MSG ` replaced with ` description `, such ` description ` in VsCode will highlight:

        /**
         * @description: 
         * @param {type} 
         * @return: 
         */

### [V3.1.0]

* added automatic header comment function, no longer need to worry about forgetting to add header comment to the file! To [configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/config#2-automatically-add-file-header-comments-optional) for details.

### [V3.0.0]

  * Add the symbol of custom annotation, the appearance of annotation generation is entirely under your control, please see [plug-in configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/config#plug-in-configuration) for details.

  * Header comments and function comments now **support Chinese as a comment attribute**, such as:

        "fileheader.cursorMode": {
          "Date": "Do not edit",
          "作者": "your name",
          "功能": ""
        }

  * add Date field to function annotation, set the time when this field can generate function annotation

  * fixed a bug that failed to update the last edit time when the number of lines in the file was less than 20

  * fixed a bug that the function comment could not generate on the last line

### [V2.9.0]

  * New plug-in support ` vue ` HTML file header comments, results are as follows:

        <!--
        * @Description: 
        * @Author: OBKoro1
        * @Github: https://github.com/OBKoro1
        * @Date: 2018-11-16 14:38:05
        * @LastEditors: OBKoro1
        * @LastEditTime: 2018-11-19 14:32:45
        -->

### [V2.8.0]

  * New plug-in support ` html ` HTML file header comments, results are as follows:

        <!--
        * @Description: 
        * @Author: OBKoro1
        * @Github: https://github.com/OBKoro1
        * @Date: 2018-11-16 14:38:05
        * @LastEditors: OBKoro1
        * @LastEditTime: 2018-11-19 14:32:45
        -->

### [V2.7.0]

New [WiKi](https://github.com/OBKoro1/koro1FileHeader/wiki), about plug-in every thing.

* support ` vb ` suffix file annotation, press the shortcut key detection for ` vb ` file suffix, results are as follows

        // header notes  
        '
        ' @Description: 
        ' @Author: OBKoro1
        ' @Github: https://github.com/OBKoro1
        ' @Date: 2018-11-08 11:09:02
        ' @LastEditTime: 2018-11-08 13:49:26
        '
        // function notes
        '
        ' description: 
        ' param {type} 
        ' return: 
        '
* must repair ` LastEditors ` and ` LastEditTime ` fields exist at the same time will update the last edit time bug

  Exist at the same time or used separately ` LastEditors `, ` LastEditTime ` field support to update the last edit time and final editing

* new [supports annotation format] (https://github.com/OBKoro1/koro1FileHeader/blob/master/document/supportNotes-en.md)

### [V2.6.0]

* new [FAQ readme] (https://github.com/OBKoro1/koro1FileHeader/blob/master/commonProblems-en.md)
* the last edit time under fixed part of the scenario is not updated
* for a single file, the last edit time is 6666 milliseconds from the last edit time before it is updated

### [V2.5.0]

  * Support python annotation, press the shortcut key detection in py extension file, generate ` "' ` forms of comments and function annotations file head.
  * The header comment Date field (file creation time) is changed from the current time to the file creation time

### [V2.0.0]

  * Add comment function at cursor output (usually used for function/method annotations), the same support for user-defined annotation options
  * The default configuration of the fix file header annotation is not removable, and the configuration order is not removable
  * New MAC shortcuts