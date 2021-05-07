# Initial creation

The original/commented files are inside the docs/synoextjsdocs-source.tar.gz file.
JSduck is required to generate the documentation

To generate the documentation, the steps are quite simple :
- tar -xvf synoextjsdocs-source.tar.gz 
- cd SynoExtJSDocs
- jsduck syno/ --output docs --welcome=welcome_page.html --guides=guides.json

To generate the apps documentation, the steps are as below :
- tar -xvf synoappsdocs-source.tar.gz
- cd SynoApps
- jsduck 3rdparty/ modules/ --output docs --welcome=welcome_page.html --guides=guides.json


# How the documentation is enriched

The steps to enrich the API documentation is as below : 
- If possible, before enriching the documentation, the SimpleExtJSApp application will be updated to contain the additional GUI component
- Add comments for the desired DSM component in the corresponding source file in the "syno" directory 
- Identify if this component extends from ExtJS 3.4 component 
- If so, copy the corresponding ExtJS 3.4 source file from the "ext-3.4.1/src/" directory to the "syno/scripts/ext-3.4/src/" directory by applying the same directory structure
- Follow the next steps described in "how the documentation is generated"

That's it ! <br>

Below is an example of comments added which will be used during the documentation generation : <br>

```javascript
/**
 * @class SYNO.SDS.VideoStation2.AppBackupEdit.Panel
 * @extends SYNO.ux.FormPanel
 * VideoStation backup edit panel class
 *
 */