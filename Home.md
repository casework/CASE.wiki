# NOTE
**CASE has had updates that are not merged into the `case.ttl` file in the `master` branch of the [CASE repository](https://github.com/ucoProject/CASE) yet. We are working on merging the `cyberinvestigationexpress` and `sbarnum` branches.**

**Github has a new level of notifications for repository releases. Go to the Watch button in the top right to select Releases Only.**

# Table of Contents
* [What is CASE and why use it?](#what-is-case-and-why-use-it)
* [Navigation of _ucoProject_](#navigation-of-ucoproject)
* [Determine scope and get started:](#determine-scope-and-get-started)
  * [Ontologists](#ontologists)
  * [Mappers](#mappers)
  * [Adopters](#adopters)
  * [Discussion](#discussion)
* [I have a question!](#i-have-a-question)
* [Governance/licensing](#governancelicensing)

# What is CASE and why use it?

Cyber-investigation Analysis Standard Expression (CASE) is a community-developed specification language, which is intended to serve the needs of the broadest possible range of cyber-investigation domains, including digital forensic science, incident response, counter-terrorism, criminal justice, forensic intelligence and situational awareness.

The primary motivation for CASE is interoperability - to advance the exchange of cyber-investigation information between tools and organizations. CASE aligns with and extends the Unified Cyber Ontology ([UCO](https://github.com/ucoProject/UCO)), constraining or renaming components as appropriate. CASE is specified at a semantic level and supports various serializations, but the default serialization for CASE is JSON-LD (LD here not to be confused with DL as in OWL-DL).

Its uses cases include:
  - Exchanging a large and diverse set of cyber-investigation information in standardized form while avoiding duplication
  - Interoperability between systems and tools, allowing for automation, normalization, combination, and correlation
  - Maintaining provenance at all phases of cyber-investigation lifecycles, including chain of custody
  - Enhancing tool testing and validation of their results
  - Controlling access to privileged, proprietary, and personal information (via data markings)
  - Support for custom or non-standardized structures (enabling tools containing these to still use and share information)
  - Providing structure to enhance intelligent analysis (e.g. pattern recognition, machine learning, visualization, etc.)

The project roadmap, updated quarterly as progress is made, is shown below ([PDF available here](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v2.pdf)).


![CASE-UCO Roadmap](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v2.jpg)

# Navigation of [_ucoProject_](https://github.com/ucoProject)

### Websites & Email
  - Links are in the right sidebar of this page (but if you have a question first read [this](#i-have-a-question))

### Framework Tools
  - [Python API](https://github.com/ucoProject/CASE-Python-API) - use for adoption
  - [RDFDiff](https://github.com/ucoProject/RDFDiff) - use to compare glossary terms between CASE and custom data models (must be ingestible into Python _rdflib_)

### Mappings
  - [Examples in this resository](https://github.com/ucoProject/CASE#examples-in-this-repository)
  - [All Public Tools](https://github.com/ucoProject/CASE-Mappings)
  - All Private Tools - email cyberinvestigationexpress@gmail.com

### Proof-of-Concept Tool Integrations
  - [Plaso](https://github.com/ucoProject/CASE-Plaso-Implementation) (not currently ontology-compliant)
  - [Volatility](https://github.com/ucoProject/CASE-Volatility-Implementation) (not currently ontology-compliant)

### Ontological Exploration Tools
  - Protégé (https://protege.stanford.edu) - graph visualizations, Javadoc generation, etc.
  - Ontospy (https://github.com/lambdamusic/Ontospy) - CLI interface for stepping through tree visualizations of ontologies
  - CETIC (CASE community member) (https://github.com/cetic/ORS) - POC that is using CASE as a template for testing an ontology repository service

# Determine scope and get started:

It is unnecessary to know everything about the ontology if focused on domain-specific ontology refinement, or mapping/adoption concerning a specific tool. Determine your scope below and then read the pertinent guide to further understand the details, organization, and workflow of participating in the CASE community under that role.

If not familiar with ontology, [this Wikipedia page](https://en.wikipedia.org/wiki/Ontology_components), [the OWL2 primer](http://www.w3.org/TR/owl2-primer), and [this Ontology 101 document](https://protegewiki.stanford.edu/wiki/Ontology101) will help create a conceptual foundation that will enable better communication with the community/teams and clarify the connected parts present between the ontology's specification (structure/design), it's content (vocabulary, encoded in Turtle or other formats), and the Python API (usage of the defined vocabulary to create validated objects for import/export into JSON-LD).

Afterward, request to join the community by emailing cyberinvestigationexpress@gmail.com.
You will be added to the respective Github Team and resources.

### Ontologists
  * Responsibilities
    * _**Have a deep understanding**_ of the goals of CASE and how representing information differently best achieves them
    * _**Collaborate with individuals/organizations**_ who have domain-specific knowledge to draft proposals
    * _**Create and review Github issues**_ to propose ontology changes to the objects/properties in the Natural Language Glossary based on gaps, ambiguities, and improvements noted by Mappers
      * Proposals have a default voting duration of 2 months for the CASE community to vote on which option they support for the data representation
  * [Ontology Guide](Ontology-Guide)

### Mappers
  * Responsibilities
    * _**Have an understanding**_ of which CASE objects should be used to represent which types of information and when unsure consult Ontologists
    * _**Collaborate with Adopters**_ to note inadequacies for Ontologists to review
    * _**Map**_ internal/proprietary objects from Adopters' tools to the correct CASE objects (while guiding namespace usage)
    * _**Create Github issues**_ for inadequacies so that CASE community discussion can occur
      * Discussions continue until possible options are identified for representing the data, then a proposal is put forth by the Ontologists team
  * [Mapping Guide](Mapping-Guide)

### Adopters
  * Responsibilities
    * _**Have an understanding**_ of their use cases
    * _**Collaborate with Mappers**_ to map objects in their tools to CASE objects
    * _**Integrate**_ the CASE API into their tool
    * _**Create Github issues**_ for bugs in the CASE API and supporting tools, or that are tool-specific
      * Partake in discussions on Github issues concerning data representation as CASE community members
      * If a member of your organization is contributing to CASE ontology development because of domain-specific knowledge they should do this via emailing cyberinvestigationexpress@gmail.com to join the Ontologists team, or discuss one-on-one so that Ontologists and Mappers can shepherd the concept through (only Mappers or Ontologists should make Github issues for something not tool-specific)
  * [Adoption Guide](Adoption-Guide)

### Discussion
  * Core/active members should've read the above for understanding roles and workflow/organization. However, if desiring to simply add your two-cents to ontology evolution please visit the [Issues tab](https://github.com/ucoProject/CASE/issues) and filter on the `Community-FeedbackNeeded` and `Community-Vote` labels (all labels found [here](https://github.com/ucoProject/CASE/labels))


# I have a question!

Before you post a Github issue or send an email ensure you've done this checklist:

1. [Determined scope](#determine-scope-and-get-started) of your task. It is not necessary for most parties to understand all aspects of the ontology, mapping methods, and supporting tools.

2. Familiarize yourself with the [labels](../labels) and search the [Issues tab](../issues). Typically, only light-blue and red labels should be used by non-admin Github users while the others should be used by CASE Github admins.
*All but the red `Project` labels are found in every [`ucoProject`](https://github.com/ucoProject) repository.*


# Governance/licensing

Formalization of licensing is in the works as well as a Governing Model. At this time Apache2 license is planned to be used.