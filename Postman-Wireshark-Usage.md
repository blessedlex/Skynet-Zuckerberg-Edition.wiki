# Postman Interceptor
Interceptor is an easy HTTP/HTTPS capture tool to use and is available as an extension on Google Chrome.
First, the extension must be installed [from here](https://chrome.google.com/webstore/detail/postman-interceptor/aicmkgpgakddgnaphhhpliifpcfhicfo?hl=en).
Once it's installed, you simply need to enable it in the extension's menu.
This extension can also capture cookies as well.
Postman offers more detail on the extension as well as integrated API functionality [in their tutorial](https://learning.postman.com/docs/sending-requests/capturing-request-data/interceptor/).

# Wireshark
Wireshark is a local application which captures packets at a low level.
It can be downloaded [from here](https://www.wireshark.org/) and is free to use.
Wireshark offers capturing of UDP/TCP packets and can distinguish the different protocols at use for each packet.
For example, Wireshark will recognize the flow of HTTP traffic, ARP requests, DNS packets, etc.
For HTTPS traffic, Interceptor should be used as it is encrypted, and Wireshark will only show the ciphertext.
More information can be found from [their online tutorial](https://www.wireshark.org/docs/wsug_html_chunked/ChapterIntroduction.html#ChIntroFeatures).