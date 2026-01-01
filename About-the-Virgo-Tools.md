# Features

The Virgo Tools/IDE consists in a set of Eclipse plug-ins that allow a seamless integration between the Eclipse IDE and the Virgo Server. The tooling supports the following:

  - Bundle projects (OSGi bundles to be developed using Virgo's Bundlor tool)
  - PDE Bundle projects (OSGi bundles to be developed using Eclipse Plug-in Development Environment, PDE)
  - Maven Bundle projects (OSGi bundles developed as regular Eclipse Maven projects and using the BND Maven plug-in)
  - Par projects
  - Plan Projects
  - Web Bundles
  - Deployment to a Virgo Server in the server view (that is, deploying artefacts, starting and stopping Virgo Server from within Eclipse)

Note: support for Eclipse PDE was introduced in version 1.5 of the Virgo Tools which now allow developing OSGi bundles using PDE as long as the Java project in Eclipse is created using the the dedicated _PDE Bundle Project_ wizard provided by Virgo Tools. 
Please refer to the official documentation (available as online help within Eclipse once Virgo Tools are installed) for further details.

# Installation

## Install Eclipse

If you're not installing into an existing Eclipse, you'll need one. Due to the Virgo Tools dependency toward Eclipse PDE, it's recommended that when downloading Eclipse, you avoid the installer and rather go to _Download Packages_ and choose either _Eclipse IDE for Eclipse Committers_ or _Eclipse IDE for Enterprise Java and Web Developers_ (the latter being recommended).

### Install Virgo Tools

#### Eclipse 2025-12

There is no official release yet, but you can download a snapshot build of Virgo Tools 1.6.0 from our Jenkins CI server [here](https://ci.eclipse.org/virgo/job/VirgoTools/) which works perfectly in _Eclipse 2025-12_ .

In the Jenkins dashboard, in the left sidebar you will find pinned builds with archived update sites for different versions of Eclipse 

<img width="317" height="386" alt="image" src="https://github.com/user-attachments/assets/bc401d13-9d04-42d7-9e3e-5053f2926f0d" /> 
<img width="569" height="322" alt="image" src="https://github.com/user-attachments/assets/06d0ee7d-a2eb-428d-bfd8-d71d0487b26c" />


Please note that the package from Jenkins is an archived P2 update site, so after downloading the zip file in order to install you will have to _Help -> Install New Software... -> Add -> Archive_ and point to the downloaded file.

#### Other recent versions of Eclipse 

This repository contains a branch for many of the Eclipse 202*-** releases. Your best bet is to clone the repo, switch to branch, and from the root folder use maven to build (e.g.: mvn clean package). You will find the archived site for installation in org.eclipse.virgo.ide.site/target folder.

#### Older versions of Eclipse 

If you are forced to use an older versions of Eclipse, Virgo Tools 1.5.2 should work with Eclipse from 2019 to 2022 and you may try Virgo Tools 1.5.1 for Eclipse Luna 4.4. Eclipse Mars 4.5, Eclipse Neon 4.6, Eclipse Oxygen 4.7.

To install any of those versions open Eclipse and 

1.  Select *Help\>Install New Software..*
2.  Enter <http://download.eclipse.org/virgo/release/tooling>
3.  Select "Virgo Tools" feature in the appropriate version and click install.

<span style="color:#FF0000"><b>Note:</b> Select <i>only</i> Virgo
Tools. This is a composite site, and the other features are <i>not</i>
designed to work within the Eclipse IDE.</span>

![VirgoInstall](https://github.com/eclipse-virgo/virgo-ide/assets/1883946/4d70fa43-ef6c-447f-8a4f-9d76084c7f06)

Note that in order to install Virgo Tools on versions of Eclipse
<b>older than Eclipse SimRel 2019-6</b> in addition to the above update
sites you may have to add the following update sites to the list of
known update sites in <i>Preferences -\> Install/Updates -\> Available
Software Sites</i> and you will need to check <b>Contact all update
sites during install to find required software</b>

  - <http://download.eclipse.org/virgo/release/updatesite/3.7.2.RELEASE/>
  - <http://download.eclipse.org/tools/orbit/R-builds/R20170516192513/repository/>

## Notes

Due to the change in release frequency of the Eclipse IDE, the latest version of the Virgo Tools cannot support all versions of Eclipse. At present the intention is to provide a build/release of Virgo Tools that is built against and compatible with the latest version of Eclipse simultaneous release within few weeks from the Eclipse release date. Newer versions of Virgo Tools may work on older versions of Eclipse but this is not guaranteed.

# Virgo Server supported versions

The Virgo Tools support Virgo Server 3.5 or newer.

