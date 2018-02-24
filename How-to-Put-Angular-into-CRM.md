# Preparation of an Angular Application for CRM Integration
Before you can deploy an Angular Application into the CRM environment, you must do a Production build. This is a necessary step for continued development as well. The purpose is to get the JavaScript packages transpiled from TypeScript on the server in the "Web Resources" folder. We will use a Fiddler trick via the _AutoResponder_ to further develop and debug the Angular SPA.

Before starting the build, we must make an adjustment to the `src/index.html` file. Open it in VS Code, and find the `base` element within "head". Notice that the `href` attribute is set to `/`. This is great for Angular Routing but very bad for CRM Web Resources. It turns all of the relative _href_s to start at the CRM Domain name instead of the CRM Instance and Solution with Web Resource folder. So, remove the forward-slash. And Save.

At the Command Prompt, issue the `ng build --prod --aot --output-hashing none` command. When it finishes running, you will have a new folder, `dist`. There are several files that will need to be deployed to the CRM folder using a special naming convention that allows the files to be easily replaced and tied together in a neat little package. On a side note, why not deploy the `dev` (or straight-up `ng build`) `dist` output? For one the `vendor` bundle is too large for CRM. So you need it minified and uglified to get the size down to the CRM 2016 limits. Besides the application will perform much better when the Web Resources are smaller. So moving along, let’s modify the `index.html` to work properly in CRM. Before we do this, be forewarned that the `ng build` owns the `dist` folder and will overwrite the output on the next build.
# CRM Deployment
Naming conventions are very important at this stage. Think of your Angular SPA as a Control. Place all of the bundles under the same Control folder in the CRM Solution Web Resources. Also place the `index.html` file there. This is important, because you will get name collisions with any other Angular SPA apps deployed to the same Solution. Putting all of the resources in the same folder also solves the problem of relative URL references.

In Web Resources, choose _New_. For Name, after the grayed out button with your prefix, enter `/`, then control-name, `/`, then bundle name into the Input field. The convention is `PREFIX/<control-name>/<bundle-name>`. For example `crmpref_/sampledialog/styles.bundle.css`. Follow this naming convention for all of the CSS and JS resources in the `dist` folder. Now do the same for the `index.html`.

Now you are ready to install the `crmpref_/sampledialog/index.html` Web Resource into an Entity Form. If you have followed all of the steps correctly, the Dialog will display when the _Open Dialog_ button is clicked just as when served from the `ng` command in the command prompt. At this point you have a sample application that displays a dialog and nothing more. So where is the CRM Integration? And what about debugging?
# CRM Debugging
You cannot properly integrate your Angular SPA into CRM without debugging, and a Production build is hardly the right place to start. So we will back up a little, or more properly go sideways. We will now use the `ng` command to generate a development build, and then side-load that into the CRM environment using Fiddler.

At the Command prompt, issue the following command: `xcopy dist fdist\`. This will create a copy of the sources to a folder not under `ng` control. Why is this important? Fiddler during side-loading via the AutoResponder holds files open, even when you turn off the AutoResponder and stop capturing. 2 steps forward, 1 step back. And so it goes. Now you are ready to create a Fiddler AutoResponder Rule and start debugging.
# Fiddler AutoResponder
Find the Fiddler _AutoResponder_ tab. Click it and Add a Rule.  In the Rule editor, you will create regular expression rules that route your `index.html` and your JavasScript bundles (no CSS in the dev build) to the CRM Web Resource requests. Note that all slashes and periods are back-slashed to avoid being interpreted as regex operators. So the pattern is `regex:`, followed by `.*` (any character, 0 or more), followed by the CRM prefix, followed by a forward-slash, followed by control-name, followed by a forward-slash, and followed by the file name. Whew. See, naming conventions are important. Start with the `index.html`. 
```
regex:.*crmpre_\/sampledialog\/index\.html
```
And map to the file in your `fdist` folder. Repeat for the bundles, with a change. We will capture the bundle name `(.*)` and feed it to the mapping via `$1`.
```
regex:.*crmpre_\/sampledialog\/(.*)\.bundle\.js
```
```
<Full path to fdist>\$1.bundle.js
```
Enable the Rules. Unmatched Requests passt - check. Export your rules so you can reload them later. Start capturing via Fiddler. Hit your CRM Entity page, and now it loads the `index.html` and bundles from your `fdist` folder. The only catch is that you must rerun `ng build` and `xcopy dist fdist\` each time you wish to test a code change. You can add a `debugger;` stop in your code, rebuild, and Xcopy. Then Ctrl-Shift-I in Chrome to Debug, F5 to refresh, and you should stop at your `debugger` statement.
