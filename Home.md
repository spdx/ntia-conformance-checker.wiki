# Project overview:
The minimum constituent parts of an overall SBOM – referred to as NTIA’s minimum elements – are three broad, inter-related areas (Data Fields, Automation Support, Practices and Processes). These elements will enable an evolving approach to software transparency, capturing both the technology and the functional operation. The purpose of this project is to check if an SBOM document contains the minimum required data fields such as the supplier name, component name, component version, unique identifiers, dependency relationships, author of the SBOM, and timestamps.
# Abstract:
This project implemented a NTIA Conformance Checker that checks whether a software bill of materials (SBOM) in [SPDX](https://spdx.dev/) format conforms to the [NTIA](https://www.ntia.doc.gov/files/ntia/publications/sbom_minimum_elements_report.pdf)’s Minimum elements guidance.
# Phase 1: Building the [NTIA Conformance Checker](https://github.com/spdx/ntia-conformance-checker)
## Deliverables
* Implemented conformance checks for the document version, supplier name, component name, component version, unique identifiers, dependency relationships, author of the SBOM, and timestamps of an SBOM document. 
> Used the parse_anything library from [tools-python](https://github.com/spdx/tools-python) to parse the SBOM document before checking whether it conforms to the NTIA’s Minimum elements guidance. Used the ErrorMessages library from tools-python to record the parsing errors and missing elements within the document. 
* Support built in for different file types:
> File Formats: rdf, yaml, xml, tag, json, yml, and spdx. 
* Implemented a command line tool for the Ntia Conformance Checker.
> Used the Click library to create the command line interface.
* Automated test coverage more than 90%.
## Resources
* Project Repository:
> [ntia-conformance-checker.](https://github.com/spdx/ntia-conformance-checker)
* Pull Request:
> [Fixed the parse_file function in parse_anything.](https://github.com/spdx/tools-python/pull/223)
## Phase 2: Integrating the NTIA Conformance Checker into the SPDX Online Tool Deliverables
* Integrated the NTIA Conformance Checker into [spdx-online-tools](https://github.com/spdx/spdx-online-tools)
> Implemented a ntia_conformance_checker.html page on the [SPDX Online Tool](https://tools.spdx.org/app/) website.
> Updated base.html, about.html, validate.html, apps.py, core.py, urls.py, and views.py to incorporate the integration of the NTIA Conformance Checker.
## Resources
* Pull Request:
> [Added the NTIA Conformance Checker to the SPDX Online Tools.](https://github.com/spdx/spdx-online-tools/pull/391)
## A note to my mentors
Firstly, I want to thank my mentors [@licquia](https://github.com/licquia), [@nishakm](https://github.com/nishakm), [@goneall](https://github.com/goneall), and [@kestewart](https://github.com/kestewart) for their continuous guidance and support. Thank you guys so much for supporting and helping me throughout the project! I know it is only 12+ program but I really enjoyed every single meeting we had. As someone who has never contributed to open source prior to GSoC, I think you guys really did a great job with introducing me to open source. It was an absolute pleasure working with you and I will try to stay connected with the community in the future!


