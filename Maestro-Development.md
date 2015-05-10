This page details various development practices for consistency.

## Coding Style

The following references shall govern Maestro coding convention:

* [Yii Core Framework Coding Style](https://github.com/yiisoft/yii/wiki/Core-framework-code-style)
* [The Definitive Guide to Yii](http://www.yiiframework.com/doc/guide) (also included in the Yii framework distribution)

Basically 4 spaces per indent and replace spaces with tabs, and Unix-style EOL for all text files in the repository, unless being specifically generated on Windows (e.g. CSV file exported from Excel).

Note that the tab-vs-space rule has changed over time. Originally spaces were preferred, but Gii now generates code using tabs and the Yii [Coding Style](https://github.com/yiisoft/yii/wiki/Core-framework-code-style) indicates tabs.