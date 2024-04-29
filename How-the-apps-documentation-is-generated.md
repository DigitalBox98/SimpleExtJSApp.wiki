Clone the repo https://github.com/DigitalBox98/SynoAppsDocs

The original/commented files are inside the docs/synoappsdocs-source.tar.gz file.

To generate the documentation, the steps are quite simple :
- tar -xvf synoappsdocs-source.tar.gz 
- cd SynoAppsDocs
- jsduck 3rdparty/ modules/ --output docs --welcome=welcome_page.html --guides=guides.json

The documentation is now available in the "docs" folder via the index.html page