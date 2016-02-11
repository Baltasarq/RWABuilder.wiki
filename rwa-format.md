RWA package format
==================

**RWABuilder** generates a package for RWizard applications, which includes at least the application itself, its PDF and graphic files, the compressed source code and windows binaries (*.tar.gz files and *.zip, respectively).

The *rwa* package is a Zip file, which at least includes a manifest file in its root folder, and the *Applications/* folder in which the xml for the application's menu is stored. Optionally, you can also find the *Other/* folder which optinally holds the packaged file of the source code in tgz format, the Windows binaries in Zip format, and the list of required packages in text format; the *Graph/* folder in which the associated image files are stored, and the *Pdf/* folder in which all manual files are stored.

Say that you create the *app1* application, in which the *manual.pdf* file is referenced, and the windows binary package file is *app1.zip*. In that case, **RWABuilder** will create a *app1.rwa* file with the following internal Zip structure:

```
    manifest
    Applications/
        app1.xml
    Pdf/
        manual.pdf
    Other/
        app1.zip
```

Manifest format
---------------
The manifest format supports comment lines, which starts with char '#'. Comment lines and empty lines can be safely ignored. An example, following the case above, is below.

```
# RWABuilder
# RWizard packaged app

Name: app1
App: Applications/app1.xml
UUID: 484fd06b-2a5b-4cd4-97a4-09958e078b2d
Time: 2015-05-29T11:17:06+02:00
Pdf: Pdf/manual.pdf
WinBin: Other/app1.zip
```

The manifest is composed by lines which are separated by a tag, a colon (':'), and a value. The **name** tag holds the general name of the application. The **UUID** tag shows the universal unique identifier for this package. The **Time** tag indicates the date and time (ISO-8601) in which the package was created. The **App** tag holds the location of the application file (all paths are local). Several optional **Pdf** tags hold the PDF files inside the **Pdf** directory, as well as any number of optional **Grf** tags indicates the image files needed in the package. Finally, **WinBin** marks the presence of the windows binary Zip package file, **Src** the source code in tar.gz format, and **ReqPacks** a list of required packages in a text (*.txt) file.

The minimum package
-------------------
The minimum package has a manifest file and an XML file under *Applications/*.

```
    manifest
    Applications/
        app0.xml
```

The manifest file would therefore be:

```
# RWABuilder
# RWizard packaged app

Name: app0
App: Applications/app0.xml
UUID: e2233310-6a3e-4703-990b-20bbad498316
Time: 2015-05-29T11:17:06+02:00
```
