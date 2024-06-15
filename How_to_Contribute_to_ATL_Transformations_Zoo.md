The ATL transformations Zoo is open to contributors. All external
contributions are welcome.

There are two possibilities to publish your scenario(s):

-   [Your scenario(s) will be hosted on the Eclipse
    server](#atl-scenario-hosted-on-the-eclipse-server "wikilink")
-   [Your scenario(s) will be hosted on an external
    server](#atl-scenario-hosted-on-an-external-server "wikilink")

In the documentation or in the comments of the transformation itself,
you may mention your identity and company by mail, URL, etc. In this way
you may get back some advice from interested people.

Please send your contribution or XML description (depending on the case)
by entering a [contribution
request](https://github.com/eclipse-atl/atl/issues/new).

All contributions you make to our web site are governed by Eclipse.org
[Terms Of Use](http://www.eclipse.org/legal/termsofuse.php), so please
take the time to actually read it.

## ATL Scenario Hosted on the Eclipse Server

If you wish to publish your scenario(s) in this zoo, you should provide
the following information:

-   A zip containing:
    -   ATL transformation(s) used
    -   Metamodels used in Ecore/XMI format and if possible KM3 format
        (you can also contribute to the Atlantic Zoo)
    -   Sample models (input and ouput)
    -   Launch configuration script(s) and/or ANT script(s)
    -   Documentation
-   A documentation (PDF, Word, etc.)
-   An XML description of your example (see [XML Description of ATL
    Scenario](#xml-description-of-atl-scenario-eclipse-server "wikilink"))

### XML Description of ATL Scenario (Eclipse Server)

```xml
<atlTransformation>
 <shortName>KM32DOT</shortName>
 <name>KM3 to DOT</name>
 <docLink>KM32DOT/ExampleKM32DOT[v00.01].pdf</docLink>
 <sourceLink>KM32DOT/KM32DOT.zip</sourceLink>
 <description>
  The KM3 to DOT example describes a transformation from a KM3 metamodel description into a class
  diagram drawn with DOT. KM3 is a textual concrete syntax to describe metamodels. It has its advantages,
  yet having a graphical presentation of a metamodel can be sometimes enlightening. DOT is an automatic
  graph layout program from Graphviz. It can be used to create graphical files, such as PS, PNG... out of
  its layout. The aim of this transformation is to generate a rough visualization, in the form of a class
  diagram, of a KM3 model. A metamodel created with KM3 does not include any representation information,
  so DOT, the Graphviz tool, is used to compute the layout and generate the output picture.
 </description>
 <pubDate></pubDate>
</atlTransformation>
```

## ATL Scenario Hosted on an External Server

If your ATL scenario is hosted on an external server (i.e. not the
Eclipse server), you just need to send us an XML description of your
example (see [XML Description of ATL
Scenario](#xml-description-of-atl-scenario-external-server "wikilink")).

### XML Description of ATL Scenario (External Server)

```xml
<atlTransformation>
 <shortName>UML2Accessors</shortName>
 <name>UML2 Accessors</name>
 <docLink>[https://github.com/dwagelaar/UML2CaseStudies/wiki/Model-Transformations-for-UML-2#uml2accessors](https://github.com/dwagelaar/UML2CaseStudies/wiki/Model-Transformations-for-UML-2#uml2accessors)</docLink>
 <sourceLink>[https://github.com/dwagelaar/UML2CaseStudies/tree/master/uml2cs-transformations](https://github.com/dwagelaar/UML2CaseStudies/tree/master/uml2cs-transformations)</sourceLink>
 <description>
  These transformations are part of the <a href="https://github.com/dwagelaar/UML2CaseStudies">UML refinement transformations</a> by
  <a href="https://denniswagelaar.wordpress.com/about/">Dennis Wagelaar</a>.
  These transformations introduce accessor Operations/Methods (with Java bodies) for each public Attribute.
  The public Attributes are then made private. This transformation is also used in refactoring as "Encapsulate Field". 
 </description>
 <pubDate></pubDate>
</atlTransformation>
```
