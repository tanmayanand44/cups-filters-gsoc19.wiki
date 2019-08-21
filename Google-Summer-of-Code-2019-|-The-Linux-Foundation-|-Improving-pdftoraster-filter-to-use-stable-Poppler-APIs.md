# Introduction

![image](https://user-images.githubusercontent.com/12633577/43990730-2fff620a-9d7d-11e8-98a3-b746ebfa6812.png)

This repository is a part of the project **[Improve the pdftoraster filter](https://summerofcode.withgoogle.com/dashboard/project/6585635383541760)** done during the **[Google Summer of Code Program](https://summerofcode.withgoogle.com), 2019** under the mentorship of **[The Linux Foundation](https://www.linuxfoundation.org/)** as the mentoring organization.

# About Me

I am Tanmay Anand, and I am an pre-final year student of [Indian Institute of Technology, Kanpur](https://iitk.ac.in). This is my first time of taking part in the Google Summer of Code Program.

# Mentors

1. **Sahil Arora**: Sahil is an alumnus of IIT Mandi. He has made great contributions to The Linux Foundations and was part of GSoC 17 and 18 under The Linux Foundation and has extensively worked on bannnertopdf and PCLm support for cups-filters. He is currently Analyst at [Goldman Sachs](https://www.goldmansachs.com/).

  - Contact: sahilarora.535 [at] gmail [dot] com
  - Github: <https://github.com/sahilarora535>

1. **Till Kamppeter**: Till Kamppeter was invited in 2006 to work for the Free Standards Group (now [The Linux Foundation](https://www.linuxfoundation.org/)) merging <http://linuxprinting.org> into [OpenPrinting](http://openprinting.org/) and leading the OpenPrinting project full time. With OpenPrinting, he leads the development of new printing architectures, technologies, printing infrastructure, and interface standards for Linux and Unix-style operating systems. For this, he is in contact with the leading printer manufacturers, all relevant free software projects, and the distribution vendors.
Till is also a distinguished [Linux Foundation Fellow](https://www.linuxfoundation.org/about/linux-foundation-fellows/). 
 
  - Contact: till [dot] kamppeter [at] gmail [dot] com
  - Github: <https://github.com/tillkamppeter>



# Acknowledgements

I would like to express my sincere vote of thanks to my mentors, Sahil and Till, for being extremely supportive throughout the project. I would like to express my gratitide to **Aveek Basu** (basu [dot] aveek [at] gmail [dot] com), who found me this year during the Google Summer of Code selections, and for selecting me to contribute to such great projects.

# About CUPS and CUPS-FILTERS

[CUPS](https://www.cups.org/) is the standards-based, open source printing system developed by Apple Inc. for macOS® and other UNIX®-like operating systems. CUPS uses the Internet Printing Protocol (IPP) to support printing to local and network printers. CUPS is the primary printing software. CUPS-FILTERS is a software which is shipped with CUPS on non-MAC-OS operating systems and is mainly responsible for, as the name suggests, filtering the data that goes to the printer, for example converting the print file to a format supported by the printer, getting [IPP](https://en.wikipedia.org/wiki/Internet_Printing_Protocol) attributes from the printer, etc.

# About the project

## Problem

Previously, pdftoraster uses the Poppler libraries which are unstable and change their function definition after updates due to which there are building and installation errors. The most plausible solution to overcome this problem is to instead of directly using the unstable internal APIs we can use stable APIs and rewrite any functionality which isn't even in stable APIs. I created a repository specifically for testing pdftoraster, and you can find it here: [@tanmayanand44/Automated_conversion_pdftoraster_tests](https://github.com/tanmayanand44/Automated_conversion_pdftoraster_tests).

[`pdftoraster`](https://github.com/OpenPrinting/cups-filters/blob/master/filter/pdftoraster.cxx), as the name suggests, is the filter which is part of the [cups-filter](https://github.com/openprinting/cups-filters) source, responsible for converting pdf to raster data format.

When the `pdftoraster` filter was originally written, it used XPDF APIs of [Poppler](https://poppler.freedesktop.org/). However, those APIs were unsupported in the recent versions of [Poppler](https://poppler.freedesktop.org/) and completely removed from [Poppler's](https://poppler.freedesktop.org/) source code. This affected `cups-filters` repository since `pdftoraster` filter was now unable to build or be used by anyone in any operating system. This also affected `cups-filters` as a whole, because it was unable to build. Hence, it was very important to find a solution to this problem.

## Solution

The solution which was approached was to replace all the functionalities of `pdftoraster` which used Poppler unstable APIs with [stable libraries](https://poppler.freedesktop.org/api/cpp/annotated.html)

# How does it impact
Since we now use stable APIs of poppler, there are no build errors regarding missing functions, definitions changes, etc. whenever poppler is updated.

# Challenges

Firstly, it took me a lot of time to understand the huge codebase. Then when I was almost complete, I realized there were color spaces issues which lead to segmentation faults. Also, there were issues relating to page size rendering and margins. 

# Achievements

With all these, we are able to correctly replicate all the required functionalities of `pdftoraster`, at the same time eliminating unstable Poppler APIs from its source. The code has been merged in the [master branch of `cups-filters`](https://github.com/OpenPrinting/cups-filters) and will be released first as a long-standing improvement fix in **Ubuntu 19.10 Eoan Ermine**.

# Code Links

## Issues resolved:

1. [pdftoraster uses non-public/internal APIs of Poppler #9](https://github.com/OpenPrinting/cups-filters/issues/9)
2. [pdftoraster: New version segfaults on imagetopdf output #131](https://github.com/OpenPrinting/cups-filters/issues/131)
3. [Graceful/Consistent handling of zero-page jobs #117](https://github.com/OpenPrinting/cups-filters/issues/117)

## Pull requests created:

1. [Integration of Stable API of poppler #125](https://github.com/OpenPrinting/cups-filters/pull/125)
2. [Added handling of zero page input and minor code quality improvement #127](https://github.com/OpenPrinting/cups-filters/pull/127)
1. [Added antialiasing for better raster images #129](https://github.com/OpenPrinting/cups-filters/pull/129)
1. [Fixes offset issues leading to segmentation faults in pdftoraster #132](https://github.com/OpenPrinting/cups-filters/pull/132)
1. [Fixes crashing of imagetopdf when ppd is not provided #133](https://github.com/OpenPrinting/cups-filters/pull/133)

## Commits:

All the commits can be found in the pull request. Here is the list of commits which are present in the pull-request:

1. [Integration of Stable api's of poppler](https://github.com/OpenPrinting/cups-filters/commit/93e5f7be7d8a6d47b3d1a516b4ea765bbee77b3d)
2. [Added output message prefixes](https://github.com/OpenPrinting/cups-filters/commit/d11397ceb8e0640e55857402a8929e33f564125a)
3. [Minor poppler page enum fix](https://github.com/OpenPrinting/cups-filters/commit/e4cb2ccb76ad0209d7c55a1f8da9c1c516e10f25)
4. [Fixed compile warnings](https://github.com/OpenPrinting/cups-filters/commit/e83a3d7ca6fdddf40f03ebcd060769bbd97b0808)
5. [Added support for cmy and rgbw pdftoraster conversions](https://github.com/OpenPrinting/cups-filters/commit/c78c320a4a5373fc70e35b85bd03517e903e7077)
6. [COPYING: Updated copyright information](https://github.com/OpenPrinting/cups-filters/commit/05c74aef140360f08e904ebf6feddfd1543e3c37)
7. [Added handling of zero page input and minor code quality improvement](https://github.com/OpenPrinting/cups-filters/commit/656d5141a17237bac0882ed847225558c3d75de4)
8. [Added antialiasing for better raster images](https://github.com/OpenPrinting/cups-filters/commit/fa5507e3ae6a505c2020a777febf9785615cb813)
9. [Fixes offset issues leading to segmentation faults](https://github.com/OpenPrinting/cups-filters/commit/a082eebdf388e75fb3bb4f56384080f50d7db776)
10. [Fixes crashing of imagetopdf when ppd is not provided](https://github.com/OpenPrinting/cups-filters/commit/04bf36d1296a0fecac592a36acb0cfb1da6dce50)

## Additional Tasks
With great support from my mentors, I was able to finish my official project before the timeline and therefore was assigned additional tasks.
1. Bug fixes in imagetopdf
2. GTK3+ Adaptor Backend: This project is a continuation from last year GSoC [work](https://github.com/ayush268/cpdb-gtk3-adaptor-backend). I am currently working on this and will able to finish this soon.

# Footnotes

## cups-filters
cups-filters got split out of CUPS for CUPS version 1.6.x, containing the filters and backends which Apple does not need for Mac OS X and therefore did not want to maintain anymore. [Till Kamppeter](https://github.com/tillkamppeter) had overtaken this part as an OpenPrinting project named cups-filters. He added cups-browsed as CUPS itself did not automatically make remote CUPS queues available locally anymore. He also took maintainership on all CUPS features which Apple has given up. With the time, cups-filters got improved cups-filters, especially switched to a PDF-based printing workflow, added legacy CUPS broadcasting/browsing, sophisticated filtering of remote printers, auto setup of remote IPP printers, driverless printing, etc., and all the time kept it compatible with new CUPS features.