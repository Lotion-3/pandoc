```
% pandoc -f man -t native
.if t \{\
. if \n(.g .if c \(de .if c \(fm \{\
.  ds d \(de
.\}
.\}
.if !c \(sd .ds s seconds
a
^D
[ Para [ Str "a" ] ]
```
