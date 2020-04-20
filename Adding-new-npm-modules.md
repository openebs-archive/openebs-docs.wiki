```
#Update the package.json (Netlify picks up from here)
#For travis to work, you need to add the module to node_modules and commit
#Follow the REAMDE to run local build.
cd website
npm install --save <npm-module-name>
#Verify that website is getting built. 
npm run build 
#Commit the changes. 
```