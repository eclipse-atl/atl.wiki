## Intent

This page consists in a report of
[emfvm](https://github.com/eclipse-atl/atl/tree/master/plugins/org.eclipse.m2m.atl.engine.emfvm/)
non-regression tests. Those tests are available in [the ATL
repository](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/)
and reports all performances and regression issues between the two
versions of the ATL VM. Here are also centralized all development
informations about the emfvm, like missing features.

## Processus

Some relevant EMF-based transformations are integrated to the test set
and are launched with the Regular VM and the emfvm. The results of the
transformations are comparated using [EMF
Compare](http://www.eclipse.org/modeling/emft/?project=compare). When a
test pass successfully, execution times are reported for both VMs in
order to detect performance issues. If a test fails, a short description
of the problem (or eventually a bug) is reported in the "Comments"
field. The test is excluded from the emfvm test set until it is
corrected.

## Non-regression tests

| Test case                                                                                                                                                                                        | Status                                                                                            | Time     | Comments |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------|----------|
| [Regular VM](https://github.com/eclipse-atl/atl/tree/master/plugins/org.eclipse.m2m.atl.engine.vm/)                                                                                              | [emfvm](https://github.com/eclipse-atl/atl/tree/master/plugins/org.eclipse.m2m.atl.engine.emfvm/) |          |          |
| [SpreadsheetMLSimplified2Trace](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/SpreadSheetML2PerformanceUMLStateChart/SpreadsheetMLSimplified2Trace) | <b style="color:green">PASS</b>                                                                   | 0.031s.  | 0.0s.    |
| [Ecore2Class](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Class2Relational/Ecore2Class)                                                           | <b style="color:green">PASS</b>                                                                   | 0.016s.  | 0.016s.  |
| [Families2Persons](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Families2Persons)                                                                  | <b style="color:green">PASS</b>                                                                   | 0.0s.    | 0.0s.    |
| [KM32DSL](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/MetamodelBridge/EMF2DSL/KM32DSL)                                                  | <b style="color:green">PASS</b>                                                                   | 0.062s.  | 0.032s.  |
| [XML2DSLModel](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/ModelBridge/XML2DSLModel)                                                    | <b style="color:green">PASS</b>                                                                   | 10.078s. | 0.922s.  |
| [Trace2PerformanceMetrics](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/SpreadSheetML2PerformanceUMLStateChart/Trace2PerformanceMetrics)           | <b style="color:green">PASS</b>                                                                   | 0.016s.  | 0.0s.    |
| [XML2DSL](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/MetamodelBridge/DSL2EMF/XML2DSL)                                                  | <b style="color:green">PASS</b>                                                                   | 0.468s.  | 0.062s.  |
| [DSLModel2KM2](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/ModelBridge/DSLModel2KM2)                                                    | <b style="color:green">PASS</b>                                                                   | 0.047s.  | 0.0s.    |
| [UniqueLazyRule](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/UniqueLazyRule)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.0s.    | 0.0s.    |
| [XML2Book](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Book2Publication/XML2Book)                                                                 | <b style="color:green">PASS</b>                                                                   | 0.016s.  | 0.0s.    |
| [DSL2XML](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/MetamodelBridge/EMF2DSL/DSL2XML)                                                  | <b style="color:green">PASS</b>                                                                   | 0.172s.  | 0.032s.  |
| [Maven2XML](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Ant2Maven/Maven2XML)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.062s.  | 0.0s.    |
| [Ant2Maven](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Ant2Maven/Ant2Maven)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.109s.  | 0.063s.  |
| [KM32ATL_KM22MM](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/ModelBridge/KM32ATL_KM22MM)                                                | <b style="color:green">PASS</b>                                                                   | 0.047s.  | 0.031s.  |
| [UML2Relational](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/UML2Relational)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.047s.  | 0.016s.  |
| [Book2Publication](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Book2Publication/Book2Publication)                                                 | <b style="color:green">PASS</b>                                                                   | 0.0s.    | 0.0s.    |
| [DSL2KM3](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/DSLBridge/MetamodelBridge/DSL2EMF/DSL2KM3)                                                  | <b style="color:green">PASS</b>                                                                   | 0.047s.  | 0.016s.  |
| [Relational2UML](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Relational2UML)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.031s.  | 0.016s.  |
| [BibTeX2DocBook](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/BibTeX2DocBook)                                                                      | <b style="color:green">PASS</b>                                                                   | 0.062s.  | 0.016s.  |
| [FlattenTest](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/FlattenTest)                                                                            | <b style="color:green">PASS</b>                                                                   | 0.031s.  | 0.015s.  |
| [AssertionModification](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/AssertionModification)                                                        | <b style="color:green">PASS</b>                                                                   | 0.156s.  | 0.063s.  |
| [XML2Ant](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Ant2Maven/XML2Ant)                                                                          | <b style="color:green">PASS</b>                                                                   | 2.078s.  | 0.235s.  |
| [Class2Relational](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/Class2Relational/Class2Relational)                                                 | <b style="color:green">PASS</b>                                                                   | 0.016s.  | 0.016s.  |
| [ATL2Problem](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/inputs/ATL2Problem)                                                                            | <b style="color:green">PASS</b>                                                                   | 0.094s.  | 0.016s.  |
| Total time :                                                                                                                                                                                     | 13.686s.                                                                                          | 1.567s.  |          |

Non-regression tests on emfvm

Tests realized on Wed Mar 05 18:39:38 CET 2008 with : Hardware

-   Processor : Pentium 2 GHz
-   RAM : 2 Go

Software

-   Operating system : Windows XP
-   JVM : JRE 1.6
-   Eclipse 3.4 Ganymede
-   ATL 2.0

## emfvm missing features

Here is the list of the missing features of the emfvm. The purpose of
this list is to attempt to prevent duplicate works, by signalizing
current developments. So, if you are committer, or contributor, do not
hesitate to update this list by shortly describing your current work
(possibly with your contact):

-   Compilation support using one of the following alternatives:
    -   Update ACG to directly generate an XML model instead of relying
        on specific "native types" like ASMEmitter.
    -   Add the ASMEmitter type to emfvm, so that compilers generated
        with the current version of ACG can work.
-   ADWP debugging protocol.
-   Exceptions logger.
-   Superimposition.
-   New bytecodes:
    -   "delete": to remove an element, and all references that point to
        it.
    -   "unset": to unset a feature (e.g., to support changing the value
        of a multi-valued feature).
    -   "newin": to create a given element in a specific model.

The "delete" and "unset" new bytecodes will for instance be usefull to
implement the refining mode of ATL 2006 (with in-place model
transformation support).

## How to use

`org.eclipse.m2m.atl.test` is an Eclipse plugin embedding a lot of ATL use
cases. It also provides a way to launch several non-regression tests :

-   Transformation : a result of each transformation has been stored.
    Each transformation is launched using one of the atl vm's and the
    resulting models are compared with the old ones using [EMF
    Compare](http://www.eclipse.org/modeling/emft/?project=compare).
-   Parsing : each atl file can be parsed into its .atl.ecore
    equivalent, in order to compare them.

### Installation

To be launched, the test needs the org.eclipse.test plugin to be
present. The best way to install it is to use an [atl
psf](Developer_Guide#install-atl-from-git "wikilink"). You can also
checkout it from this repository.

### Launching

To launch the test, just right-click on the project, select Run As -\>
Junit Plug-in Test. Then in the launch configuration you will be able to
choose the tests classes you want to launch. If you just want to test
the EMFVM, just right click on the
[TestNonRegressionEMFVM.java](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/src/org/eclipse/m2m/atl/tests/unit/atlvm/TestNonRegressionEMFVM.java)
file and launch a Junit Plug-in Test.

The
[data](https://github.com/eclipse-atl/atl/tree/master/tests/org.eclipse.m2m.atl.tests/data/)
directory contains all the tests cases. If you want to avoid one are
many tests, simply add their names in the emfvm.properties or
vm.properties files (one per line).

#### Results

When the transformation tests are launched, the execution time of each
transformation is printed on the console. You can retrieve the results
in a simple XML file, in the "results" folder. Basically, those files
are used to generate the non-regression table on this page.

## How to contribute

To contribute, you can add your own test to the non-regression test.
Please make sure that:

-   You are allowed to release the work under EPL.
-   The transformation works with EMF (i.e., the only model handler
    currently supported by emfvm).
-   The transformation correctly runs on the Regular VM.

NOTE : At this time, profiled UML2 target models are not supported.
However, you can already submit any related test, in prevision of a
future implementation.

To contribute a test, you can either put it into this repo (if you are
committer), or contribute it via [issues](https://github.com/eclipse-atl/atl/issues).
You may ask questions about
how to do this on the [ATL forum](https://www.eclipse.org/forums/index.php/f/241/).

A non-regression test is never complete, so feel free to contribute your
tests!