```
% pandoc -f man -t native
.ig
Permission is granted to process this file through troff.
..
a
.ig xx
b
.xx
c
.if \n(zZ=1 .ig zZ
d
.zZ
^D
[ Para [ Str "a" , Space , Str "c" , Space , Str "d" ] ]
```
