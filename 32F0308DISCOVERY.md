This is a workbench for testing LibSWD on 32F0308DISCOVERY..

# 32F0308DISCOVERY Setup #

## ST-LINK Setup ##

DevelKit comes with on-board debug interface (ST-LINK/V2) working in SWD only mode. This interface may be routed to the Target CPU or external Target via CN3 connector:
 * CN2 ON: CN3 connects to CPU and ST-LINK.
 * CN2 OFF: CN3 connects to ST-LINK only.

## CN3 SWD Connector ##

* 1: VDD_TARGET (VDD from application)
* 2: SWCLK (SWD clock)
* 3: GND (Ground)
* 4: SWDIO (SWD data input/output)
* 5: NRST (RESET of target MCU)
* 6: SWO (Reserved)

## JP2 (Idd) ##

JP2 can be used to measure current consumption by the Target CPU. If you do not intent to measure this current, leave JP2 ON (short-circuit).

# Resources #

* [Product Website](http://www.st.com/web/en/catalog/tools/PF259100)
* [Product User Manual / Technical Specification](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00092306.pdf)