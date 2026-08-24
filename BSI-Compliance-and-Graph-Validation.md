# BSI TR‐03183‐2 Conformance and Structural Graph Validation for SPDX SBOMs

A Google Summer of Code (GSoC) 2026 report, Induwara Gunasena

<center><a href="https://summerofcode.withgoogle.com/myprojects/details/Oo4W6HPR"><img src="https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal.svg" alt="gsoc" height="50"/></a></center>

<center>
<a title="SPDX Workgroup, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:SPDX_2023_logo.svg"><img height="65" alt="Logo for the Software Package Data Exchange" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/SPDX_2023_logo.svg/330px-SPDX_2023_logo.svg.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=thumbnail"></a>
</center>



## 1. Project Overview & Goals

The NTIA Conformance Checker is an open-source tool that evaluates Software Bill of Materials (SBOM) documents to see if they meet formal transparency standards. Before this Google Summer of Code project, the tool read these files using a simple flat scan. It looked at every component listed in the document from top to bottom without understanding how they were connected.

This flat scanning method caused several critical problems. If a tool generated an SBOM that contained leftover, disconnected garbage data, the conformance checker would falsely fail the entire file. Furthermore, if a document was missing an essential dependency but still had a relationship pointing to it, the checker lacked the graph awareness to flag the broken link.

The primary goal of my project was to fix these vulnerabilities by completely redesigning how the tool discovers components. I set out to replace the flat scan with a Breadth-First Search graph traversal engine. By starting at the root of the document and following explicit relationship links, the tool can now isolate disconnected elements and accurately detect missing dependency targets.

Another major objective of my project was to expand the tool to support emerging European regulations. I set out to build a dedicated conformance module for the German Federal Office for Information Security (BSI) Technical Guideline TR-03183-2. This standard is much stricter than previous checklists and requires the tool to validate specific cryptographic hashes and deployment URIs.

Finally, I aimed to improve the overall architecture and user experience of the tool. I wanted to decouple the graph structural issues from the high-level compliance results. This way, users can see detailed warnings about broken graphs in their terminal or HTML reports without automatically failing their minimum elements checklist. I also planned to refactor the core codebase using design patterns to make it modular and easier to maintain for future contributors.

## 2. Key Contributions & Implementation

### Graph-Based Element Traversal and Structural Reporting
I replaced the old flat-file search method with a Breadth-First Search graph traversal engine. For SPDX 2 documents, the engine follows the main document relationship to locate top-level packages and then traces all outgoing dependency links. For SPDX 3 documents, it navigates through the root elements and composition relationships. This new approach allows the tool to mathematically isolate elements that are present in the file but completely disconnected from the actual software tree. I also built independent reporting layers so that these disconnected elements and any missing dependency pointers are shown as clear structural warnings in the terminal, JSON payloads, and HTML reports, without falsely failing the core compliance checklist.

### BSI TR-03183-2 Conformance Checker
I developed a dedicated conformance checker to enforce the strict requirements of the BSI TR-03183-2 guideline for both SPDX 2 and SPDX 3 documents. This module validates the presence of SHA-512 cryptographic hashes for deployable packages and ensures that strict concluded license expressions are provided. While building this checker, I found conflicts between the regulatory examples provided by BSI and the official SPDX 3 model. To ensure the tool processes valid data without crashing, I made specific design decisions, such as evaluating deployable URIs inside external reference arrays and requiring concrete subclasses instead of abstract artifact classes for source code URIs.

### Adapter Pattern Architectural Refactor
As the project grew, the main checking file became incredibly bloated and difficult to maintain, exceeding a thousand lines of code. To fix this, I completely refactored the core architecture by introducing the Adapter Pattern. I created dedicated adapter classes for SPDX 2 and SPDX 3 formats to handle all the format-specific data extraction. The main checker now acts simply as an orchestrator that delegates tasks to these adapters. This refactor drastically reduced the size of the main file, made unit testing much easier, and ensures that future developers can add support for new formats without rewriting the core logic.

### Core Bug Fixes and Robustness Testing
During the implementation phase, I discovered a critical bug in how the tool handled relationships with multiple targets in SPDX 3. I rewrote the utility functions to properly unbox proxy lists, successfully eliminating ghost identifiers without breaking older legacy tests. Additionally, I wanted to guarantee that the tool would not crash when analyzing messy data in the real world. I built a dedicated robustness testing harness and ran it against hundreds of real-world SBOM files sourced from a research dataset. I then integrated a diverse subset of these files directly into the repository to ensure continuous stability.

## 3. Pull Requests & Deliverables

I successfully delivered all planned features for my project and pushed several additional bug fixes to improve the stability of the repository. Every piece of code I wrote was covered by unit or integration tests to guarantee long-term reliability.

Below is a complete list of my pull requests submitted to the `spdx/ntia-conformance-checker` repository. It includes my final documentation updates as well as a dynamic module loader feature that was fully developed but ultimately closed because the maintainers decided to handle the functionality in an upstream library instead.

| Pull Request | Description | Status |
| --- | --- | --- |
| **[#430](https://github.com/spdx/ntia-conformance-checker/pull/430)** | Update documentation, FAQ, and changelog for GSoC 2026 contribution | Open |
| **[#429](https://github.com/spdx/ntia-conformance-checker/pull/429)** | Refactor BaseChecker using Adapter Pattern to resolve Pylint too-many-lines | Open |
| **[#428](https://github.com/spdx/ntia-conformance-checker/pull/428)** | Add BSI TR-03183-2 conformance checker for SPDX 3 | Merged |
| **[#413](https://github.com/spdx/ntia-conformance-checker/pull/413)** | Add graph validation reporting part | Merged |
| **[#412](https://github.com/spdx/ntia-conformance-checker/pull/412)** | Implement graph-based element discovery for SPDX 2 & 3 | Merged |
| **[#408](https://github.com/spdx/ntia-conformance-checker/pull/408)** | Implement version-aware dynamic loading for SPDX 3.x bindings | Closed |
| **[#403](https://github.com/spdx/ntia-conformance-checker/pull/403)** | Update CHANGELOG for SPDX 3 relationship targets fix | Merged |
| **[#398](https://github.com/spdx/ntia-conformance-checker/pull/398)** | Handle list cardinality in spdx3 relationship targets | Merged |
| **[#352](https://github.com/spdx/ntia-conformance-checker/pull/352)** | Add real-world SBOM robustness tests | Merged |

*See full details in the [Google Docs](https://docs.google.com/document/d/1faoLriEnLy5wlubmho-TZGrtlgPBHOWm1H20P8moKxk/edit?usp=sharing)*

## 4. Challenges & Lessons Learned

Entering the Google Summer of Code program with zero open-source experience was my biggest initial challenge. I did not know how to navigate a large, complex repository. When my mentor first asked me to simply study the codebase and write documentation, I was a little disappointed because I wanted to write code immediately. However, I quickly realized this was a valuable lesson. Taking the time to read and document the existing architecture gave me a solid foundation and revealed the actual problems that needed solving, preventing me from jumping blindly into big changes.

As I started to understand the project, I became overwhelmed with ideas and tried to tackle everything at once. I spent a lot of time planning complex rule engines and future optimizations, which resulted in very little meaningful progress. My mentor quickly noticed this and taught me the importance of narrowing my focus. I learned to pick one specific problem, like the graph traversal feature, and build a working system first before trying to make it perfect. This shift in mindset allowed me to successfully deliver major features without getting stuck on unnecessary details.

Working on a large-scale project also taught me the strict realities of professional software development. I had no prior experience using static types in Python or following strict linting rules. After failing several continuous integration pipelines and struggling to track down vague bugs, I finally understood why these standards exist. I learned to appreciate strict type hinting and pylint regulations, as they make code reviews much easier and keep complex systems running reliably.

During the early stages, I also relied heavily on AI tools to brainstorm and write contents for like PR messages. However, my mentor pointed out that while AI is a useful tool in a regular job, an internship like GSoC is a rare opportunity to sharpen my own mind. Furthermore, AI often struggled with the newest SBOM standards because it relied on outdated information. I realized that investing the time to read the actual regulatory documents by myself was far more valuable than writing prompts. Digging into the raw specifications helped me spot actual flaws and gave me the deep, genuine understanding required to build accurate compliance checkers.

This deep reading paid off when I had to translate written regulatory guidelines into strict machine-readable code. When building the BSI checker, I noticed that the examples in the official regulatory document conflicted with the actual SPDX 3 data model. For instance, the BSI examples used an abstract class for source code URIs and placed deployable URIs in the wrong fields. I learned how to navigate these ambiguities by making careful design decisions that respected both the intent of the regulation and the strict rules of the software model.

Looking back, this program was incredibly challenging but deeply rewarding. Every mistake and failure made me a stronger developer. I am incredibly proud to have transitioned from someone who just uses open-source software to a confident contributor who helps build tools for the wider tech community.

## 5. Future Work

When I initially submitted my proposal, my scope looked completely different. My original plan was to build support for SPDX 3.1 RC1 bindings, create a YAML-based rule engine, and implement the draft CISA 2025 Minimum Elements checker. However, open-source development is highly dynamic, and my roadmap naturally evolved with the guidance of my mentors.

Other contributors had already opened excellent pull requests for the YAML engine and the SPDX 3.1 bindings, and I did not want to duplicate their hard work. Additionally, the CISA 2025 standard was not yet finalized. Because of this, my mentors and I decided to pivot my focus. I shifted to the BSI TR-03183-2 standard, which has massive potential in the European market, and dedicated the rest of my time to solving the complex graph traversal problem. This pivot ultimately made my contribution much more unique and impactful.

I plan to continue contributing to this project long after the Google Summer of Code program officially ends. Based on the experience I gathered while working on this project, I realized the following areas are great opportunities for future work to make the tool even stronger:

1. **CISA 2026 Conformance Checker:** The official CISA 2026 minimum elements document was released very recently. Because it was published so close to the program deadline, I decided not to rush the implementation to ensure the codebase remains stable and well-tested. I have already started researching the specification mappings and plan to submit a dedicated pull request for this checker soon.
2. **SPDX Online Tools Integration:** I plan to coordinate with the upstream maintainers to integrate the new BSI checker into the SPDX Online Tools web application, ensuring the new `<div class="conformance-graph">` structural warnings display beautifully on the web.
3. **Multi-Root SBOM Traversal:** Currently, the new Breadth-First Search graph traversal engine evaluates a single primary software tree. In the future, I want to expand the engine and the Adapter Pattern to gracefully handle complex SPDX 3 documents that contain multiple distinct SBOM roots within the same file.


## 6. Acknowledgements

I want to express my deepest gratitude to my mentors, Arthit Suriyawongkul and Mohammad-Ali A'râbi. Their exceptional guidance, patience, and high technical standards were absolutely crucial to my success this summer. Arthit provided incredibly detailed code reviews and helped me understand the best practices of Python development, software design, and blast-radius management. Mohammad-Ali was always there to offer support, check on my progress, and ensure I had everything I needed to keep moving forward. I also want to thank the SPDX community, The Linux Foundation, and the Google Summer of Code program for giving me this amazing opportunity to learn and grow as an open-source contributor.