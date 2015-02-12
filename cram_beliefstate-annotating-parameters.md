# cram_beliefstate: Annotating custom Context Parameters

To annotate custom parameters to the resulting `.owl` output of a logged CRAM plan execution, `cram_beliefstate` offers to calls:

 * `annotate-parameter`: This function takes two parameters; the first one is the _symbol_ to use, the second is its _value_.
Example:
```lisp
(beliefstate:annotate-parameter 'tf-prefix "robot-1")
(beliefstate:annotate-parameter 'robot-name "Raphael")
```

 * `annotate-parameters`: This basically takes a list of parameters and performs `annotate-parameter` on each of them.
Example:
```lisp
(beliefstate:annotate-parameters (list ('tf-prefix "robot-1")
                                       ('robot-name "Raphael")))
```

In the resulting output OWL file, this will produce text similar to the following:
```xml
<owl:NamedIndividual rdf:about="...">
   ...
   <knowrob:tf-prefix rdf:datatype="&xsd;string">robot-1</knowrob:tf-prefix>
   <knowrob:robot-name rdf:datatype="&xsd;string">robot-1</knowrob:robot-name>
   ...
</owl:NamedIndividual>
```