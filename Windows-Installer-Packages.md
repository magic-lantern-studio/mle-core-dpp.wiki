Three installer project are available for generating MSI packages for the Windows platform.

* **dpp_wix_package**: WIX project used to build Digital Playprint MSI packages for Release and Debug library artifacts
* **master_wix_package**: WIX project used to build Digital Playprint MSI package for Release and Debug mastering tools
* **playprint_wix_package**: WIX project used to build Digital Playprint MSI package for Release and Debug runtime artifacts

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Digital Workprint libraries.

***

## Build dpp Release Package

Select the **Release** configuration in Visual Studio 2022 DPPAccess Solution. Build the package by right-clicking on the _dpp_wix_package_ Visual Studio 2022 project and selecting **Build**. The dpp Release library will be built and the artifacts will be placed into the MSI package.

The Release ***dpp_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\lib\win32\build\msvc17\dpp_wix_package\bin\x64\Release\en-US_ directory.

### Install dpp Release Package

TBD

## Build dpp Debug Package

Select the **Debug** configuration in Visual Studio 2022 DPPAccess Solution. Build the package by right-clicking on the _dpp_wix_package_ Visual Studio 2022 project and selecting **Build**. The dpp Debug library will be built and the artifacts will be placed into the MSI package.

The Debug **dpp_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\lib\win32\build\msvc17\dpp_wix_package\bin\x64\Debu\en-US_ directory.

### Install dpp Debug Package

TBD

***

## Build master Release Package

Select the **Release** configuration in Visual Studio 2022 DPPMaster Solution. Build the package by right-clicking on the _master_wix_package_ Visual Studio 2022 project and selecting **Build**. The mastering Release tools will be built and the artifacts will be placed into the MSI package.

The Release ***master_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\master\win32\build\msvc17\master_wix_package\bin\x64\Release\en-US_ directory.

### Install master Release Package

TBD

## Build master Debug Package

Select the **Debug** configuration in Visual Studio 2022 DPPMaster Solution. Build the package by right-clicking on the _master_wix_package_ Visual Studio 2022 project and selecting **Build**. The mastering Debug tools will be built and the artifacts will be placed into the MSI package.

The Debug ***master_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\master\win32\build\msvc17\master_wix_package\bin\x64\Debug\en-US_ directory.

### Install master Debug Package

TBD

***

## Build playprint Release Package

Select the **Release** configuration in Visual Studio 2022 DppPlayprint Solution. Build the package by right-clicking on the _playprint_wix_package_ Visual Studio 2022 project and selecting **Build**. The playprint Release library will be built and the artifacts will be placed into the MSI package.

The Release ***playprint_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\runtime\win32\build\msvc17\playprint_wix_package\bin\x64\Release\en-US_ directory.

### Install playprint Release Package

TBD

## Build playprint Debug Package

Select the **Debug** configuration in Visual Studio 2022 DppPlayprint Solution. Build the package by right-clicking on the _playprint_wix_package_ Visual Studio 2022 project and selecting **Build**. The playprint Debug library will be built and the artifacts will be placed into the MSI package.

The Debug ***playprint_wix_package.msi** file will be found in the _%MLE_HOME%\DigitalPlayprint\runtime\win32\build\msvc17\playprint_wix_package\bin\x64\Debug\en-US_ directory.

### Install playprint Debug Package

TBD