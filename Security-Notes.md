**Security Notices**

This page holds security related notices.

**2020-09-23 Concerns versions 4.0.0-4.0.2 beta 7**

In version 4.0.0, May 2018, a change was introduced where embedded base64 content was rendered in an iframe without an active sandbox. Before this version only base64 PDF content was allowed to do this. When an iframe is not sandboxed, it is possible that maliciously crafted base64 contents impose a security risk.

This has been addressed first in version 4.0.2 beta 8, September 2020 and mitigated in the following way:

1. The sandbox attribute is added to any base64 iframe other than application/pdf

2. The sandbox attribute is not supported before Internet Explorer 9. To avoid potentially unsafe contents in older versions of Internet Explorer 9 and before, a switch has been added that prevents iframes under these browser versions entirely. 

**Due to this potential vulnerability, users of versions 4.0.0 through 4.0.2 beta 7 of the stylesheet are encouraged to upgrade to version 4.0.2 beta 8 or up. As always: please test in your own environment.** Click to go the [latest release](../releases/latest).

Tested against Microsoft Internet Explorer 9, 10, 11, Microsoft Edge (before and after move to chromium), Google Chrome, Firefox, Safari (macOS), and Mobile Safari (iOS)