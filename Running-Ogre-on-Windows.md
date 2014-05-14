1. Install [Node](http://nodejs.org).
2. Install the core GDAL libraries installed for your architecture.
 - I've had success with getting the gdal-*-*.*-core.msi packages at http://www.gisinternals.com/sdk/.  Here is a download page for Windows 8 x64: http://www.gisinternals.com/sdk/PackageList.aspx?file=release-1600-x64-gdal-1-11-0-mapserver-6-4-1.zip
3. Launch GDAL Command Prompt
 - Optionally you can add ogr2ogr to your PATH to use other Command Prompt tools
4. Run `npm install -g ogre`
5. Run `ogre`
6. Visit http://localhost:3000 in your favorite browser