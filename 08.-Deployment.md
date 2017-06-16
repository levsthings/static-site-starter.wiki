_This article covers the strategy for deployment of static pages which are developed by `static-site starter`._

Granted, you followed the previous articles explaining how to compile a production build, you should end up with a `dist/` directory that is ready to be served on various static site hosting solutions like, Surge, Netlify, Firebase etc.

Before deployment, you should run `yarn serve` and see if everything looks and works as you expected. Use this common checklist:

1. Is the static-server serving the website as you expected? Does the website work like intended? 
2. Are all the assets like JS,CSS,Images etc. being served from the correct resources?
3. Does everything look correct in the `dist` folder? Do you see all the necessary files including manifest, favicon etc.?
4. Are all the files minified? If in doubt, compare the sizes to the originals which live in your `src/` directory.

Next steps..
Uploading to firebase..
Using cloudflare..
