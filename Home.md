**Maintained by**: HL7 Structured Documents Work Group

Quick Links: [Manual](/HL7/cda-core-xsl#manual) - [Localization](/HL7/cda-core-xsl#localization) - [Parameters](/HL7/cda-core-xsl#parameters) - [Wiki](/HL7/cda-core-xsl/wiki) - [Release Notes](Revisions) - **[Security Notes](Security-Notes)**

## Intro
Provides general purpose display of CDA release 2.0 and 2.1 (Specification: ANSI/HL7 CDAR2) and CDA release 3 (Specification was pulled after ballot) documents. It may also be a starting point for people interested in extending the display. This stylesheet displays all section content, but does not try to render each and every header attribute. For header attributes it tries to be smart in displaying essentials, which is still a lot.

**Download link**: https://github.com/HL7/cda-core-xsl

**Documentation/manual**: https://confluence.hl7.org/display/SD/CDA+R2+Stylesheet

**License**: Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0

## Known issues
* Fix for Mobile Safari (iOS 6): doesn't support opening the table of contents
* Check additional structural vocabulary for CDA 2.1 (RIM 2.35) - NullFlavors already done
* Fix a problem where the footer div will not be rendered by browsers when an iframe exists (pdf usually)

## History
This stylesheet stands on the shoulders of giants. The stylesheet is the cumulative work of several developers; the most significant prior milestones were the foundation work from HL7 Germany and Finland (Tyylitiedosto) and HL7 US (Calvin Beebe), and the presentation approach from Tony Schaller, medshare GmbH provided at IHIC 2009. The stylesheet has subsequently been maintained/updated by Lantana Group (US) and Nictiz (NL).