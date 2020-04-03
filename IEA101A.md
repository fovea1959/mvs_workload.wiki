Looks like you can override anything in IEASYSnn [http://hansen-family.com/mvs/IEASYS00.htm](http://hansen-family.com/mvs/IEASYS00.htm)


# add a different IEASYSnn after IEASYS00.
R 00,SYSP=99. You also need to have created IEASYS99 in SYS1.PARMLIB.

# create new LPA
R 00,CLPA