# AutoBOM

AutoBOM turns the BOM exports of a job into one Excel cut list. It picks out
the sheet aluminum, multiplies out the quantities, groups the parts by
thickness and by whether they fit the machine, and writes a sorted workbook.
Next to it, it saves the parts lists that AutoNest reads. The same files in
always give the same workbook and lists out.

This page holds the download and how to use it. Nothing else is published
here.

## Download

**[AutoBOM.exe](https://github.com/burntbysam/AutoBOM-releases/releases/download/windows-latest-build/AutoBOM.exe)**
(Windows, one file). The [release page](https://github.com/burntbysam/AutoBOM-releases/releases/tag/windows-latest-build)
lists its version, size and SHA-256.

There is nothing to install and no admin rights are needed. Put the file
anywhere and run it.

The first time, Windows shows "Windows protected your PC", because the file
is not code-signed. Click **More info**, then **Run anyway**.

## Making a workbook

1. Open AutoBOM.exe.
2. Drop the bus section BOMs (such as `1234-01101-I.csv`) into the left list
   and the indented lists (such as `IL-1234-011.csv`) into the right one.
   **Add files...** works too. Dropping a folder on a list adds every CSV in
   it to that list, so keep the two kinds apart. AutoNest lists from an earlier
   run are not added.
3. Press the **Process** button.
4. If the files do not agree with each other, a **REVIEW REQUIRED** window says
   why. Nothing is written until you add the missing files or choose to
   continue.
5. Pick where to save. The suggested name is `<job> BOM Quantities.xlsx` when
   every BOM is of one job. The AutoNest lists go in the same folder.

Read the log at the bottom after each run. It lists the sheet aluminum rows
that could not be read, the ones left out on purpose, and the ones whose sheet
size was missing and had to be assumed. Rows that are not sheet aluminum are
left out without a line.

The log also names two things to check:

- **200-series parts** (such as `1234-200-I`) are not counted: not in the
  workbook, not on a list. Ground bars are not punched, and sheet ones, such as
  bellows collars and straps, are made with AutoFlat. The log gives the quantity
  and description of each, so you can see that no sheet one was missed.
- **Another thickness.** 300-series and JB parts are counted as 1/8". When the
  indented list names another thickness for one, the log says so. Check the
  drawing.

### The same file twice

A BOM or an indented list with the same name as one already loaded does not
count double. If the contents are the same, the second one is not added and the
log says so. If they differ, AutoBOM shows both folders and asks which one is
right. Indented lists with different names all count.

## AutoNest lists

Every run also saves one parts list per thickness, such as `1234 0.125.csv`
and `1234 0.1875.csv`. Each has the part numbers and the quantities for the
whole job:

```
part,quantity
1234-1101-1,2
JB-1000-06,3
```

AutoNest finds a part's DXF by its name, so the DXF of the first line has to
be `1234-1101-1.dxf`. A thickness with no parts gets no list.

Some parts are in the workbook but not on a list. The log names each one and
says why:

- its sheet is too big for the machine
- it is neither 1/8" nor 3/16" thick
- its quantity is not a whole number from 1 to 999999
- one of its rows could not be read, so the quantity may be too low
- its BOM rows disagree on the thickness or on whether it fits the machine
- its BOM row has no item number

If the folder already has a list for the job with other parts or quantities,
AutoBOM asks before replacing it.

## Updates

When AutoBOM starts it checks this page for a newer version and offers
**Update now**. A download replaces the program only after its checksum
matches and it passes its own self-test; otherwise the program you have is
kept. The **Help** menu checks at any time, and **Help > About AutoBOM** shows
the version and build.

## Third-party software

AutoBOM.exe carries the open-source software below. The licence texts are in
the [licenses](licenses) folder.

- [Qt for Python (PySide6)](https://doc.qt.io/qtforpython/) and the Qt
  libraries, under the GNU Lesser General Public License v3 (LGPL-3.0). Their
  source is at <https://code.qt.io>.
- [Python](https://www.python.org) 3.11 (PSF licence, `Python.txt`), with the
  libraries its Windows build carries (OpenSSL, libffi, bzip2, zlib and
  others), each under its own licence, listed at
  <https://docs.python.org/3.11/license.html>.
- [openpyxl](https://openpyxl.readthedocs.io) (`openpyxl.txt`) and
  [et_xmlfile](https://foss.heptapod.net/openpyxl/et_xmlfile)
  (`et_xmlfile.txt`), under the MIT licence.
