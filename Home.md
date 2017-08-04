# Shared Branch Reprint Receipts
Enables the reprint of receipts for Shared Branch transactions for the Symitar Epysis core.

_Notice: This is not a plug an play solution. It is an add-on to Symitar's SHAREBRANCH.CUSTOMFORMS repgen code._

SBRR Installation Notes:

Works with any version of SHAREDBRANCH.CUSTOMFORMS that utilizes RD.SHAREDBRANCH.CUSTOMFORMS.PRO.

This breaks one of my longtime rules of not altering or overriding the procedures
in RD.SHAREDBRANCH.CUSTOMFORMS.PRO. While this doesn't fully replace RD.SHAREDBRANCH.CUSTOMFORMS.PRO,
it will override two procedures contained in Symitar's library file.

In LIB.SBRR.PRO there are two procedures that were modeled from their counterparts
in RD.SHAREDBRANCH.CUSTOMFORMS.PRO:

 * sbrrLOADRECEIPTARRAY - replaces LOADRECEIPTARRAY, called from SHAREDBRANCH.CUSTOMFORMS
   instead of LOADRECEIPTARRAY
   
 * sbrrGETNEXTLINE - replaces GETNEXTLINE, loads the receipt file and creates a backup
   file during a SB transaction, loads backup receipt file during reprint 


Manifest:
 * SBRR : Presents a list of receipts for reprint. 
          Ondemand, MUST BE RUN FROM TELLER TRAN, NOT SB.
    
 * SBRR.EOD.CLEAR : Should be part of nightly batch processing to clear out the
                    day's activity.
   - clears all files, can be run before or after closeday so long as it isn't run
     during branch hours.
      
 * LIB.SBRR.DEF : Defines variables that SBRR process is dependent upon.
   - #INCLUDE in DEFINE division of SHAREDBRANCH.CUSTOMFORMS, SBRR, SBRR.EOD.CLEAR
  
 * LIB.SBRR.PRO : Common procedures used for SBRR process
   - #INCLUDE in procedure area of SHAREDBRANCH.CUSTOMFORMS, SBRR, SBRR.EOD.CLEAR
    
 * LIB.GENERAL.DEF : Defines variables that LIB.GENERAL.PRO is dependent upon
   - #INCLUDE in DEFINE division of SHAREDBRANCH.CUSTOMFORMS, SBRR, SBRR.EOD.CLEAR
    
 * LIB.GENERAL.PRO : Common set of procedures to prevent from having to reinvent the 
                     wheel or, worse, copy and paste of code.
   - #INCLUDE in procedure area of SHAREDBRANCH.CUSTOMFORMS, SBRR, SBRR.EOD.CLEAR
      
 * SBRR.README : You are reading this file right now. No need to install this.
   
 * LIB.NULL.DEF : Defines NULL as a constant for all data types.
   - #INCLUDE in DEFINE division of SHAREDBRANCH.CUSTOMFORMS, SBRR, SBRR.EOD.CLEAR
 
Notes:
 * SHAREDBRANCH.CUSTOMFORMS must be a subroutine repgen
    - Use the directive 'SUBROUTINE DEMAND CUSTOMFORMSWINDOWS' just before setting the TARGET Record.
 * SHAREDBRANCH.CUSTOMFORMS must be a subroutine repgen
    - Use the directive 'SUBROUTINE DEMAND CUSTOMFORMSWINDOWS' just before setting the TARGET Record.
    
    - All receipt related activity must take place in the SETUP division of 
      SHAREDBRANCH.CUSTOMFORMS. Checks are not reprinted with this, so check printing
      can be done in PRINT.
      
 * Final note, all code is in native Unix format. Regular old notepad won't display
   these correctly. Use Notepad++ or another editor meant for writing code to preview
   in Windows.

