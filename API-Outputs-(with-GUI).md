This documentation summarizes how to configure API outputs on the OntoME GUI and details the outputs.

# API OWL (WissKI)
This API allows you to export data from your namespace in an OWL format that is particularly suited to the WissKI platform.
## Settings
_**These settings are not yet deployed, but will be available on the OntoME interface.**_
* **uri_version** 
  * default: _false_
  * Determines whether the URI should be root (_false_) or belong to a version (_true_).
* **entity_label**
  * default: _false_
  * Determines whether the entity should be labeled in the URI. (e.g: _C1_ or _C1_label_)

## Output
An RDF file adapted to WissKI, which contains in particular:
* the set of dependencies, marked by this tag, where [uri] is the URI to an OWL file of the dependency
```xml 
<owl:imports rdf:resource="[uri]"/>
```
* the class set
```xml
<owl:Class rdf:about="[uri/id_class]">
   <skos:notation rdf:datatype="http://www.w3.org/2001/XMLSchema#string">[id_class]</skos:notation>
   <rdfs:comment xml:lang="en" rdf:datatype="http://www.w3.org/2001/XMLSchema#string">
   Comment here
   </rdfs:comment>
   <rdfs:subClassOf rdf:resource="[uri/id_another_class]"/>
</owl:Class>
```
_rdfs:subClassOf will be specified if necessary_
* the set of properties
```xml
<owl:ObjectProperty rdf:about="[uri/id_property]">
   <rdfs:range rdf:resource="[uri/id_range]"/>
   <rdfs:comment xml:lang="en">
   Comment here
   </rdfs:comment>
   <rdfs:label xml:lang="en">Label</rdfs:label>
   <skos:notation rdf:datatype="http://www.w3.org/2001/XMLSchema#string">[id_property]</skos:notation>
   <rdfs:domain rdf:resource="[uri/id_domain]"/>
   <rdfs:subPropertyOf rdf:resource="[uri/id_another_property]"/>
</owl:ObjectProperty>
```
_rdfs:subPropertyOf will be specified if necessary_

> Please note that ObjectProperty becomes **DataTypeProperty** when the range points to _E59 Primitive Value_ of CIDOC CRM, at which point rdfs:range is removed.
Here is a (real) example:
```xml
<owl:DatatypeProperty rdf:about="http://www.cidoc-crm.org/cidoc-crm/P3">
   <rdfs:comment xml:lang="en">
   [...]
   </rdfs:comment>
   <rdfs:label xml:lang="en">has note</rdfs:label>
   <skos:notation rdf:datatype="http://www.w3.org/2001/XMLSchema#string">P3</skos:notation>
   <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm/E1"/>
</owl:DatatypeProperty>
```


# API SHACL

## Settings

## Output
