
**Welcome to my report on ICP7 where we will be focusing on the following topics**
* Understanding Semantic Web 
* Installing Protégé IDE and building an OWL ontology
* Understanding creating and relating subclasses, NamedIndividuals, object properties, data properties, restrictions as well as executing SPARQL query
* Accessing WebVOWL to visualize the ontology created.

**INTRODUCTION**
First we will define some key terms that will be used in this ICP

***

**Semantic Web:** The Semantic Web is a vision about an extension of the existing World Wide Web, which provides software programs with machine-

interpretable metadata of the published information and data. In other words, we add further data descriptors to otherwise existing content and data on the Web. 
Reference: https://www.ontotext.com/knowledgehub/fundamentals/what-is-the-semantic-web/

***

**Ontology:** It can be defined as study of of concepts such as existence, being, becoming and reality and all nature that exists and the different entities and categories between them
Defined schematically by;
* Classes
* Relationship types
* Attributes

***
**WebVOWL:**
 it is a web application used for the interactive visualization of ontologies which are automatically generated from JSON  files into which the ontologies need to be converted
Protégé: it is a free open source ontology editor and framework for building intelligent systems

***

**DESIGN AND IMPLEMENTATION**

***

A- Follow the tutorial provided in the presentation. Create your own ontology using Protégé tool and add all the relations provided in the lab lecture and:
1.	Report the entities
2.	Report the predicates
3.	Report the triplets
First step is to create a new ontology by selecting file-New or ctrl+N from the keyboard

***

**NAMING THE ONTOLOGY**
I created my ontology and named it as family_ClaireNdofor.owl by going to file-save as and selecting owlsyntax for my file type, see steps below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology1.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology2.png)
https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology3.png

***

**CREATING SUBCLASSES FOR EMPTY CLASS OWLTHING**

***

**Creating subclasses Person, Gender and Ethnicity; They will be subclasses for owl:Thing**

***

I performed this by going to Entities tab then to Classes tab; The empty class tree contains one class called owl:thing , so we will create subclasses for owl:thing
Subclass for owl:Thing called Person created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20person.png)
Subclass for owl:Thing called Gender created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20gender.png)
Subclass for owl:Thing called Ethnicity created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20Ethnicity.png)

***

**Subclasses for Person**
We will be creating the following subclasses for Person;
Daughter, Father,Son,Mother,Offspring,Parent
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/person%20subclasses.png)

***

**Subclasses for Gender**
Creating NamedIndividual For Gender 
By going to individuals by class tab then selecting Gender in Class Hierarchy, I click AddIndividuals Icon in instances and lastly type the name on the popup window. I will do this for Male and Female.
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20male%20and%20female%20to%20gender.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20female%20individual.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20male%20individual.png)

**VISUALIZATION OF ONTOLOGY**

***

Let us visualize our ontology by clicking on the link below and importing the owl file created 
Link: http://vowl.visualdataweb.org/webvowl.html
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/webvowl.png)
Uploading JSON file to webvowl
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/uploading%20file%20on%20webvowl.png)
Ontology View
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/ontolgy%20diagram.png)

***

**RELATING THE CLASSES**

***

**CREATING AN OBJECT PROPERTY**
Object properties link one entity to another entity.
Creating a new OWLobjectproperty “hasGender” and adding person and gender as domain and range from description
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/person%20as%20domain%20from%20description.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/gender%20as%20range%20from%20description.png)

***


**Property Domains and Ranges**
Properties link  individuals from the domain to individuals from the range

***


**CREATING INVERSE PROPERTIES**

***

Let’s make hasChild and hasParent properties inverse to each other. 
First we create hasChild and hasParent by clicking on the add sub property tab for owl topObjectProperty.
**CREATING hasChild**
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/haschild%20property.png)
**CREATING hasParent**
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/hasParent%20property.png)
**MAKING hasChild inverse of hasParent**
Now we will make hasChild and hasParent properties inverse to each other by selecting hasChild and the select the add button next to inverse of, then select hasParent property from the hierarchy of object properties
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/making%20hasChild%20inverse%20of%20HasParent.png)
**CREATING DATA PROPERTY**
Datatype properties link entitly to XML schema datatype or rdf:literal
By using the Add Sub Property tab , we will create a new object property from the empty Data property tree. We will create new sub property “FullName” and later specify the domain and range of fullname property
**Creating sub property FullName**
**Specifying the Domain as Person**
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/Domain%20Fullname%20as%20Person.png)
**Specifying the Range as xsd:string**
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/Fullname%20Ranges.png)
displaying both
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/Fullname%20Domain%20and%20range%20display.png)
**hasGender as Functional property**
Functional property can have only one member in the range for any member of the domain and an inverse functional is the opposite as in each member of the domain can correspond only to member of the range
We will set hasGender property as a functional property so that each person can have only one gender in this case
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/hasGender%20Functional.png)
**CREATING OBJECT PROPERTY hasSibiling**
We learned some characteristics some characteristics of object properties and for our sub property hasSibling, we will apply the symmetric and irreflexive properties
Symmetric here means that if x is a property of y then y is a property of x , in this case for example if john is a sibling of sean then sean is also a sibling of John
Irreflexive here means that x aproperty x cannot be true because john cannot be a sibling of himself
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/making%20hasSibling%20irreflexive%20and%20symmetric.png)
**ADD A RESTRICTION TO PERSON**
We are adding a restriction to subclass of person that specifies that it must have exactly one gender 
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20restriction%20to%20person.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20restriction%20to%20person%20visualization.png)
**2.Display your ontology using VOWL**
**VISUALIZATION OF ONTOLOGY 2**
Now let us view our ontology after adding the above properties
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/ontology%20diagram2.png)
**MAKING FAMILY ONTOLOGY COMPLEX**
For making our ontology complex, we focus on disjointwith constructor which is a property that allows us to disjoint classes
disjointWithconstructor guarantees that an individual that is a member of one class cannot simultaneously be an instance of a specified other class
**Disjoint Classes Ethnicity and person using Class Hierarchy**
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/disjoint%20class%20Ethnicity.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/disjoint%20class%20Person.png)
**Equivalent Class using Class Expression Editor**
Another way we can make our ontology complex was to use daughter as equivalent class 
To tie together a set of component ontologies as part of a third it is frequently useful to be able to indicate that a particular class or property in one ontology is equivalent to a class or property in a second ontology.
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/equivalent%20class%20with%20daughter.png)
**ONTOLOGY VISUALIZATION 3**
We can now see how the disjointwith constructor was applied on our ontology
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/ontology%20diagram3.png)
**SPARQL Query**
This Queries our ontology and lists all the subclasses present in it
Screenshot
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/SPARQL.png)
Adding Individual Mary under Person
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/Add%20individual%20Mary(Data%20and%20Object).png)
Add Namespace i.e my ontology URL and query the list of all entities that hasGender Female
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/entity%20Mary%20viewed%20in%20SPARQL.png)
From the above screenshot, we see our individual Mary listed as the entity that hasGender Female

***

**a.Report the entities**

***

The entities include classes, data property, individuals and object properties;
Owl:Thing with subclasses
* Ethnicity
* Gender
* Person (Daughter,Father,Mother,Offspring,Parent,Son)

**Individuals**
* Male 
* Female
* Mary

***

**Data Properties**
FullName
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/reporting%20entities.png)

***

**b.Report the predicates(Object Properties)**

***

hasParent
hasChild
hasSibling
hasGender
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/report%20predicatess.png)

***

**c. Report the triplets**
Daughter -> hasParent -> some Person
Mary hasGender Female
Mary has FullName Mary Jost
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/reporting%20triplets.png)

***


**WHAT I LEARNED IN THIS ICP**

***

i learned the concept behind ontology and how it deals with subject,object and predicate and i was able to create a triplet. I also learned how to use the protege tool and the meanings of some key tabs like entities, classes, functionality, symmetric, irreflexive and so on. Last but not the least , i learned how to visualize my ontology using webVOWL which was pretty interesting

***

**CHALLENGES FACED**

***

At some point in creating my ontology i could not see the empty class owl:thing which appears by default but i resolved this after few minutes of troubleshooting. other than that , i did not face any other challenges

***

**VIDEO LINK**

***

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=11948b77-f41e-4bc1-85d7-ace60041290d

***

**SCREENSHOT OF GITHUB REPOSITORY**

***

![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/screenshot%20of%20github%20repo.png)