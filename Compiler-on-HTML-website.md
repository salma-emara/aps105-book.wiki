There are many ways to develop an online compiler, but all method will require a server to run the code at. Running code at a server requires security.

[Creating an online compiler](https://dev.to/nilmadhabmondal/let-s-develop-an-online-code-editor-compiler-like-hackerrank-3k0l)

It is enough to embed an online compiler I believe as a first step. Maybe later we can link it to there ECF accounts, and save all the examples in their ECF accounts.

[Embed an online compiler in HTML](https://www.geeksforgeeks.org/embedding-an-online-compiler-into-a-website/)

**Summary**

```
<div data-pym-src="EMBEDDED_URL?stdin=1&arg=0"></div>

 <!-- This script tag contains the 
        javascript code in the written URL -->
<script src="https://www.jdoodle.com/assets/jdoodle-pym.min.js"
        type="text/javascript"></script>
```