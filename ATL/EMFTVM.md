## ATL EMF Transformation Virtual Machine (research VM)

Since 2011, the ATL tools include a research VM (EMFTVM), which allows
for experimentation with advanced language features. Currently, these
features include:

-   [New bytecode format with explicit representation of
    rules](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/plain/plugins/org.eclipse.m2m.atl.emftvm/doc/EMFTVM.html)
    ([emftvm.ecore](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/plugins/org.eclipse.m2m.atl.emftvm/model/emftvm.ecore))
-   [Compiler defined as higher-order ATL
    transformation](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/plugins/org.eclipse.m2m.atl.emftvm.compiler/transformations/ATLtoEMFTVM.atl)
-   [Multiple rule inheritance](#Rule_Inheritance "wikilink")
-   [Module import that works with rule
    inheritance](#Module_import "wikilink")
-   [Multiple dispatch for helper
    methods](#Multiple_dispatch "wikilink")
-   [Lazy implementation of OCL
    collections](#Lazy_collections "wikilink")
-   [Advanced tracing](#Advanced_tracing "wikilink")
-   [In-place transformation](#In-place_transformation "wikilink")
-   [Closures (or Lambda
    expressions)](https://github.com/dwagelaar/simpleocl)
-   [Recursive in-place transformation
    rules](https://github.com/dwagelaar/simplegt)
-   [JIT compiler from EMFTVM bytecode to Java
    bytecode](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/plugins/org.eclipse.m2m.atl.emftvm/src/org/eclipse/m2m/atl/emftvm/jit/CodeBlockJIT.java)

## Who uses EMFTVM?

Even though EMFTVM is a research VM, it has proven rather stable. No
major API changes were necessary since 2011,
[bugs](https://bugs.eclipse.org/bugs/buglist.cgi?classification=Modeling&component=emftvm&product=MMT.ATL&query_format=advanced)
are generally fixed in short time, and covered under regression
tests.The following organisations/projects have successfully used
EMFTVM:

-   [Corilus](http://www.corilus.be/) /
    [HealthConnect](http://www.healthconnect.be/) in their
    [CareConnect](http://www.careconnect.be/) product
    [1](http://denniswagelaar.wordpress.com/2014/06/11/using-atlemftvm-for-importexport-of-medical-data/)
-   [Università degli Studi dell'Aquila](http://www.di.univaq.it/) in
    [EMFMigrate](http://www.emfmigrate.org/)
-   [TELECOM ParisTech](http://www.telecom-paristech.fr/) in the [Osate
    2](https://wiki.sei.cmu.edu/aadl/index.php/Osate_2) AADL tooling
    platform
    [2](https://wiki.sei.cmu.edu/aadl/index.php/OSATE_2_on_the_command-line#Prerequisites)
-   [The ARTIST FP7 project](http://www.artist-project.eu/) in the
    [Model Cloudification Framework
    (MCF)](https://github.com/artist-project/ARTIST/tree/master/source/Tooling/migration/modernization/MCF/M2M/eu.artist.migration.modernization.ct.gui.rcp2gwt)
-   [SimpleOCL](https://code.google.com/a/eclipselabs.org/p/simpleocl/)
-   [SimpleGT](https://code.google.com/a/eclipselabs.org/p/simplegt/)

## Architecture

The EMF Transformation Virtual Machine (EMFTVM) is derived from the
current ATL VMs and bytecode format. However, instead of using a
proprietary XML format, it stores its bytecode as EMF models, such that
they may be manipulated by model transformations. A special EMF resource
implementation allows EMFTVM models to be stored in binary format, which
is faster to load and save, and results in smaller files.

Apart from the standard ATL bytecode primitives, such as modules,
fields, and operations, EMFTVM bytecode includes rules and code blocks.
Fig. 1 shows the structure of rules and code blocks. Code blocks are
executable lists of instructions, and have a number of local variables
and a local stack space. Operation bodies and field initialisers are
represented as code blocks in EMFTVM. Code blocks may also have nested
code blocks, which can be manipulated and invoked from its containing
block. These nested code blocks therefore effectively represent
*closures*, which are nameless functions that can be passed as
parameters to other functions. Closures are helpful for the
implementation of OCL's higher-order operations, such as **select** and
**collect**, which are parametrised by nested OCL expressions.

![Structure of EMFTVM rules and code
blocks](Emftvm-rules-stripped.png "Structure of EMFTVM rules and code blocks")
*Fig. 1: Structure of EMFTVM rules and code blocks*

Rules consist of input and output rule elements, a matcher code block,
applier code block, and post-apply code block. The matcher code block
takes potential input element candidates as parameters, and returns a
boolean value, representing a match. The applier code block takes the
input and (newly created) output elements as parameters, and assigns the
bindings of the output elements. The post-apply code block also takes
the input and output elements as parameters, and performs any
(imperative) post-processing specified in the rule. Execution of rules
is therefore done in three phases: (1) **matching**; only input elements
are guaranteed to be present, (2) **applying**; all output elements and
traces are guaranteed to exist, but no bindings may have been applied,
(3) **post-apply**; all input and output elements, traces, and bindings
are guaranteed to be present.

Rules can be invoked manually, automatically, and recursively
automatically. Manual rules correspond to ATL lazy rules (and called
rules). Automatic rules correspond to ATL matched rules. Recursively
automatic rules do not apply to ATL, but can be used when compiling
other transformation languages to EMFTVM. Rules can also be marked as
*default*, which causes that rule to create default traces. Default
traces can be looked up using ATL's implicit tracing mechanism, and only
one default trace may exist for any given source pattern. Non-default
traces are just stored in the trace model, and are not used by the
EMFTVM transformation engine.

Rules can have a number of super-rules, which are stored by name. This
decision allows EMFTVM to resolve and link the super-rules of each rule
at load-time, whereas storing a super-rule reference would have
hardcoded the super-rule in the bytecode. This is comparable to how the
Java VM does super-class lookup. Finally, rules can be marked as
*abstract*, which means that they are only applied as part of a
non-abstract sub-rule, but never by themselves.

To summarise: by explicitly representing rules in the bytecode, rule
inheritance can be resolved at load-time. As a consequence, rules stored
in imported modules can be taken into account, and super-rules can be
redefined by module superimposition before the reference to the
super-rule is resolved in the sub-rules. This solves the historic
mismatch between ATL's rule inheritance and module superimposition.

## How to use EMFTVM?

### Installation

EMFTVM is included **as a separate feature** in the ATL release (since
version 3.3): <http://eclipse.org/mmt/downloads/?project=atl>. Snapshot
releases of EMFTVM can be downloaded as an ATL add-on feature from
[Eclipse
Marketplace](http://marketplace.eclipse.org/node/609049#.VBk2qvl_v-t).
While there might be an occasional regression in the snapshot release,
it always includes the latest bugfixes.

### Compiling to EMFTVM

First, make sure your Eclipse project has the ATL nature. This can be
achieved by [creating a new ATL
project](ATL/User_Guide_-_The_ATL_Tools#Programming_ATL "wikilink").

To use EMFTVM for your ATL transformations, just add
"`-- @atlcompiler emftvm`" on the first line of your ATL module to
compile them to EMFTVM. An example ATL file can be found at
[3](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/tests/org.eclipse.m2m.atl.emftvm.tests/test-data/TestQuery.atl).

### Running EMFTVM modules

EMFTVM includes a separate launch configuration dialog that looks very
much like ATL's launch configuration dialog (see Fig. 2). It can be
found via "Run -\> Run Configurations...".

![EMFTVM Launch Configuration
Dialog](Emftvmlaunchconfiguration.png "EMFTVM Launch Configuration Dialog")
*Fig. 2: EMFTVM Launch Configuration Dialog*

The specific launch parameters for EMFTVM are (see Fig. 3):

-   "Display Timing Data" (default: on) - displays a summary of the
    execution time after running a transformation.
-   "Disable JIT compiler" (default: off) - disables the use of dynamic
    Java bytecode generation for a transformation, which can be useful
    when running into a JIT bug, or when running in an environment that
    does not allow dynamic Java bytecode loading (e.g. MIDP, Android).
-   "Display Profiling Data" (default: off) - displays the execution
    time/count statistics for each executed codeblock in the
    transformation, which is useful for finding performance bottlenecks
    in your transformation.

![EMFTVM Launch Configuration Parameters
Tab](Emftvmlaunchparameters.png "EMFTVM Launch Configuration Parameters Tab")
*Fig. 3: EMFTVM Launch Configuration Parameters Tab*

#### Ant

EMFTVM also includes its own Ant tasks:

<table>
<thead>
<tr class="header">
<th><p>Task name</p></th>
<th><p>Description</p></th>
<th><p>Attributes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>emftvm.registerMetamodel</p></td>
<td><p>Registers an EMF metamodel plug-in for standalone use (outside
Eclipse). Not required when you run inside Eclipse. <em>Since
4.0.0.</em></p></td>
<td><ul>
<li><strong>packageClass</strong> (required) - the fully qualified name
of the Java class of the metamodel's EPackage, e.g.
<code>org.eclipse.uml2.uml.UMLPackage</code>.</li>
<li><strong>resourceFactoryClass</strong> (optional) - the fully
qualified name of the Java class of the metamodel's UMLResource.Factory,
e.g.
<code>org.eclipse.uml2.uml.internal.resource.UMLResourceFactoryImpl</code>.
Use in combination with the <code>fileExtension</code> parameter.</li>
<li><strong>fileExtension</strong> (optional) - The file extension for
which to use the specified <code>resourceFactoryClass</code>, e.g.
<code>uml</code>.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>emftvm.loadMetamodel</p></td>
<td><p>Loads an EMF Ecore metamodel into memory.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The name by which to reference
the metamodel in other Ant tasks, e.g. <code>UML</code>.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g.
<code>MyProject/models/metamodel.ecore</code>. Either specify this
parameter, or specify <code>uri</code> instead.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/metamodel.ecore"><code>platform:/resource/MyProject/models/metamodel.ecore</code></a>).
Either specify this parameter, or specify <code>wspath</code>
instead.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>emftvm.loadModel</p></td>
<td><p>Loads an EMF model into memory.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The name by which to reference
the model in other Ant tasks, e.g. <code>UML-input</code>.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g. <code>MyProject/models/model.xmi</code>.
Either specify this parameter, or specify <code>uri</code> instead.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/model.xmi"><code>platform:/resource/MyProject/models/model.xmi</code></a>).
Either specify this parameter, or specify <code>wspath</code>
instead.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>emftvm.newModel</p></td>
<td><p>Creates a new EMF model in memory.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The name by which to reference
the model in other Ant tasks, e.g. <code>UML-output</code>.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g. <code>MyProject/models/model.xmi</code>.
Either specify this parameter, or specify <code>uri</code>, but not
both. The <strong>wspath</strong> is not used at model creation time,
but can be used later when saving the model to its default
location.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/model.xmi"><code>platform:/resource/MyProject/models/model.xmi</code></a>).
Either specify this parameter, or specify <code>wspath</code>, but not
both. The <strong>uri</strong> is not used at model creation time, but
can be used later when saving the model to its default location.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>emftvm.run</p></td>
<td><p>Executes an EMFTVM transformation module. <strong>Note:</strong>
this task takes a number of nested <strong>elements</strong> apart from
the attributes listed to the right, which are listed in a separate table
below. Each of these nested elements can be specified zero or more
times.</p></td>
<td><ul>
<li><strong>module</strong> (required) - The (qualified) name of the
EMFTVM module to run, e.g. <code>ATLtoEMFTVM</code> or
<code>uml::UMLtoJava</code>.</li>
<li><strong>modulePath</strong> (required) - The comma-separated list of
EMF URIs at which to search for the EMFTVM module (and its imported
modules), e.g. <a
href="platform:/resource/org.eclipse.m2m.atl.emftvm.compiler/transformations/"><code>platform:/resource/org.eclipse.m2m.atl.emftvm.compiler/transformations/</code></a>
or <a
href="file:/C:/transformations/,file:/C:/moreTransformations/"><code>file:/C:/transformations/,file:/C:/moreTransformations/</code></a>.
Note that each path element <strong>must</strong> include its trailing
<code>/</code> where applicable.</li>
<li><strong>disableJit</strong> (optional) - Disables the EMFTVM JIT
compiler, which normally translates EMFTVM code blocks to Java byte
code. Only required if the JIT gives you trouble.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>emftvm.saveModel</p></td>
<td><p>Saves an EMF model to disk.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The name by which to reference
the model in other Ant tasks, e.g. <code>UML-output</code>.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g. <code>MyProject/models/model.xmi</code>.
Either specify this parameter, or specify <code>uri</code>, but not
both. If neither are specified, the model is saved to its default
location.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/model.xmi"><code>platform:/resource/MyProject/models/model.xmi</code></a>).
Either specify this parameter, or specify <code>wspath</code>, but not
both. If neither are specified, the model is saved to its default
location.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>emftvm.compile</p></td>
<td><p>Compiles an ATL module to an EMFTVM byte code module. <em>Since
4.3.0:</em> This task takes optional <em>moduleSet</em> nested elements,
which takes the same attributes and nested elements as the standard Ant
<a href="https://ant.apache.org/manual/Types/fileset.html">FileSet</a>
type.</p></td>
<td><ul>
<li><strong>module</strong> (required, <em>Since 4.3.0:</em> optional) -
The (non-qualified) name of the ATL module to compile, i.e. the ATL file
name without the ".atl" file extension, e.g. <code>ATLtoEMFTVM</code> or
<code>UMLtoJava</code>.</li>
<li><strong>modulePath</strong> (optional) - The directory in which to
search for the ATL module, e.g. <code>../transformations/</code> or
<code>C:/transformations/</code>. If not specified the base directory of
the Ant build file is used.</li>
<li><strong>charset</strong> (optional) - The character set to use when
parsing the ATL file, e.g. <code>UTF-8</code>. If not specified, the
system default character set is used (e.g. <code>CP1252</code> on a
European Windows system).</li>
<li><strong>outputPath</strong> (optional) - The directory in which to
write the EMFTVM module, e.g. <code>../transformations/</code> or
<code>C:/transformations/</code>. Note that the path must be
<strong>writable</strong>. If not specified, the
<strong>modulePath</strong> is used instead.</li>
</ul></td>
</tr>
</tbody>
</table>

**emftvm.run** takes the following nested elements:

<table>
<thead>
<tr class="header">
<th><p>Nested element name</p></th>
<th><p>Description</p></th>
<th><p>Attributes</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>metaModel'''</p></td>
<td><p>Adds a metamodel to the model transformation.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The reference name of a
previously loaded metamodel, e.g. <code>UML</code>.</li>
<li><strong>as</strong> (optional) - The name of the metamodel as
declared in the EMFTVM transformation module. You need to specify this
if it is different from the <strong>name</strong>.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>inputModel</p></td>
<td><p>Adds an input model (read-only) to the model
transformation.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The reference name of a
previously loaded model, e.g. <code>IN</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>inoutModel</p></td>
<td><p>Adds an in/out model (read-write) to the model
transformation.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The reference name of a
previously loaded model, e.g. <code>INOUT</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
<li><strong>allowInterModelReferences</strong> (optional, default: true)
- Whether to allow EReferences to span to other models.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g. <code>MyProject/models/model.xmi</code>.
Either specify this parameter, or specify <code>uri</code>, but not
both. The <strong>wspath</strong> is not used at transformation
execution time, but can be used later when saving the model to its
default location.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/model.xmi"><code>platform:/resource/MyProject/models/model.xmi</code></a>).
Either specify this parameter, or specify <code>wspath</code>, but not
both. The <strong>uri</strong> is not used at transformation execution
time, but can be used later when saving the model to its default
location.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>outputModel</p></td>
<td><p>Adds an output model (write-only) to the model
transformation.</p></td>
<td><ul>
<li><strong>name</strong> (required) - The reference name of the model
to create, e.g. <code>OUT</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
<li><strong>allowInterModelReferences</strong> (optional, default: true)
- Whether to allow EReferences to span to other models.</li>
<li><strong>wspath</strong> (optional) - The path to the model file in
the Eclipse workspace, e.g. <code>MyProject/models/model.xmi</code>.
Either specify this parameter, or specify <code>uri</code>, but not
both. The <strong>wspath</strong> is not used at transformation
execution time, but can be used later when saving the model to its
default location.</li>
<li><strong>uri</strong> (optional) - The EMF URI of the model, which
can be either a registered namespace URI (e.g. <a
href="http://www.eclipse.org/uml2/5.0.0/UML"><code>http://www.eclipse.org/uml2/5.0.0/UML</code></a>),
or a URI pointing to the model file (e.g. <a
href="platform:/resource/MyProject/models/model.xmi"><code>platform:/resource/MyProject/models/model.xmi</code></a>).
Either specify this parameter, or specify <code>wspath</code>, but not
both. The <strong>uri</strong> is not used at transformation execution
time, but can be used later when saving the model to its default
location.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>inputModelSet</p></td>
<td><p>Adds several files as input model (read-only) to the model
transformation. The transformation will run for every matching file.
<strong>Note:</strong> in addition to the attributes listed here, this
task takes the same attributes and nested elements as the standard Ant
<a href="https://ant.apache.org/manual/Types/fileset.html">FileSet</a>
type. <em>Since 4.3.0.</em></p></td>
<td><ul>
<li><strong>name</strong> (required) - The name of the model to load,
e.g. <code>IN</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
</ul></td>
</tr>
<tr class="even">
<td><p>inoutModelSet</p></td>
<td><p>Adds several files as in/out model (read-write) to the model
transformation. The transformation will run for every matching file, and
files are saved automatically. <strong>Note:</strong> in addition to the
attributes listed here, this task takes the same attributes and nested
elements as the standard Ant <a
href="https://ant.apache.org/manual/Types/fileset.html">FileSet</a>
type. <em>Since 4.3.0.</em></p></td>
<td><ul>
<li><strong>name</strong> (required) - The name of the model to load (or
create if the specified file does not exist), e.g.
<code>INOUT</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
<li><strong>allowInterModelReferences</strong> (optional, default: true)
- Whether to allow EReferences to span to other models.</li>
<li><strong>suffix</strong> (optional) - The filename suffix to use when
saving files (e.g. ".xmi").</li>
<li><strong>outputDir</strong> (optional) - The directory path where to
save the files. If not specified, the same directory as from where the
files were loaded is used.</li>
</ul></td>
</tr>
<tr class="odd">
<td><p>outputModelSet</p></td>
<td><p>Adds several files as output model (write-only) to the model
transformation. An output model file will be generated for each
combination of specified input and in/out files. The files are saved
automatically for each iteration of the transformation. <em>Since
4.3.0.</em></p></td>
<td><ul>
<li><strong>name</strong> (required) - The name of the model to create,
e.g. <code>OUT</code>.</li>
<li><strong>as</strong> (optional) - The name of the model as declared
in the EMFTVM transformation module. You need to specify this if it is
different from the <strong>name</strong>.</li>
<li><strong>allowInterModelReferences</strong> (optional, default: true)
- Whether to allow EReferences to span to other models.</li>
<li><strong>dir</strong> (required) - The directory path where to save
the files.</li>
<li><strong>suffix</strong> (optional) - The filename suffix to use when
saving files (e.g. ".xmi").</li>
</ul></td>
</tr>
</tbody>
</table>

See
[4](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/tests/org.eclipse.m2m.atl.emftvm.tests/anttest/build.xml)
for example uses of these Ant tasks. To run an Ant script with EMFTVM
tasks, do the following:

1.  Right-click the *build.xml* file, and select "Run As -\> 3 Ant
    Build...".
2.  Go the the "JRE" tab, and select "Run in the same JRE as the
    workspace" (see Fig. 4.).
3.  Click "Run".

![EMFTVM Ant Task Launch
Configuration](Emftvmanttasklaunchconfig.png "EMFTVM Ant Task Launch Configuration")
*Fig. 4: EMFTVM Ant Task Launch Configuration*

### API

The
[API](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.m2m.atl.doc%2Freferences%2Fjavadoc%2Findex.html)
pattern for using EMFTVM from Java looks like this:

`ExecEnv env = EmftvmFactory.eINSTANCE.createExecEnv();`
`ResourceSet rs = new ResourceSetImpl();`

`// Load metamodels`
`Metamodel metaModel = EmftvmFactory.eINSTANCE.createMetamodel();`
`metaModel.setResource(rs.getResource(URI.createURI("`[`http://www.eclipse.org/m2m/atl/2011/EMFTVM`](http://www.eclipse.org/m2m/atl/2011/EMFTVM)`"), true));`
`env.registerMetaModel("METAMODEL", metaModel);`

`// Load models`
`Model inModel = EmftvmFactory.eINSTANCE.createModel();`
`inModel.setResource(rs.getResource(URI.createURI("input.xmi", true), true));`
`env.registerInputModel("IN", inModel);`

`Model inOutModel = EmftvmFactory.eINSTANCE.createModel();`
`inOutModel.setResource(rs.getResource(URI.createURI("inout.xmi", true), true));`
`env.registerInOutModel("INOUT", inOutModel);`

`Model outModel = EmftvmFactory.eINSTANCE.createModel();`
`outModel.setResource(rs.createResource(URI.createFileURI("out.xmi")));`
`env.registerOutputModel("OUT", outModel);`

`// Load and run module`
`ModuleResolver mr = new DefaultModuleResolver("`[`platform:/plugin/my.plugin.id/transformations/`](platform:/plugin/my.plugin.id/transformations/)`", new ResourceSetImpl());`
`TimingData td = new TimingData();`
`env.loadModule(mr, "Module");`
`td.finishLoading();`
`env.run(td);`
`td.finish();`

`// Save models`
`inOutModel.getResource().save(Collections.emptyMap());`
`outModel.getResource().save(Collections.emptyMap());`

Note that it is possible to reuse an ExecEnv instance. While you cannot
load other metamodels or transformation modules into an existing ExecEnv
after it has already run, you can change the input/inout/output models.
The advantage of reusing an ExecEnv is that you save on loading time,
and the JIT has already warmed up. Please also note that ExecEnv
instances are **not** thread-safe, and should only be used by a single
thread. You should create new ExecEnv instances for use in other
threads.

To make ExecEnv reuse easier, the ExecEnvPool utility class is provided.
The ExecEnvPool allows you to store and retrieve ExecEnv instances for a
fixed set of metamodels and transformation modules in a thread-safe way.
While you're using an ExecEnv instance in one thread, other threads
cannot access it via the ExecEnvPool. Only when your thread returns the
ExecEnv to the pool, another thread can retrieve it again from the pool.
This is how to use it:

` // pool initialisation`
` final ExecEnvPool pool = new ExecEnvPool();`
` final Metamodel ecoreMetamodel = EmftvmFactory.eINSTANCE.createMetamodel();`
` ecoreMetamodel.setResource(EcorePackage.eINSTANCE.eResource());`
` pool.registerMetaModel("ECORE", ecoreMetamodel); // ECORE is built-in, so this is not strictly necessary`
` final ModuleResolverFactory mrf = new DefaultModuleResolverFactory("`[`platform:/plugin/my.plugin.id/transformations/`](platform:/plugin/my.plugin.id/transformations/)`");`
` pool.setModuleResolverFactory(mrf);`
` pool.loadModule("EcoreCopy");`
` `
` // use pool`
` final ExecEnv env = pool.getExecEnv();`
` `
` final TimingData td = new TimingData();`
` final ResourceSet rs = new ResourceSetImpl();`
` final Model in = EmftvmFactory.eINSTANCE.createModel();`
` in.setResource(rs.getResource(URI.createURI("in.ecore"), true));`
` final Model out = EmftvmFactory.eINSTANCE.createModel();`
` out.setResource(rs.createResource(URI.createURI("out.ecore")));`
` env.registerInputModel("IN", in);`
` env.registerOutputModel("OUT", out);`
` td.finishLoading();`
` env.run(td);`
` td.finish();`
` `
` pool.returnExecEnv(env);`

### Standalone use

EMFTVM can also run outside Eclipse. To do this, add the following
plug-in jars to your classpath (based on Mars):

`org.objectweb.asm_5.0.1.v201404251740.jar`
`org.eclipse.emf.common_2.11.0.v20150805-0538.jar`
`org.eclipse.emf.ecore_2.11.1.v20150805-0538.jar`
`org.eclipse.emf.ecore.xmi_2.11.1.v20150805-0538.jar`
`org.eclipse.m2m.atl.common_3.6.0.v201510251352.jar`
`org.eclipse.m2m.atl.emftvm_3.6.0.v201510251352.jar`
`org.eclipse.m2m.atl.emftvm.trace_3.6.0.v201510251352.jar`

ATL also has a snapshot maven repository at
<https://repo.eclipse.org/content/groups/atl>. Add the following to your
maven pom.xml to use EMFTVM (the EMF entries come from maven central):

<properties>
`   <atl.version>3.6.0-SNAPSHOT</atl.version>`
`   <emf.version>2.10.0-v20140514-1158</emf.version>`
</properties>
<dependencies>
`   `<dependency>
`       `<groupId>`org.eclipse.m2m.atl`</groupId>
`       `<artifactId>`org.eclipse.m2m.atl.common`</artifactId>
`       `<version>`${atl.version}`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.eclipse.m2m.atl`</groupId>
`       `<artifactId>`org.eclipse.m2m.atl.emftvm`</artifactId>
`       `<version>`${atl.version}`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.eclipse.m2m.atl`</groupId>
`       `<artifactId>`org.eclipse.m2m.atl.emftvm.trace`</artifactId>
`       `<version>`${atl.version}`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.ow2.asm`</groupId>
`       `<artifactId>`asm`</artifactId>
`       `<version>`[5.0.1,6.0)`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.eclipse.emf`</groupId>
`       `<artifactId>`org.eclipse.emf.common`</artifactId>
`       `<version>`${emf.version}`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.eclipse.emf`</groupId>
`       `<artifactId>`org.eclipse.emf.ecore`</artifactId>
`       `<version>`${emf.version}`</version>
`   `</dependency>
`   `<dependency>
`       `<groupId>`org.eclipse.emf`</groupId>
`       `<artifactId>`org.eclipse.emf.ecore.xmi`</artifactId>
`       `<version>`${emf.version}`</version>
`   `</dependency>
</dependencies>
<repositories>
`   `<repository>
`       `<id>`atl`</id>
`       `<name>`ATL Repository`</name>
`       `<url>[`https://repo.eclipse.org/content/groups/atl`](https://repo.eclipse.org/content/groups/atl)</url>
`   `</repository>
</repositories>

Instead of the DefaultModuleResolver, which uses EMF URI prefixes, you
can also use the ClassModuleResolver that loads modules using Java class
resource streams, like so:

`ClassModuleResolver mr = new ClassModuleResolver(MyClass.class);`

If you want to use multiple ExecEnv instances in parallel, running the
same transformation on different models, you can use an ExecEnvPool
instance:

`ExecEnvPool pool = new ExecEnvPool();`
`Metamodel metamodel = EmftvmFactory.eINSTANCE.createMetamodel();`
`metamodel.setResource(EcorePackage.eINSTANCE.eResource());`
`pool.registerMetaModel("ECORE", metamodel);`
`ModuleResolverFactory mrf = new DefaultModuleResolverFactory(PLUGIN_URI + "/test-data/EcoreCopy/");`
`pool.setModuleResolverFactory(mrf);`
`pool.loadModule("EcoreCopy");`

The created pool can be shared between threads, and is used within one
thread or session like this:

`ExecEnv env = pool.getExecEnv();`

`TimingData td = new TimingData();`
`ResourceSet rs = new ResourceSetImpl();`
`Model in = EmftvmFactory.eINSTANCE.createModel();`
`in.setResource(rs.getResource(URI.createPlatformPluginURI(EMFTVM_PLUGIN_ID + "/model/emftvm.ecore", true), true));`
`Model out = EmftvmFactory.eINSTANCE.createModel();`
`out.setResource(rs.createResource(URI.createURI("out.ecore")));`
`env.registerInputModel("IN", in);`
`env.registerOutputModel("OUT", out);`
`td.finishLoading();`
`env.run(td);`
`td.finish();`

`pool.returnExecEnv(env);`

When using the ClassModuleResolver instead of the DefaultModuleResolver,
you can use the SingletonModuleResolverFactory instead of the
DefaultModuleResolverFactory (no new ModuleResolver needs to be created
for each ExecEnv instance with a ClassModuleResolver):

`ClassModuleResolver mr = new ClassModuleResolver(MyClass.class);`
`ModuleResolverFactory mrf = new SingletonModuleResolverFactory(mr);`

In addition to the default generated code EMF models, EMFTVM can also
work with "POJO models", which are
[POJOs](http://en.wikipedia.org/wiki/Plain_Old_Java_Object) that are
embellished with EMF reflective methods. This is useful for combining
[JPA](http://www.oracle.com/technetwork/java/javaee/tech/persistence-jsp-140049.html)
and
[JAXB](http://www.oracle.com/technetwork/articles/javase/index-140168.html)
annotated POJOs with model transformation. To make this work, EMFTVM can
work with regular List and Set instances instead of just EList instances
for the representation of multiple attributes/references. See
[5](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/tests/org.eclipse.m2m.atl.emftvm.tests/src/org/eclipse/m2m/atl/emftvm/tests/pojo)
for more info.

For more information and example code for standalone use of ATL/EMFTVM,
check out [Victor Guana's blog
post](http://victorguana.blogspot.fr/2015/02/running-atl-emftvm-transformations.html)
and [Jordi Cabot's blog
post](http://modeling-languages.com/executing-atl-transformations-java/).

## Features

### Rule Inheritance

ATL rule inheritance is limited to single inheritance between rules
within the same module. This limitation is hardwired in the ATL grammar,
and cannot easily be changed. Therefore, the EMFTVM compiler introduces
support for a rule inheritance `@extends` annotation, which supports
multiple inheritance between rules situated in any module:

`-- @extends SuperRule1, SuperRule2`
**`rule`**` SubRule {`
`    ....`
`}`

To use this annotation, the regular ATL **extends** keyword must not be
used: the regular ATL **extends** keyword will override the `@extends`
annotation.

Detailed information on the rule inheritance semantics can be found in
the paper "[Towards a general composition semantics for rule-based model
transformation.](http://soft.vub.ac.be/Publications/2011/vub-soft-tr-11-07.pdf)"

### Module import

Module import is the new [module
superimposition](ATL_Superimposition "wikilink"). Instead of providing a
list of superimposed modules in your launch configuration, EMFTVM
automatically loads any modules that are mentioned in an ATL **uses**
clause. It does this on the basis of a "module path", which is the
EMFTVM equivalent of Java's classpath: modules are looked up within
certain base URIs (EMF resources always have a URI). A module path is a
comma-separated list of base URIs, to which the module file name can be
appended. Module paths are specified in the ATL EMFTVM launch
configuration under "Path" (see Fig. 5).

![EMFTVM launch configuration with module
path](ATL_EMFTVM_Modulepath.png "EMFTVM launch configuration with module path")
*Fig. 5: EMFTVM launch configuration with module path*

The loading order of modules is specified by the order of the **uses**
clauses of each module; in addition, modules are loaded depth-first. As
in module superimposition, rules and helpers in imported modules can be
re-defined in the importing module. Detailed information on the module
import semantics can be found in the paper "[Towards a general
composition semantics for rule-based model
transformation.](http://soft.vub.ac.be/Publications/2011/vub-soft-tr-11-07.pdf)"

### Multiple dispatch

EMFTVM supports multiple dispatch of ATL helpers. This means you can
greatly reduce the amount of "oclIsKindOf()" checks in your code,
because you can simply write a new helper with the required
context/parameter type (not only the context is virtual, but also all
parameters). To illustrate how this works, look at the following ATL
code:

*`--`` ``These`` ``helpers`` ``check`` ``for`` ``value`` ``equality`` ``(as`` ``opposed`` ``to`` ``object`` ``identity`` ``equality).`*
*`--`` ``The`` ``base`` ``case`` ``checks`` ``meta-type`` ``equality,`` ``and`` ``covers`*
*`--`` ``comparison`` ``of`` ``different`` ``element`` ``types,`` ``including`` ``OclUndefined.`*
**`helper`` ``context`**` OclAny `**`def`**` : sameAs(other : OclAny) : Boolean =`
`   `**`self`**`.oclType() = other.oclType();`

**`helper`` ``context`**` OCL!"OclType" `**`def`**` : sameAs(other : OCL!"OclType") : Boolean =`
`   `**`super`**`.sameAs(other) `**`and`**
`   `**`self`**`.name = other.name;`

**`helper`` ``context`**` OCL!CollectionType `**`def`**` : sameAs(other : OCL!CollectionType) : Boolean =`
`   `**`super`**`.sameAs(other) `**`and`**
`   `**`self`**`.elementType.sameAs(other.elementType);`

In regular ATL, you cannot assume the parameter types to be correct: you
must make sure you invoke the helpers with the correct parameter types.
You certainly cannot expect ATL to invoke a different helper, based on
the types of the parameters! In the case of the above code, regular ATL
will invoke one of the three "sameAs" helpers based only on the context
type (and the number of parameters). That means that it is pointless to
change the type of the "other" parameter to "OCL!OclType" in the second
"sameAs", because ATL will not use it.

EMFTVM does use the parameter types, however. EMFTVM will only invoke
the second "sameAs" as soon as both the context and the "other"
parameter are of type "OCL!OclType". Otherwise, it will invoke the first
"sameAs". As a comparison, the second "sameAs" would have to look like
this in regular ATL:

**`helper`` ``context`**` OCL!"OclType" `**`def`**` : sameAs(other : OclAny) : Boolean =`
`   `**`if`**` other.oclIsKindOf(OCL!"OclType") `**`then`**
`       `**`super`**`.sameAs(other) `**`and`**
`       `**`self`**`.name = other.name`
`   `**`else`**
`       `**`super`**`.sameAs(other)`
`   `**`endif`**`;`

### Lazy collections

EMFTVM provides a lazy implementation of the OCL collection types. That
means you can invoke operations on the collections, but those operations
will not be executed until you actually evaluate the collection. Also,
collection operations will only be evaluated partially, depending on how
much of the collection you evaluate. To illustrate how this works, look
at the following example code:

**`query`**` lazytest = (100).run()->collect(x | x.expensive())->last();`

**`helper`` ``context`**` Integer `**`def`**` : run() : Sequence(Integer) =`
`   `**`if`**` self <= 0 `**`then`**
`       Sequence{0}`
`   `**`else`**
`       (`**`self`**` - 1).run()->append(`**`self`**`)`
`   `**`endif`**`;`

**`helper`` ``context`**` Integer `**`def`**` : expensive() : Integer =`
`   (`**`self`**` * `**`self`**`).debug('expensive');`

The above query will first invoke "run" on 100, which creates a Sequence
of all numbers from 0 to 100. Then, the query invokes "collect" on that
Sequence, and replaces each value in the Sequence by its squared value
(the "expensive" operation). Finally, we're only interested in the last
value of the changed Sequence.

In regular ATL, everything is evaluated left-to-right, and the whole
{0..100} Sequence is converted to a Sequence of squared values before
the last value is returned. In EMFTVM, "collect" returns a lazy
Sequence, which is just waiting to be evaluated. Only when "last" is
invoked on the lazy Sequence will the Sequence invoke the "expensive"
operation on the last element of the input Sequence. As a result,
"expensive" is only invoked once by EMFTVM.

Of course, the above example does not seem a very practical one.
However, the following OCL patterns probably do ring a bell for you:

`mySequence->select(x | x.oclIsKindOf(MM!MyType))->first()`

`MM!MyType.allInstances()->first()`

In regular ATL, all elements are computed before invoking "first". In
EMFTVM, only the first element of each sequence is evaluated. In fact,
the "select(...)-\>first()" code was common enough for the OCL committee
to come up with the "any(...)" iterator.

On a sidenote: because EMFTVM performs lazy evaluation of collections,
it also performs lazy evaluation of boolean operators (**and**, **or**,
etc.). Regular ATL does not do this, and requires you to use nested
**if** expressions to optimise your code. It is important to be
**aware** of EMFTVM's lazy evaluation, because it may not invoke all of
your code! If you're invoking a lazy rule from inside a lazy collection
iterator body, you **must** evaluate the collection to trigger the lazy
rule invocation!

### Advanced tracing

In 2009, Andrés Yie did some work on ATL's tracing mechanism, which
involved advanced reflection on the traces generated by ATL, as well as
storing the traces to an EMF model. EMFTVM takes this work a step
further, and provides an extended tracing metamodel (see Fig. 6). This
metamodel allows efficient lookup of "default" traces, as well as
"unique" traces. The "default" traces are used by ATL's implicit tracing
mechanism to translate source values to target values in rule bindings.
The "unique" traces are an addition that allows reflective lookup of
target values for source values transformed by lazy unique rules or
"nodefault" rules (a hidden feature of ATL that switches off implicit
tracing for a matched rule). Note that the TraceElement metaclass has
one more reference, which is not shown in the diagram: "object : EObject
\[0..1\]". This is the reference to the external model element that is
being traced.

![Structure of the EMFTVM trace
metamodel](ATL_EMFTVM_Trace.png "Structure of the EMFTVM trace metamodel")
*Fig. 6: Structure of the EMFTVM trace metamodel*

At runtime, the EMFTVM execution environment provides a "traces" field,
which contains a instance of the TraceLinkSet metaclass shown above. You
can navigate this TraceLinkSet to find the tracing information you need.
The following example code is part of the "UML2Copy.atl" transformation
module, and reflectively copies all stereotype applications:

**`lazy`` ``rule`**` ApplyStereotypes {`
`   `**`from`**` s : UML2!"uml::Element" `**`in`**` IN`
`   `**`using`**` {`
`       t : UML2!"uml::Element" = s.resolve();`
`   }`
`   `**`do`**` {`
`       `**`for`**` (st `**`in`**` s.getAppliedStereotypes()) {`
`           t.applyStereotype(st);`
`           `**`for`**` (a `**`in`**` st.getAllAttributes()) {`
`               `**`if`**` (`**`not`**` a.name.startsWith('base_') `**`and`**` s.hasValue(st, a.name)) {`
`                   t.setValue(st, a.name, s.getValue(st, a.name));`
`               }`
`           }`
`       }`
`   }`
`}`

**`endpoint`` ``rule`**` ApplyAllStereotypes() {`
`   `**`do`**` {`
`       `**`for`**` (element `**`in`` ``thisModule`**`.traces.defaultSourceElements`
`               ->collect(e|e.object)`
`               ->select(o|o.oclIsKindOf(UML2!"uml::Element"))) {`
`           `**`thisModule`**`.ApplyStereotypes(element);`
`       }`
`   }`
`}`

The "**thisModule**.traces" field is used to iterate over all
transformed elements (represented by the "defaultSourceElements"). Then,
for each source UML2!Element, the "ApplyStereotypes" rule is invoked.
The "ApplyStereotypes" rule then just invokes the reflective operations
provided by the UML metamodel.

#### Saving trace models

In order to store the trace model to a file for later processing, you
can just **add an in/out model named "trace" to the launch
configuration**. EMFTVM does not require you to specify the metamodel
for a model, because EMF will work this out by itself.

#### Extra helper methods

Apart from navigating the trace model yourself, you can use one of these
built-in helper operations as well:

**`helper`` ``def`**` : resolveTemp(var : OclAny, target_pattern_name : String) : OclAny`
**`helper`` ``def`**` : resolveTemp(var : OclAny, rule_name : String, target_pattern_name : String) : OclAny`
**`helper`` ``context`**` OclAny `**`def`**` : resolve() : OclAny`
**`helper`` ``context`**` OclAny `**`def`**` : resolve(rule : String) : OclAny`
**`helper`` ``context`**` Collection(OclAny) `**`def`**` : resolve() : Sequence(OclAny)`
**`helper`` ``context`**` Collection(OclAny) `**`def`**` : resolve(rule : String) : Sequence(OclAny)`

The first "resolveTemp" operation is well-known, and resolves a named
target element for a given source element, using the default traces. The
second "resolveTemp" resolves a "unique" trace, and also requires the
name of the rule for which the requested trace is unique.

The first "resolve" operation implements the implicit tracing mechanism:
it is invoked on a source element, and returns its default target
element, if any. If there is no default target element, it just returns
the source element. The second "resolve" operation also takes a rule
name as parameter, and uses the unique traces for that rule to resolve a
target element. If there is no unique target element for that rule and
source element, it returns the source element.

The last two "resolve" operations are defined on Collections, and
resolve each element in the collection to a target element. The elements
are returned in a Sequence: the order in which the input Collection
returns the source elements is maintained in the output.

Fun fact:

`target_property <- s.source_property`

is equivalent to

`target_property <:= s.source_property.resolve()`

#### mapsTo

The **mapsTo** keyword has been part of ATL since the beginning, but was
never explicitly documented. It serves to change the implicit tracing
semantics from its default, where the first target element of a matched
rule **mapsTo** the entire input pattern (usually a single element in
ATL). The keyword can optionally be used on each target element to
create a trace from the specified source element. Whenever **mapsTo** is
used in a rule, it replaces the default implicit tracing semantics. The
following paper provides an explanation of **mapsTo** in the context of
the EMFTVM runtime:

-   Dennis Wagelaar. [A Revised Semantics for Rule Inheritance and
    Module Superimposition in
    ATL.](http://soft.vub.ac.be/Publications/2011/vub-soft-tr-11-04.pdf)
    Proceedings of the 3rd International Workshop on Model
    Transformation with ATL ([MtATL
    2011](http://www.emn.fr/z-info/atlanmod/index.php/MtATL2011)),
    pp.63 - 74.

### In-place transformation

ATL/EMFTVM supports in-place transformation through **[refining
mode](ATL/User_Guide_-_The_ATL_Language#ATL_Refining_Mode "wikilink")**
since January 4th, 2013. Refining mode allows one to write an in-place
transformation as if it were a copy transformation, where all unmatched
elements are copied by default. This is different from the [recursive
in-place transformation supported by
SimpleGT/EMFTVM](https://github.com/dwagelaar/simplegt), as no recursive
matching takes place (by default) in ATL. Note that EMFTVM refining mode
provides full ATL language support.

In order to use refining mode, use the **refining** keyword instead of
the **from** keyword in the **create** clause:

**`create`**` OUT : EMFTVM `**`refining`**` IN : EMFTVM;`

You can now adapt the "copying" behaviour by adding rules. The following
rule adapts the name of all EMFTVM!Rule elements:

**`rule`**` RuleAppendedName {`
`  `**`from`**` s : EMFTVM!Rule`
`  `**`to`**` t : EMFTVM!Rule (`
`    name <- s.name + 'Appended')`
`}`

In addition to the standard situation, where properties of an existing
model element are changed, you can also delete elements. This is done by
leaving out the **to** part. The following rule will match and delete
instances of EMFTVM!Delete:

**`rule`**` Delete {`
`  `**`from`**` s : EMFTVM!Delete`
`}`

Finally, it is possible to replace an existing element by another
element. This feature is new to ATL, and allows you to implement
migration transformations. To replace an input element by another
element, just specify a different metaclass for the output element. The
following rule replaces all instances of EMFTVM!Set with instances of
EMFTVM!Add:

**`rule`**` SetToAdd {`
`  `**`from`**` s : EMFTVM!"Set"`
`  `**`to`**` t : EMFTVM!Add (`
`    fieldname <- s.fieldname)`
`}`

The above rule also takes care of any existing references to "s" in the
loaded models. Each reference to "s" is remapped to "t" instead. As a
result, everything that used to point to an EMFTVM!Set instance now
points to an EMFTVM!Add instance instead. This is in line with the copy
transformation metaphor, where "s" resolves to "t" using the implicit
tracing mechanism.

Since version 4.8.0, EMFTVM [supports recursive
matching](https://bugs.eclipse.org/bugs/show_bug.cgi?id=581673) in
refining mode. It can be enabled adding a "`-- @recursive`" annotation
above a matched rule. EMFTVM will then keep matching and applying the
recursive rule until it no longer matches. Note that any recursive rules
will be executed after regular matched rules. In addition, it is
possible to add a "`-- @distinct`" annotation above a matched rule,
which ensures that each source element of the rule matches a different
(distinct) model element. This is merely a convenience feature that
saves you from writing out the corresponding OCL expression in the
rule's input filter, but EMFTVM supports it directly for easy
implementation of graph transformation semantics (i.e. SimpleGT). For
example, the following rule matches recursively against distinct source
elements:

`-- @recursive`
`-- @distinct`
**`rule`**` AddNestedPackages {`
`  `**`from`**
`    s : ECORE!EPackage (`
`      s.eSubpackages->size() < 3 `**`and`**
`      s.name.size() < 30)`
`  `**`to`**
`    t : ECORE!EPackage (`
`      eSubpackages <- s.eSubpackages->append(n)),`
`      n : ECORE!EPackage (`
`      name <- s.name + '_nested',`
`      nsPrefix <- s.nsPrefix + '_nested',`
`      nsURI <- s.nsURI + '_nested')`
`}`

### Local search plans

Since version 4.8.0, ATL/EMFTVM [supports local search
plans](https://bugs.eclipse.org/bugs/show_bug.cgi?id=581655). EMFTVM has
had support for local search plans since early on, but only for
[SimpleGT](https://github.com/dwagelaar/simplegt). In order to support
local search plans for ATL, the ATL to EMFTVM compiler searches for and
extracts sub-expressions from a matched rule's OCL input filter
expression that can be used to find source element matches directly,
without having to iterate over the entire source model. Consider the
following matched rule that creates EPackage instances for each
combination of an EPackage and a contained EAnnotation:

**`rule`**` PackageAnnotation {`
`  `**`from`**
`    p : ECORE!EPackage,`
`    a : ECORE!EAnnotation (`
`      p.eAnnotations->includes(a)`
`    )`
`  `**`to`**
`    t : ECORE!EPackage (`
`      name <- p.name + '_' + a.source,`
`      eAnnotations <- Sequence{thisModule.Annotation(a)}`
`    )`
`}`

In this case, the entire OCL input filter expression:

`p.eAnnotations->includes(a)`

is used as a local search plan for source element **a** by evaluating
the following part of the expression to find values for **a**, given a
match for **p**:

`p.eAnnotations`

Because the number of elements returned by the above expression is
typically much lower than the total amount of model elements in the
input model, the worst-case computational complexity for matching all
source elements is reduced from O(n<sup>2</sup>) to O(n), which can
result in drastically improved performance. For safety reasons, the ATL
local search plan compiler only uses the *first* conjunction terms out
of the entire OCL input filter expression in order to retain the
evaluation order of the entire expression: local search plan expressions
are executed *before* the input filter expression, and lazy evaluation,
as well as side-effects, make evaluation order important: a preceding
expression can act as a guard (in the case of a conjuction) or set up a
precondition (in the case of side-effects) for the expression that
follows. Consider the following rule:

**`rule`**` AttributeTypeParameter {`
`  `**`from`**
`    a : ECORE!EAttribute,`
`    tp : ECORE!ETypeParameter (`
`      `**`not`**` a.eAttributeType.oclIsUndefined() `**`and`**
`      a.eAttributeType.eTypeParameters->includes(tp)`
`    )`
`  `**`to`**
`    t : ECORE!EPackage (`
`      name <- 'EAtttribute ' + a.name + '_' + tp.name`
`    )`
`}`

Because the first conjunction term from the OCL input filter expression
tests for an `OclUndefined` condition:

**`not`**` a.eAttributeType.oclIsUndefined()`

it acts as a guard for the second conjunction term:

`a.eAttributeType.eTypeParameters->includes(tp)`

This code relies on lazy evaluation to never execute the second term
whenever the first term already evaluates to `false`, and EMFTVM would
have thrown an exception if the second term had been executed before the
first. The ATL local search plan compiler does not actually consider
whether conjuction terms in an input filter expression have any
interdependencies, but instead conservatively assumes that they might,
and for that reason just preserves execution order. Therefore, the
search plan compiler will not use the second term as a local search
plan.

### Lazy rules

Lazy rules work slightly different in EMFTVM than in regular ATL. In
EMFTVM, lazy rules are not just invoked, but are also *matched* on the
provided input elements. This guarantees that all input elements of a
lazy rule are of the correct type, and also comply with any filter
expression in the rule's **from** part. Lazy rules that do not match
against a given input return "OclUndefined".

In addition, lazy rules generate traces in EMFTVM that can be retrieved
via reflection on the trace model. Unique lazy rules generate "unique"
traces that can be resolved using the **thisModule**.*resolveTemp(var :
String, rule_name : String, target_pattern_name : String)* method.

### Invoking native Java methods

In EMFTVM, you can invoke any Java method accessible from your
classpath. Java classes can be referred to using the **"#native"**
symbolic metamodel name, and should use fully specified class names,
using the "::" separator. Both the metamodel and the type name should be
quoted because of the special characters used ('#' and '::'). The
following example will return a random integer:

` `**`let`**` rnd : "#native"!"java::util::Random" = "#native"!"java::util::Random".newInstance() `**`in`**
` rnd.nextInt()`

Static method invocation must be done through reflection, because ATL
has no direct support for this. The following example will return a
random UUID as String value:

` --- Returns a random UUID for the given object.`
` `**`helper`` ``context`**` OclAny def : randomUUID : String =`
`   "#native"!"java::util::UUID".refInvokeStaticOperation('randomUUID', Sequence{}).toString();`

Apart from the built-in JRE methods, you can access any Java code
reachable from your classpath. When running within Eclipse, this
includes all installed Eclipse plug-ins and OSGi bundles. The following
example assumes you've copied the [Joda](http://www.joda.org/joda-time/)
jar file (an OSGi bundle) into your Eclipse "dropins" folder:

` `**`helper`` ``context`**` String `**`def`**` : toDate(format : String) : "#native"!"java::util::Date" =`
`   "#native"!"org::joda::time::format::DateTimeFormat".refInvokeStaticOperation('forPattern', Sequence{format}).parseDateTime(self).toDate();`

## Performance

EMFTVM performance is roughly 80% better than the default ATL
EMF-specific VM. EMFTVM has a JIT-compiler that improves performance of
complex code blocks. It also allows for reuse of a pre-loaded VM
instance (when invoking from Java), which is useful when invoking the
same transformation on different models many times over. Finally, it
uses an [adaptive rule matching
algorithm](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/tree/plugins/org.eclipse.m2m.atl.emftvm/src/org/eclipse/m2m/atl/emftvm/impl/RuleImpl.java#n2271)
that configures itself against the metamodels and transformation modules
used on the first run of the VM. Below is a graph that shows the
performance of copying the "emftvm.ecore" model:

![Image:EcoreCopyPerformanceResults.png](EcoreCopyPerformanceResults.png "Image:EcoreCopyPerformanceResults.png")
*Fig. 7: Ecore copy performance*

The EcoreUtil.Copier entry is the standard Java implementation for
copying Ecore models, and forms the baseline ("it doesn't get faster
than this"). On the following lines one can see the evolution in
performance of the various ATL VMs.

The source data for this graph can be found at
[6](http://git.eclipse.org/c/mmt/org.eclipse.atl.git/plain/tests/org.eclipse.m2m.atl.emftvm.tests/EMFTVMPerformanceTestResults.ods).

## Additional API

EMFTVM provides some [additional
API](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.m2m.atl.doc%2Freferences%2Fjavadoc%2Findex.html)
over-and-above the [built-in data
types](ATL/User_Guide_-_The_ATL_Language#Data_types "wikilink") and the
[ATL Standard Library](ATL_Standard_Library "wikilink").

-   First of all, EMFTVM is based on [OCL
    2.2](http://www.omg.org/spec/OCL/2.2/) instead of 2.0 (with
    currently the exclusion of the "collectNested" collection
    operation).
-   Apart from that, all [standard Java
    API](http://docs.oracle.com/javase/6/docs/api/index.html) is
    available directly from EMFTVM.
-   Finally, EMFTVM provides extra operations through its the built-in
    library. Below is a list of these operations per context type:

### OclAny operations

-   *resolve()* returns the implicit tracing result of **self**, or
    **self** if no default trace exists.
-   *resolve(rule : String)* returns the tracing result of **self** for
    the given rule, or **self** if no default trace exists. Works on
    **unique** rules.
-   *remap(to : OclAny)* translates all references to **self** into
    references to **to** in all in/out models, and returns **to**. This
    operation is useful for model migration scenarios, where a model
    element must be replaced by another.

### OclType operations

-   *newInstance()* creates and returns a new instance of the given
    type.
-   *refNewInstance(args : Sequence(OclAny))* creates a new instance of
    the given type with the given arguments, and returns it.
-   *refInvokeStaticOperation(opname : String, arguments :
    Sequence(OclAny))* invokes a static operation on the given type and
    returns its result.

### String operations

-   *replaceAll(regex : String, replacement : String)* returns the
    modified *String* after doing the regular expression replacement. It
    maps to Java's java.lang.String#replaceAll(String, String), and
    differs from regular ATL's *replaceAll()*.
-   *replace(target : String, replacement : String)* returns the
    modified *String* after doing the literal string replacement. It
    maps to Java's java.lang.String#replace(String, String), and is the
    same as regular ATL's *replaceAll()*.
-   *toDate(format : String)* returns the *EDate* (java.util.Date)
    representation of **self** using the given
    [SimpleDateFormat](http://docs.oracle.com/javase/6/docs/api/index.html?java/text/SimpleDateFormat.html)
    **format**.
-   *toDate(format : String, locale : String)* returns the *EDate*
    (java.util.Date) representation of **self** using the given
    [SimpleDateFormat](http://docs.oracle.com/javase/6/docs/api/index.html?java/text/SimpleDateFormat.html)
    **format** and **locale** (of the form
    "<language>\[_<country>\[_<variant>\]\]", e.g. "nl_BE". See also
    [Locale](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Locale.html)).

### Sequence operations

-   *includingAll(coll : Collection)* returns a Sequence with the
    elements of "coll" appended.
-   *includingAll(coll : Collection, index : Integer)* returns a
    Sequence with the elements of "coll" inserted at "index" (starting
    at 1).
-   *includingRange(first : Integer, last : Integer)* returns a Sequence
    including the range "first..last". It serves as a replacement for
    specifying e.g. the OCL expression "*Sequence{0..5}*", which is not
    possible in ATL's syntax.
-   *excludingAll(coll : Collection)* returns a Sequence with all
    occurrences of the elements of "coll" removed.
-   *indexOf(obj : OclAny)* returns the index of the given object within
    the sequence.
    **N.B.** This operation is available as OCL or Java
    (*java.util.List*) variant, depending on how it is invoked! The OCL
    collection operation invocation "*seq-\>indexOf(obj)*" returns a
    number in the range "1..seq-\>size()", or throws an exception if the
    object does not occur in the sequence. The (Java) object operation
    invocation "*seq.indexOf(obj)*" returns a number in the range
    "0..seq-\>size()-1", or "-1" if the object does not occur in the
    sequence.
-   *mappedBy(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to the Set of elements *e* that produced the
    *<expr>* value (*Map(OclAny, Set(OclAny))*). It is an implementation
    of the [Object
    indexing](ATL/Design_Patterns#Object_indexing "wikilink") design
    pattern.
-   *mappedBySingle(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to a single element *e* that produced the *<expr>*
    value (*Map(OclAny, OclAny)*). It is an implementation of the
    [Object indexing](ATL/Design_Patterns#Object_indexing "wikilink")
    design pattern, meant for situations where only one element *e* in
    the collection produces the specified *<expr>* value.

### Bag operations

-   *includingAll(coll : Collection)* returns a Bag with the elements of
    "coll" included.
-   *includingRange(first : Integer, last : Integer)* returns a Bag
    including the range **first..last**. It serves as a replacement for
    specifying e.g. the OCL expression *Bag{0..5}*, which is not
    possible in ATL's syntax.
-   *excludingAll(coll : Collection)* returns a Set with all occurrences
    of the elements of "coll" removed.
-   *mappedBy(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to the Set of elements *e* that produced the
    *<expr>* value (*Map(OclAny, Set(OclAny))*). It is an implementation
    of the [Object
    indexing](ATL/Design_Patterns#Object_indexing "wikilink") design
    pattern.
-   *mappedBySingle(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to a single element *e* that produced the *<expr>*
    value (*Map(OclAny, OclAny)*). It is an implementation of the
    [Object indexing](ATL/Design_Patterns#Object_indexing "wikilink")
    design pattern, meant for situations where only one element *e* in
    the collection produces the specified *<expr>* value.

### Set operations

-   *includingAll(coll : Collection)* returns a Set with the elements of
    "coll" included, while preserving uniqueness.
-   *includingRange(first : Integer, last : Integer)* returns a Set
    including the range **first..last**. It serves as a replacement for
    specifying e.g. the OCL expression *Set{0..5}*, which is not
    possible in ATL's syntax.
-   *excludingAll(coll : Collection)* returns a Set with the elements of
    "coll" removed.
-   *mappedBy(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to the Set of elements *e* that produced the
    *<expr>* value (*Map(OclAny, Set(OclAny))*). It is an implementation
    of the [Object
    indexing](ATL/Design_Patterns#Object_indexing "wikilink") design
    pattern.
-   *mappedBySingle(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to a single element *e* that produced the *<expr>*
    value (*Map(OclAny, OclAny)*). It is an implementation of the
    [Object indexing](ATL/Design_Patterns#Object_indexing "wikilink")
    design pattern, meant for situations where only one element *e* in
    the collection produces the specified *<expr>* value.

### OrderedSet operations

-   *includingAll(coll : Collection)* returns an OrderedSet with the
    elements of "coll" appended, while preserving uniqueness (duplicates
    are not included again, preserving only the first occurrence).
-   *includingAll(coll : Collection, index : Integer)* returns an
    OrderedSet with the elements of "coll" inserted at "index" (starting
    at 1), while preserving uniqueness (duplicates are not included
    again, preserving only the first occurrence).
-   *includingRange(first : Integer, last : Integer)* returns an
    OrderedSet including the range **first..last**. It serves as a
    replacement for specifying e.g. the OCL expression
    *OrderedSet{0..5}*, which is not possible in ATL's syntax.
-   *excludingAll(coll : Collection)* returns an OrderedSet with the
    elements of "coll" removed.
-   *indexOf(obj : OclAny)* returns the index of the given object within
    the ordered set.
    **N.B.** This operation is available as OCL or Java
    (*java.util.List*) variant, depending on how it is invoked! The OCL
    collection operation invocation "*ordset-\>indexOf(obj)*" returns a
    number in the range "1..ordset-\>size()", or throws an exception if
    the object does not occur in the ordered set. The (Java) object
    operation invocation "*ordset.indexOf(obj)*" returns a number in the
    range "0..ordset-\>size()-1", or "-1" if the object does not occur
    in the ordered set.
-   *mappedBy(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to the Set of elements *e* that produced the
    *<expr>* value (*Map(OclAny, Set(OclAny))*). It is an implementation
    of the [Object
    indexing](ATL/Design_Patterns#Object_indexing "wikilink") design
    pattern.
-   *mappedBySingle(e \| <expr>)* returns a Map of the return values of
    *<expr>* mapped to a single element *e* that produced the *<expr>*
    value (*Map(OclAny, OclAny)*). It is an implementation of the
    [Object indexing](ATL/Design_Patterns#Object_indexing "wikilink")
    design pattern, meant for situations where only one element *e* in
    the collection produces the specified *<expr>* value.

### Tuple operations

-   *toDate()* returns the *EDate* (java.util.Date) representation of
    **self** using the tuple values. Supported tuple value names are:
    timezone, locale, year, month, day_of_month, day_of_week,
    day_of_week_in_month, day_of_year, era, hour, hour_of_day, minute,
    second, millisecond, am_pm, week_of_month, week_of_year (see also
    [Calendar](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Calendar.html)).

### EDate operations

-   *toString(format : String)* returns the formatted date string using
    the given
    [SimpleDateFormat](http://docs.oracle.com/javase/6/docs/api/index.html?java/text/SimpleDateFormat.html)
    **format**.
-   *toString(format : String, locale : String)* returns the formatted
    date string using the given
    [SimpleDateFormat](http://docs.oracle.com/javase/6/docs/api/index.html?java/text/SimpleDateFormat.html)
    **format** and **locale** (of the form
    "<language>\[_<country>\[_<variant>\]\]", e.g. "nl_BE". See also
    [Locale](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Locale.html)).
-   *toTuple()* returns a Tuple with tuple values representing the date
    parts of **self**. Provided tuple value names are: timezone, year,
    month, day_of_month, day_of_week, day_of_week_in_month, day_of_year,
    era, hour, hour_of_day, minute, second, millisecond, am_pm,
    week_of_month, week_of_year (see also
    [Calendar](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Calendar.html)).
-   *toTuple(timezone : String)* returns a Tuple with tuple values
    representing the date parts of **self** using the given **timezone**
    ID (see also [TimeZone.getTimeZone(String
    ID)](http://docs.oracle.com/javase/6/docs/api/java/util/TimeZone.html#getTimeZone%28java.lang.String%29)).
    Provided tuple value names are: timezone, year, month, day_of_month,
    day_of_week, day_of_week_in_month, day_of_year, era, hour,
    hour_of_day, minute, second, millisecond, am_pm, week_of_month,
    week_of_year (see also
    [Calendar](http://docs.oracle.com/javase/6/docs/api/index.html?java/util/Calendar.html)).

### ATL Module operations

-   *resolveTemp(var : String, rule_name : String, target_pattern_name :
    String)* returns the target element named **target_pattern_name**
    tracing back to **var** for the given **rule_name**. Works on
    **unique** rules.

## Publications

-   Dennis Wagelaar, Massimo Tisi, Jordi Cabot, Frédéric Jouault.
    [Towards a general composition semantics for rule-based model
    transformation.](http://soft.vub.ac.be/Publications/2011/vub-soft-tr-11-07.pdf)
    Proceedings of the ACM/IEEE 14th International Conference on Model
    Driven Engineering Languages and Systems ([MoDELS
    2011](http://ecs.victoria.ac.nz/Events/MODELS2011/)), LNCS 6981,
    pp.623 - 637. [Presentation on Youtube](http://youtu.be/-P9vgTtPVzg)

<!-- -->

-   Dennis Wagelaar. [A Revised Semantics for Rule Inheritance and
    Module Superimposition in
    ATL.](http://soft.vub.ac.be/Publications/2011/vub-soft-tr-11-04.pdf)
    Proceedings of the 3rd International Workshop on Model
    Transformation with ATL ([MtATL
    2011](http://www.emn.fr/z-info/atlanmod/index.php/MtATL2011)),
    pp.63 - 74.

<!-- -->

-   Andrés Yie, Dennis Wagelaar. [Advanced Traceability for
    ATL.](http://soft.vub.ac.be/Publications/2009/vub-soft-tr-09-08.pdf)
    Proceedings of the 1st International Workshop on Model
    Transformation with ATL ([MtATL
    2009](http://www.emn.fr/z-info/atlanmod/index.php/MtATL2009)),
    pp.78 - 87.