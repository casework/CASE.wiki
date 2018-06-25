# **This Wiki is a draft and not yet "stable."**

# What is CASE and why use it?

Cyber-investigation Analysis Standard Expression (CASE) is a community-developed specification language, which is intended to serve the needs of the broadest possible range of cyber-investigation domains, including digital forensic science, incident response, counter-terrorism, criminal justice, forensic intelligence and situational awareness.

The primary motivation for CASE is interoperability - to advance the exchange of cyber-investigation information between tools and organizations. CASE aligns with and extends the Unified Cyber Ontology ([UCO](https://ucoproject.github.io/uco/)), constraining or renaming components as appropriate. CASE is specified at a semantic level and supports various serializations, but the default serialization for CASE is JSON-LD.

See the website for [use cases](https://sites.google.com/view/casework/uses) and the image below ([PDF](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v1.pdf)) for the project roadmap.


![CASE-UCO Roadmap](https://github.com/ucoProject/CASE/blob/master/docs/Project-Roadmap-v1.jpg)


# Determine scope and get started:

It is unnecessary to know everything about the ontology if focused on domain-specific ontology refinement, or mapping/adoption concerning a specific tool. Determine your scope below and then read the pertinent guide to further understand the details, organization, and workflow of participating in the CASE community under that role. 

Afterward, request to join the community by emailing cyberinvestigationexpress@gmail.com.
You will be added to the respective Github Team and resources.

* Ontologists
  * Responsibilities
    * _**Have**_ a _deep_ understanding of the goals of CASE and how representing information differently best achieves them
    * _**Create Github issues**_ to propose ontology changes to the objects/properties in the Natural Language Glossary based on Gaps, ambiguities, and improvements noted by Mappers
    * _**Collaborate**_ with individuals and organizations who have domain-specific knowledge to draft proposals
    * _**Review and approve**_ ontology proposals put forth via Github issues
      * Proposals have a default voting duration of 2 months for the CASE community to vote on which option they support for the data representation
  * [Ontology Guide](Ontology-Contribution)

* Mappers
  * Responsibilities
    * _**Have**_ an understanding of which CASE objects should be used to represent which types of information
    * _**Collaborate**_ with Adopters to map the internal/proprietary objects from their tools to the correct CASE objects
    * _**Collaborate**_ with Adopters to note inadequacies for Ontologists to review
    * _**Work**_ to guide Adopters to use namespaces appropriately
    * _**Create Github issues**_ for inadequacies so that CASE community discussion can occur
      * Discussions continue until possible options are identified for representing the data, then a proposal is put forth by the Ontologists team
  * [Mapping Guide](Mapping-Contribution)

* Adopters
  * Responsibilities
    * _**Have**_ an understanding of their use cases and work with Mappers to create a CASE mapping of their tools
    * _**Work**_ to integrate the CASE API into their tool to export data in proper JSON-LD (the default format)
    * _**Create Github issues**_ for bugs in the CASE API and support tools, or that are tool-specific
      * Partake in discussions on Github issues concerning data representation as CASE community members; Note that only Mappers or Ontologists should make Github issues for ontology changes that are not tool-specific; If a member of your organization is contributing to CASE ontology development because of domain-specific knowledge they should do this via emailing cyberinvestigationexpress@gmail.com to join the Ontologists team, or discuss one-on-one so that Ontologists and Mappers can shepherd the concept through. 
  * [Adoption Guide](Adoption)


# I have a question!

Before you post a Github issue or send an email ensure you've done this checklist:

1. [Determined scope](#determine-scope-and-get-started) of your task. It is not necessary for most parties to understand all aspects of the ontology, mapping methods, and supporting tools.

2. Familiarize yourself with the [labels](../labels) and search the [Issues tab](../issues).
*Note that all but the red `Project` labels are found in all [`ucoProject`](https://github.com/ucoProject) repositories.*