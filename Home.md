
**Welcome to my report on ICP7 where we will be focusing on the following topics**
1.Understanding Semantic Web 
2.Installing Protégé IDE and building an OWL ontology
3.Understanding creating and relating subclasses, NamedIndividuals, object properties, data properties, restrictions as well as executing SPARQL query
4.Accessing WebVOWL to visualize the ontology created.

**INTRODUCTION**
First we will define some key terms that will be used in this ICP
**Semantic Web:** The Semantic Web is a vision about an extension of the existing World Wide Web, which provides software programs with machine-interpretable metadata of the published information and data. In other words, we add further data descriptors to otherwise existing content and data on the Web. 
Reference: https://www.ontotext.com/knowledgehub/fundamentals/what-is-the-semantic-web/
**Ontology:** It can be defined as study of of concepts such as existence, being, becoming and reality and all nature that exists and the different entities and categories between them
Defined schematically by;
* Classes
* Relationship types
* Attributes
**WebVOWL:** it is a web application used for the interactive visualization of ontologies which are automatically generated from JSON  files into which the ontologies need to be converted
Protégé: it is a free open source ontology editor and framework for building intelligent systems
**DESIGN AND IMPLEMENTATION**
A- Follow the tutorial provided in the presentation. Create your own ontology using Protégé tool and add all the relations provided in the lab lecture and:
1.	a.Report the entitiesb.
2.	Report the predicatesc.
3.	Report the triplets
First step is to create a new ontology by selecting file-New or ctrl+N from the keyboard
**NAMING THE ONTOLOGY**
I created my ontology and named it as family_ClaireNdofor.owl by going to file-save as and selecting owlsyntax for my file type, see steps below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology1.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology2.png)
https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/naming%20ontology3.png
**CREATING SUBCLASSES FOR EMPTY CLASS OWLTHING**
**Creating subclasses Person, Gender and Ethnicity; They will be subclasses for owl:Thing**
I performed this by going to Entities tab then to Classes tab; The empty class tree contains one class called owl:thing , so we will create subclasses for owl:thing
Subclass for owl:Thing called Person created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20person.png)
Subclass for owl:Thing called Gender created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20gender.png)
Subclass for owl:Thing called Ethnicity created as seen below
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/subclass%20Ethnicity.png)
**Subclasses for Person**
We will be creating the following subclasses for Person;
Daughter, Father,Son,Mother,Offspring,Parent
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/person%20subclasses.png)
**Subclasses for Gender**
Creating NamedIndividual For Gender 
By going to individuals by class tab then selecting Gender in Class Hierarchy, I click AddIndividuals Icon in instances and lastly type the name on the popup window. I will do this for Male and Female.
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20male%20and%20female%20to%20gender.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20female%20individual.png)
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/adding%20male%20individual.png)

**VISUALIZATION OF ONTOLOGY**
Let us visualize our ontology by clicking on the link below and importing the owl file created 
Link: http://vowl.visualdataweb.org/webvowl.html
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/webvowl.png)
Ontology View
![](https://github.com/clairendo4/KDM_ICP7/blob/main/screenshots/ontolgy%20diagram.png)
