## Description

This Wiki will contain updates on MATE. Think of if more of a change log to quickly see what functionality has been updated/changed as it relates to the mate.ps1 script. Will also contain other nuggets of misc. information.

## Changes

- 12/13/2018 - MATE v1.1
  - Numerous updates completed to increase the functionality and efficiency of the script
  - PowerShell executor can run both command line and .ps1 script files from within the test
  - Logging of the techniques are now captured in a specific executor logfile;
    - commandline.txt <-- All techniques invoked from the command line (cmd.exe)
    - powershell.txt <-- All techniques invoked from PowerShell (cmdline and/or ps1 script)

- 03/06/2019 - MATE v2.0
  - Certain test now allow for user input which provides flexibility and better aligns with Atomic Red Team tests
    - Test that allow for user input are marked with #{...}

## Misc. Information

- '<user dir' <-- used as a place holder within cmdline and scripts. Update based on your test location