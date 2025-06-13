The Magic Lantern Digital Playprint Libraries and tools may be built using Visual Studio 2022.

These instructions build the Core Digital Playprint libraries for the Magic Lantern Studio SDK and tools.

## Table of Contents
  * [Dependencies](#dependencies)
  * [Visual Studio Build Instructions](#visual-studio-build-instructions)
    * [Digital Playprint Libraries for Mastering](#digital-playprint-libraries-for-mastering)
    * [Digital Playprint Runtime Library for Mastering Tools](#digital-playprint-runtime-library-for-mastering-tools)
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

# MSBuild Build Instructions

TBD