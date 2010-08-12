## How to install ogr2ogr from source on CentOS (RHEL)

### Install the following packages:
```sh
yum install gcc-c++
yum install gcc
yum install libpng
yum install libtiff
```
### Build latest proj4
```sh
wget http://download.osgeo.org/proj/proj-4.7.0.tar.gz
tar -zvxf proj-4.7.0.tar.gz
cd proj-4.7.0
./configure
make
make install
```
### Build latest gdal
```sh
wget http://download.osgeo.org/gdal/gdal-1.7.2.tar.gz
tar -zvxf gdal-1.7.2.tar.gz
cd gdal-1.7.2
./configure --with-static-proj4=/usr/local/lib --with-threads --with-libtiff=internal --with-geotiff=internal --with-jpeg=internal --with-gif=internal --with-png=internal --with-libz=internal
make
make install
```
### Making ogr2ogr globally accessible
```sh
ln -s /usr/local/bin/ogr2ogr /usr/local/ogr2ogr
```
