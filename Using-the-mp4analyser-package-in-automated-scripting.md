This repo hosts a complete MP4 analyser application. The application is split into 2 parts:

1. An MP4 file parser, that inspects an MP4 file and produces as its output, a nested Python dictionary that describes the box or atom structure of the file and the data values within those boxes. This is the mp4analyser package.
2. A TKinter GUI Front-End that allows the end user to navigate round the box structure and view data values as desired. 

There is only a loose-coupling between the 2 parts and it is quite possible to consider applications where only the mp4analyser package is needed. For example, an automated script that can check multiple files in a directory and determine whether they are a valid iso bmff.

