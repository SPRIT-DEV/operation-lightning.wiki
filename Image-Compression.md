### Setup
Setting up the image compression with parcel requires nothing more than a new file which serves as config for the image compression library [imagemin](https://github.com/imagemin) and installing the required npm package. 

Which is both explained here: [parcel-plugin-imagemin](https://github.com/DeMoorJasper/parcel-plugin-imagemin).

As this is a npm package and the config is committed, you won't have to set up anything additionally, just running `npm install` will install the plugin.
 
### Usage
Whenever running `npm run build` all images will get compressed now, which slightly increases the build time but reduces the image file size.

**Caution:** Image compression is only done on production builds, to improve rebuild speed in dev mode.

### Example
* ***before***: `./dist/logo.png` **22,33KB**
* ***after***: `./dist/logo.png` **3,73KB**

### Comparison
Checkout this [link](https://drive.google.com/open?id=1EGLcJJtv7gVZBNdfKKxMKm6yUKwtHdXx) to see the file before compression (left) and after the compression (right).