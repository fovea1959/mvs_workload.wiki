| Cmd | Descripption |
| --- | --- |
|P BSPPILOT<br>F BSPPILOT,STOP<br>F BSPPILOT,END|These commands will gracefully terminate the MVS autopilot and disable WTO(R) processing|
|F BSPPILOT,SHUTDOWN|will initiate the MVS shutdown processing. A script in SYS1.PARMLIB(SHUTDOWN) will be used to run operator commands for the shutdown sequence|
|F BSPPILOT,SHUTFAST|Same as above, except that the operator will not be asked for confirmation of the shutdown request first, and the system will not wait as long for initiating the shutdown sequence|
|F BSPPILOT,SHUTNOW|Immediate shutdown of the system. No grace period whatever.|
|F BSPPILOT,SHUTCANC|Will cancel the shutdown sequence that was initiated via the SHUTDOWN or SHUTFAST modify command|
|F BSPPILOT,CAT|Shows the splash screen|
|F BSPPILOT,COOKIE|Gives you a byte from the fortune cookies|
|F BSPPILOT,SETPF|Invokes BSPSETPF program to set MVS console function keys. See the BSPFSETPF documentation for more information|
|F BSPPILOT,LISTAPF<br>F BSPPILOT,APFLIST|Invokes BSPAPFLS to list the APF priviledged data sets. See the BSPAPFLS documentation for more information|
|F BSPPILOT,TEST|Issues a WTOR and a WTO that can be used in play testing the autooperator|
|F BSPPILOT,SCRIPT=sss<br>F BSPPILOT,RUN=sss|This runs the script sss from the PDS that is in the SCRIPTS DDNAME of the BSPPILOT proc. If there is no SCRIPTS DD name SYS1.PARMLIB will be used. See the BSPRUNSC documentation for more information.|