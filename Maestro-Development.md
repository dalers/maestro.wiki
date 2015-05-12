Various development practices are documented here for consistency.

First Order Objects
===================

* Part (aka configuration item, or CI)
* Stock (aka stock item, serial number, lot or batch)
* Project
* Issue

PDF Document Creation
=====================

PDF documents are generated using [http://www.yiiframework.com/extension/pdf/ Yii-PDF] with [http://html2pdf.fr/en/default HTML2PDF] ([http://sourceforge.net/projects/phphtml2pdf HTML2PDF Sourceforge project]). Compared to other solutions, this combination was chosen because of:

* Licensing. Yii-PDF is BSD, HTML2PDF (and underlying TCPDF library for PHP5) are LGPL.
* Project goals. HTML2PDF goals are closer to Maestro's needs. From the HTML2PDF website, "This library has been designed to handle mainly TABLE intertwined to generate invoices delivery, and other official documents").
* Simple cross-platform operation compared to other solutions.

CSV Document Creation
=====================

CSV documents are created using [ECSVExport](http://www.yiiframework.com/extension/csvexport).

Coding Style
============

The following references define Maestro coding conventions:

* [Yii Core Framework Coding Style](https://github.com/yiisoft/yii/wiki/Core-framework-code-style)
* [The Definitive Guide to Yii](http://www.yiiframework.com/doc/guide) (also included in the Yii framework distribution)

Basically 4 spaces per indent and replace spaces with tabs, and Unix-style EOL for all text files in the repository, unless being specifically generated on Windows (e.g. CSV file exported from Excel).

Note that the tab-vs-space rule has changed over time. Originally spaces were preferred, but Gii now generates code using tabs and the Yii [Coding Style](https://github.com/yiisoft/yii/wiki/Core-framework-code-style) indicates tabs.