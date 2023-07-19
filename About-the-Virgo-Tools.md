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

If you're not installing into an existing Eclipse, you'll need one. Due to the Virgo Tools dependency toward Eclipse PDE, it's recommended that when downloading Eclipse, you avoid the installer and rather go to _Download Packages_ and choose either _Eclipse IDE for Eclipse Committers_ or _Eclipse IDE for Enterprise Java and Web Developers_ .

### Install Virgo Tools

#### Eclipse 2023-03 or higher

There is no official release yet, but you can download a snapshot build of Virgo Tools 1.6.0 from our Jenkins CI server [here](https://ci.eclipse.org/virgo/job/VirgoTools/) which works perfectly in _Eclipse 2023-03_ and _Eclipse 2023-06_.

Please note that the package from Jenkins is an archived P2 site, so after downloading the zip file in order to install you will have to _Help -> Install New Software... -> Add -> Archive_ and point to the downloaded file.


#### Older versions of Eclipse 

If you are forced to use an older versions of Eclipse, Virgo Tools 1.5.2 should work with Eclipse from 2019 to 2022 and you may try Virgo Tools 1.5.1 for Eclipse Luna 4.4. Eclipse Mars 4.5, Eclipse Neon 4.6, Eclipse Oxygen 4.7.

To install any of those versions open Eclipse and 

1.  Select *Help\>Install New Software..*
2.  Enter <http://download.eclipse.org/virgo/release/tooling>
3.  Select "Virgo Tools" feature in the appropriate version and click install.

<span style="color:#FF0000"><b>Note:</b> Select <i>only</i> Virgo
Tools. This is a composite site, and the other features are <i>not</i>
designed to work within the Eclipse IDE.</span>

![VirgoInstall.png](VirgoInstall.png "VirgoInstall.png")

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

## Server Versions

The Virgo Tools support Virgo Server 3.5 or newer.

## FAQ

  - **How do I turn on (or turn off) automatic Manifest generation?
    (Bundlor)**

Bundlor is not used by default, you must create you own template file
and then turn on incremental manifest generation. Right-click your Virgo
project, select the Virgo subcategory from the context menu and select
Enable (or Disable) Incremental Generation of MANIFEST.MF File. You can
also modify this setting from the Overview page of the Bundle Manifest
Editor, under the Bundle Actions section.

  - **Sometimes I'd like to automatically update my Manifest without
    having to turn on the automatic Manifest setting. How can I do
    this?**

Right-click your Virgo project, select the Virgo subcategory from the
context menu and select Run Generation of MANIFEST.MF File. This command
has a keybinding that you may customize through Eclipse's Keys
preferences. You can also perform an automatic update of the Manifest
from the Overview page of the Bundle Manifest Editor, under the Bundle
Actions section.

  - **Automatic Manifest generation doesn't appear to be picking up
    changes to my source files.**

Sometimes Manifest generation may behave differently depending on
whether the tools are configured to scan source folders or to scan
output folders. To modify this setting right-click your Virgo project,
select Properties and select the Virgo -\> Manifest Generation
subcategory. If Manifest generation isn't working correctly for you,
uncheck the "Scan output folders instead of source folders to generate
MANIFEST.MF" setting and re-run the Manifest generation. If your
Manifest is not being properly generated under either setting, please
file a bug.

[image:virgo-manifest-generation.png](image:virgo-manifest-generation.png "wikilink")

  - **My Virgo project is validating its dependencies against the wrong
    Virgo runtime\! How do I manage server runtimes for my Virgo
    projects?**

If you've deployed your Virgo projects to multiple Virgo runtimes the
tools will associate the project with each runtime, but will only
validate against one runtime. In order to manage which Virgo runtime
your bundle dependencies are validated against, right-click on the
project, select Properties and select the Targeted Runtimes category.
From this dialog you can give priority to a particular Virgo runtime.

[image:virgo-targeted-runtimes.png](image:virgo-targeted-runtimes.png "wikilink")

  - **How do I deploy a Plan with the Virgo tools?**

Deploying a Plan works much the same way as deploying a Bundle or PAR
from the tools. Unfortunately, the tools only handle Plan deployment
correctly when the Plan refers to items already in Virgo's watched
repository directories. If you try to deploy a Plan that references a
project in the Eclipse workspace, the tools will fail. One workaround is
to copy your workspace bundle(s) into repository/usr or some other
watched repository directory. A discussion of this bug and other
workarounds is available at
<https://bugs.eclipse.org/bugs/show_bug.cgi?id=379765>

  - **How do I create a Web Application Bundle?**

To create a web application bundle choose to create a normal bundle
project, but on the Bundle Content panel select the additional property
entitled "Web Application Bundle". On the Bundle Properties panel enter
a suitable context path for the application as the Web-ContextPath.

  - **How do I export a Web Application Bundle (WAB)? Export -\> Bundle
    Project produces an incorrect product.**

To export a WAB invoke Export -\> Web -\> WAR File

  - **Virgo Jetty Server (VJS) does not start up correctly and I see a
    503 error when I go to <http://localhost:8080/admin>**

This can happen after starting VJS clean because VJS is looking for a
directory at $KERNEL_HOME/work/tmp but no tmp directory exists. A
workaround is to start VJS from the command line without the -clean
command, which will create the tmp directory. VJS can then be used from
the tools. This bug and workaround are documented at
<https://bugs.eclipse.org/bugs/show_bug.cgi?id=384288>

  - **Can I get a deeper look into the state of the server from the
    Virgo Tools?**

Yes\! If you double-click a Virgo server runtime in the Servers view,
you'll open up the server editor, with several pages of information. The
Repository, Bundle Overview, Bundle Dependency Graph, and Server Console
pages all give valuable insight into the state of the server. The Virgo
perspective also provides several views into the Virgo Repository, Virgo
Properties and Virgo Logs. See the Virgo Tooling Guide for more
information.

  - **I want to install Virgo Tools. Should I install all of this neat
    looking stuff under Virgo Add-ons?**

We really don't recommend doing so (see
[\#Install_Virgo](#Install_Virgo "wikilink")). Select only Virgo
Tooling and Eclipse will take care of installing anything the tooling
relies on.

  - **Can I use the Virgo Tools with traditional PDE/Equinox Bundles?**

Yes, starting from 1.5+ Virgo Tools natively support PDE. Please refer
to the documentation for details.

[Category:Virgo](Category:Virgo "wikilink")
[Category:EclipseRT](Category:EclipseRT "wikilink")