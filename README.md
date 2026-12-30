## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Foundational Model of Anatomy · Independent study guide

[Explore Foundational Model of Anatomy in WebVOWL](https://webvowl.thompsonaxiomata.com/#fma-official) · [Educational extract](https://webvowl.thompsonaxiomata.com/#fma-hand) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/fma/) · [Publisher resource](https://github.com/uw-sig/FMA) · [Official project page](https://bime.uw.edu/research/foundational-model-of-anatomy)

5.1.0 · 2026-05-15 · University of Washington, Structural Informatics Group. Main FMA OWL release. Optional individual representations are separate. [Publisher download](https://media.githubusercontent.com/media/uw-sig/FMA/5.1.0/fma.owl) Search the index by name or identifier. WebVOWL displays one neighborhood at a time.

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Foundational Model of Anatomy (FMA) architecture: anatomy"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/FMA/"><img src="https://raw.githubusercontent.com/thompson-axiomata/FMA/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Foundational Model of Anatomy, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/FMA/) · 104,720 classes, 168 properties |
| **Persistent IRI** | <http://purl.org/sig/ont/fma.owl> ([PURL](https://purl.archive.org/)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/fma> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/fma/> |
| **License** | [CC BY 4.0](https://github.com/uw-sig/FMA/blob/5.1.0/LICENSE) |

Explore anatomical structures in the FMA release. The separate hand extract illustrates part relationships.

```mermaid
flowchart LR
    A["Finger"] -->|"part of"| B["Hand"]
    B -->|"part of"| C["Upper limb"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [uw-sig/FMA](https://github.com/uw-sig/FMA) at [`c6f70808ba`](https://github.com/uw-sig/FMA/commit/c6f70808ba2859b88cb0b8362c34fa9017c6f96a). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/FMA/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=FMA">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=FMA">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=FMA">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=FMA">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=FMA">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=FMA">Book a call</a></p>

---

# FMA

The Foundational Model of Anatomy Ontology (FMA) is an evolving computer-based knowledge source for biomedical informatics; it is concerned with the representation of classes or types and relationships necessary for the symbolic representation of the phenotypic structure of the human body in a form that is understandable to humans and is also navigable, parseable and interpretable by machine-based systems. Specifically, the FMA is a domain ontology that represents a coherent body of explicit declarative knowledge about human anatomy. Its ontological framework can be applied and extended to all other species. The Foundational Model of Anatomy (FMA) ontology is one of the information resources integrated in the distributed framework of the Anatomy Information System developed and maintained by the Structural Informatics Group at the University of Washington. The FMA is open source.

The main fma classes are in fma.owl, which can be loaded directly into Protege. The file pun_fma.owl provides fma puns, which are OWL individuals corresponding to OWL classes. These can either be loaded on top of fma.owl, or can be loaded first into Protege, and will in turn import fma.owl. The puns are automatically derived from fma.owl in order to make SparQL queries easier, but are not an essential component of the FMA. 

For more information see the [Foundational Model of Anatomy](http://si.washington.edu/info-books/project-details/foundational-model-of-anatomy/) info book. For supplementary FMA resources see the [Summary of FMA Resources](http://si.washington.edu/info-books/project-details/foundational-model-of-anatomy/summary-of-fma-resources/) page in that book.
