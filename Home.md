# **This Wiki is a draft and not yet "stable."**

# What is CASE and why use it?

Cyber-investigation Analysis Standard Expression (CASE) is a community-developed specification language, which is intended to serve the needs of the broadest possible range of cyber-investigation domains, including digital forensic science, incident response, counter-terrorism, criminal justice, forensic intelligence and situational awareness.

The primary motivation for CASE is interoperability - to advance the exchange of cyber-investigation information between tools and organizations. CASE aligns with and extends the Unified Cyber Ontology ([UCO](https://ucoproject.github.io/uco/)), constraining or renaming components as appropriate. CASE is specified at a semantic level and supports various serializations, but the default serialization for CASE is JSON-LD.

See the website for [use cases](https://sites.google.com/view/casework/uses) and the image below ([PDF](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v1.pdf)) for the project roadmap.


![CASE-UCO Roadmap](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v1.jpg)

# Navigation of _ucoProject_

### Supporting Tools
  - [Python API](https://github.com/ucoProject/CASE-Python-API) - use for adoption
  - [RDFDiff](https://github.com/ucoProject/RDFDiff) - use to compare glossary terms between CASE and custom data models (must be ingestible into Python _rdflib_)

### Mappings
  - [All Public Tools](https://github.com/ucoProject/CASE-Mappings)
  - All Private Tools - email cyberinvestigationexpress@gmail.com

### Proof-of-Concept Tool Integrations
  - [Plaso](https://github.com/ucoProject/CASE-Plaso-Implementation)
  - [Volatility](https://github.com/ucoProject/CASE-Volatility-Implementation)

### Ontological Exploration Tools
  - Protégé (https://protege.stanford.edu) - graph visualizations, Javadoc generation, etc.
  - Ontospy (https://github.com/lambdamusic/Ontospy) - CLI interface for stepping through tree visualizations of ontologies

### Contributing Towards Discussion
  - Core/active members are encouraged to read the [Wiki tab](https://github.com/ucoProject/CASE/wiki) for understanding of roles and workflow/organization. However, if desiring to simply add your two-cents on ontology evolution please visit the [Issues tab](https://github.com/ucoProject/CASE/issues) and filter on the `Community-FeedbackNeeded` and `Community-Vote` labels (all labels found [here](https://github.com/ucoProject/CASE/labels)).

### Some Other Quick Links (possibly outdated)

[Experimental Draft Ontology (OWL)](case.ttl) | [Natural Language Glossary](case-v0.1.0-natural-language-glossary.html) | [Releases](https://github.com/ucoProject/CASE/releases)

# Determine scope and get started:

It is unnecessary to know everything about the ontology if focused on domain-specific ontology refinement, or mapping/adoption concerning a specific tool. Determine your scope below and then read the pertinent guide to further understand the details, organization, and workflow of participating in the CASE community under that role. 

Afterward, request to join the community by emailing cyberinvestigationexpress@gmail.com.
You will be added to the respective Github Team and resources.

### Ontologists
  * Responsibilities
    * _**Have a deep understanding**_ of the goals of CASE and how representing information differently best achieves them
    * _**Collaborate with individuals/organizations**_ who have domain-specific knowledge to draft proposals
    * _**Create and review Github issues**_ to propose ontology changes to the objects/properties in the Natural Language Glossary based on gaps, ambiguities, and improvements noted by Mappers
      * Proposals have a default voting duration of 2 months for the CASE community to vote on which option they support for the data representation
  * [Ontology Guide](Ontology-Contribution)

### Mappers
  * Responsibilities
    * _**Have an understanding**_ of which CASE objects should be used to represent which types of information and when unsure consult Ontologists
    * _**Collaborate with Adopters**_ to note inadequacies for Ontologists to review
    * _**Map**_ internal/proprietary objects from Adopters' tools to the correct CASE objects (while guiding namespace usage)
    * _**Create Github issues**_ for inadequacies so that CASE community discussion can occur
      * Discussions continue until possible options are identified for representing the data, then a proposal is put forth by the Ontologists team
  * [Mapping Guide](Mapping-Contribution)

### Adopters
  * Responsibilities
    * _**Have an understanding**_ of their use cases
    * _**Collaborate with Mappers**_ to map objects in their tools to CASE objects
    * _**Integrate**_ the CASE API into their tool
    * _**Create Github issues**_ for bugs in the CASE API and supporting tools, or that are tool-specific
      * Partake in discussions on Github issues concerning data representation as CASE community members
      * If a member of your organization is contributing to CASE ontology development because of domain-specific knowledge they should do this via emailing cyberinvestigationexpress@gmail.com to join the Ontologists team, or discuss one-on-one so that Ontologists and Mappers can shepherd the concept through (only Mappers or Ontologists should make Github issues for something not tool-specific)
  * [Adoption Guide](Adoption)


# I have a question!

Before you post a Github issue or send an email ensure you've done this checklist:

1. [Determined scope](#determine-scope-and-get-started) of your task. It is not necessary for most parties to understand all aspects of the ontology, mapping methods, and supporting tools.

2. Familiarize yourself with the [labels](../labels) and search the [Issues tab](../issues).
*Note that all but the red `Project` labels are found in all [`ucoProject`](https://github.com/ucoProject) repositories.*


# License

Formalization of licensing is in the works as well as a Governing Model. At this time Apache2 license is planned to be used.