### Keyboard shortcuts fail?

[issues](https://github.com/OBKoro1/koro1FileHeader/issues/5),Usually this problem is caused by the use of shortcuts, as shown in the figure below, you can modify the shortcuts by yourself!

![](https://user-images.githubusercontent.com/24698201/47212414-acc13d80-d3ca-11e8-81e7-695fed5b270b.png)

### Automatically add header comments, some files do not automatically add?

Plug-in opens the annotation[automatically add head](https://github.com/OBKoro1/koro1FileHeader/wiki/config#2-automatically-add-file-header-comments-optional), **the default only to support [language](https://github.com/OBKoro1/koro1FileHeader/wiki/Support-language) automatically add comment** head, the reason is:

* like `.json` this type of file, the file can not add a comment

* there are some language, plug-in without support, add [comments default](https://github.com/OBKoro1/koro1FileHeader/wiki/config#custom-annotation-notation), may not be fit, can lead to problems.

But it's also optional, **will [autoAlready](https://github.com/OBKoro1/koro1FileHeader/wiki/config#autoalready-already-allows-header-comments-to-be-automatically-added-to-only-supported-languages) close, i.e. automatically add header comments to all files, the option is in your hands**.

### The Date field is not the current time?

The creation time of the plugin depends on the creation time of the file, not the time you currently generate the annotation.

The plugin provides a [configuration](https://github.com/OBKoro1/koro1FileHeader/wiki/config), can be modified to create time generated annotation for the current time.