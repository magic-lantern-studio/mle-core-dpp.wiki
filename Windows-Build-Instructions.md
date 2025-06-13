The Magic Lantern Digital Playprint Libraries and tools may be built using Visual Studio 2022.

These instructions build the Core Digital Playprint libraries for the Magic Lantern Studio SDK and tools.

## Table of Contents
  * [Dependencies](#dependencies)
  * [Visual Studio Build Instructions](#visual-studio-build-instructions)
    * [Digital Playprint Libraries for Mastering](#digital-playprint-libraries-for-mastering)
    * [Digital Playprint Runtime Library for Mastering Tools](#digital-playprint-runtime-library-for-mastering-tools)
    * [Mastering Library and Tools](#mastering-library-and-tools)
  * [MSBuild Build Instructions](#msbuild-build-instructions)

# Dependencies

The following dependencies are required to build these libraries:

  * [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

## Digital Playprint Libraries for Mastering

These instructions build the Digital Playprint libraries for the Magic Lantern Studio tools. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc17\DPPAccess.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc15\DPPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc10\DPPAccess.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc8\DPPAccess.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalPlayprint\lib\win32\build\msvc6\DPPAccess.dsw"_ (**Obsolete**) 

The library components that are built (using **DPPAccess** project) for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DPPBase.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP Base library, Magic Lantern Studio (Release) 
_**DPPBased.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP Base library, Magic Lantern Studio (Debug) 
_**DPPType.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP Type library, Magic Lantern Studio (Release) 
_**DPPTyped.lib**_ | _"$MLE_ROOT\lib64\tools"_ |DPP Type library, Magic Lantern Studio (Debug) 
_**DPPModel.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP Model library, Magic Lantern Studio (Release) 
_**DPPModeld.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP Model library, Magic Lantern Studio (Debug) 
_**DPP.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP SDK library, Magic Lantern Studio (Release) This library contains the DPPBase.lib, DPPType.lib, DPPModel.lib Release libraries 
_**DPPd.lib**_ | _"$MLE_ROOT\lib64\tools"_ | DPP SDK library, Magic Lantern Studio (Debug) This library contains the DPPBased.lib, DPPTyped.lib, DPPModeld.lib Debug libraries

## Digital Playprint Runtime Library for Mastering Tools

These instructions explain how to build the Digital Playprint runtime component employed by the Magic Lantern Studio mastering tools. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv17\DPPRuntime.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv15\DPPRuntime.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv10\DPPRuntime.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv8\DPPRuntime.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\DigitalPlayprint\runtime\win32\build\msv6\DPPRuntime.dsw"_ (**Obsolete**) 

The library components that are built (using **playprint** and **runtime** projects) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**playprint.lib**_ | _"$MLE_ROOT\lib64\tools"_  | Magic Lantern Studio (Release) 
_**playprint.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (BRender Release - **Deprecated**)
_**playprint.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern SDK (Other Release) 
_**playprintd.lib**_ |_"$MLE_ROOT\lib64\tools"_  | Magic Lantern Studio (Debug) 
_**playprintd.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (BRender Debug - **Deprecated**) 
_**playprintd.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ |Magic Lantern SDK (Other Debug)

## Mastering Library and Tools

These instructions explain how to build the Digital Playprint library employed by the Magic Lantern Studio mastering tools. It also explains how to build the mastering tools. 

  * Visual Studio 2022 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc17\DPPMaster.sln_
  * Visual Studio 2017 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc15\DPPMaster.sln_ (**Obsolete**)
  * Visual Studio 2010 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc10\DPPMaster.sln_ (**Obsolete**)
  * Visual Studio 2005 Solution: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc8\DPPMaster.sln_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _$MLE_HOME\DigitalPlayprint\master\win32\build\msvc6\DPPMaster.dsw_ (**Obsolete**) 

  
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**DPPGen.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio Mastering Library (Release) 
_**DPPGend.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio Mastering Library (Debug) 

The executable tools that are built include 

Exectuable | Directory Location | Component
---------- | ------------------ | ---------
_**gentables.exe**_ | _"$MLE_ROOT\bin64"_ | Generates the tables (source code) for the title (Release) 
_**gengroup.exe**_ | _"$MLE_ROOT\bin64"_ | Generates the Group chunks for the DPP (Release) 
_**genscene.exe**_ | _"$MLE_ROOT\bin64"_ | Generates the Scene chunks for the DPP (Release) 
_**genmedia.exe**_ | _"$MLE_ROOT\bin64"_ | Generates the MediaRef chunks for the DPP (Release) 
_**gendppscript.exe**_ | _"$MLE_ROOT\bin64"_ | Generates a TCL script for laying out the DPP (Release) 
_**gendpp.exe**_ | _"$MLE_ROOT\bin64"_ | Generates a DPP using the TCL script (Release) 
_**genmakefile.exe**_ | _"$MLE_ROOT\bin64"_ | Generates a Makefile for the title (Release)
_**dumpgroup.exe**_ | _"$MLE_ROOT\bin64"_ | Dump the contents of a Group chunk (Release) 
_**dumpmedia.exe**_ | _"$MLE_ROOT\bin64"_ | Dump the contents of a MediaRef chunk (Release) 
_**dumpscene.exe**_ | _"$MLE_ROOT\bin64"_ | Dump the contenst of a Scene chunk (Release) 
_**dumpdpp.exe**_ | _"$MLE_ROOT\bin64"_ | Dump the contents of a Digital Playprint (Release)

# MSBuild Build Instructions

TBD