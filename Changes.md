March 19, 2020
* Installed RPF 1.8.0.
* change system id to L220 using using ~TSO on ~SYS1.PARMLIB(~SMFPRM00)

April 15, 2014
* installed ASSIST. JCL in jobs/assist

April 12, 2014
* installed DISKMAPA program. JCL in jobs directory.

February 14, 2014
* installed REVIEW 44.2 (jcl in herc01.test.cntl(review44). Installed from a 3350 created with dasdload and the review .xmi files.

Februaary 5, 2014
* installed GDGCOPY (HERC01.TEST.CNTL(GDGCOPY$)
* get working SMFFRMT and SMFFRMtG into WEGSCD.TEST.CNTL.

January 22, 2014
* backed out to Janary 9 shadow backups, hence overstrikes below
* change system id to W220 using ~TSO on ~SYS1.PARMLIB(~SMFPRM00)
* compiled MAPDISK to ~SYS2.LINKLIB
* change PARMTZ to 5 hours
* made backup of shadow
* added IMON to ~SYS2.PROCLIB (so can do {{{S IMON,D00}}} to get dedicated IMON on a 3270)

January 14, 2014
* added 3270s to herc config (D00.7, name IM).

January 13, 2014
* --played with flowerboxes.--

January 10, 2014
* --bump jes2 numrdrs from 1 to 2, define ~READER2 as drained--

January 9, 2014
* added device 023 (rje80) and 024 (rje3780) to herc config
* --add ~LINE2, ~RMT2, and R2* devices to ~JES2PARM usig TSO, did cold start.--

July 3, 2013
* Built listpds (custom/listpds$.jcl)
* Installed and tested gothic (jobs and output in custom/)

June 28, 2013
* install REVIEW Beta 44. See rfe/ directory.
* Disable S ~MF1 in ~SYS1.~JES2PARM(~JES2PARM)
* Turn off S JRP (modify ~SYS1.UMODSRC(IEECVXIT), submit ~SYS1.UMODCTL(~ZUM0003)), output in custom/
* Set VTAM shutdown timer to 1s (custom/fixvtam.jcl; from ~MVS380 1.2)
* Add wegscd via sys2.jcllib(adduser) and touch modified PDS members, output is in custom

June 27, 2013
* add SYSCPK (May 8, 2013 version) to system @ 247. Tests run:
** SYSCPK tests: Test.WATFIV, Test.Pascal. and Test.All (ALGOL, COBOL, FORTRAN, PLI, RPG, Sort)
** 99bottles run (ALGOL F, ASM, COBOL, PLI)
* change &PRIDCT=1 to &PRIDCT=33 in ~SYS1.~JES2PARM(~JES2PARM) ''should have done this early so that I would have good listings from other work''
* take backup

June 25, 2013
* lay down ~TK3UPD (October 2009)
* lay down ~TK3UPD.needed.extras.v1r1m3.zip
* move base dasd and shadow files to shadow,original (13a 13b 13c 138 139 700 711 710), then use dasdcopy to make new base dasd files for those volumes
* update Disks.basic.conf to reflect use of shadow files 
* ipl, jes2 cold start
* change TSO name to TSO 3270 in ~TK3UPD.MVS.conf
* used TSO to modify sys1.parmlib(parmtz)
* used TSO to modify system id (sys1.parmlib(smfprm00)), do a jes2 cold start
* brought CBT volumes over from mvs38j (tk3), edited Disks.basic.conf. fixed some typos around the SMP volume defs in the configuration.