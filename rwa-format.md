RWA package format
==================

**RWABuilder** generates a package for RWizard applications, which includes at least the application itself, its PDF and graphic files, the compressed source code and windows binaries (*.zip and *.tar.gz files).

The *rwa* package is a Zip file, which at least includes a manifest file in its root folder, and the *Applications* folder in which the xml for the application's menu is stored. Optionally, you can also find the *Src* folder which holds the packaged file of the source code in tgz format, the *WinBin* which stores Windows binaries in Zip format; the *Graph* folder in which the associated image files are stored, and the *Pdf* folder in which all manual files are stored.

Say that you create the *app1* application, in which the *manual.pdf* file is referenced, and the source code file is *app1.zip*. In that case, **RWABuilder** will create a *app1.rwa* file with the following internal Zip structure:

```
    manifest
    Applications/
        app1.xml
    Pdf/
        manual.pdf
    Src/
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
Src: Src/app1.zip
```

The manifest is composed by lines which are separated by a tag, a colon (':'), and a value. The **name** tag holds the general name of the application. The **UUID** tag shows the universal unique identifier for this package. The **Time** tag indicates the date and time (ISO-8601) in which the package was created. The **App** tag holds the location of the application file (all paths are local). Several optional **Pdf** tags hold the PDF files inside the **Pdf** directory, as well as any number of optional **Grf** tags indicates the image files needed in the package.

