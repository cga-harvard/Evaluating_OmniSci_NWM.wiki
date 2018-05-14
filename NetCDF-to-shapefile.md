To make use of MapD geo spatial datatypes we converted NetCDF to shapefiles using the method below:

* Netcdf-> Xarray

Xarray:  xarray is an open source project and Python package that aims to bring the labeled data power of pandas to the physical sciences, by providing N-dimensional variants of the core pandas data structures.

https://xarray.pydata.org/en/stable/

* Xarray-> Pandas Dataframe

Pandas: pandas is an open source, BSD-licensed library providing high-performance, easy-to-use data structures and data analysis tools for the Python programming language.

https://pandas.pydata.org/

* Make sure that **geopandas** and **shapely** are installed properly

Geopandas: GeoPandas is an open source project to make working with geospatial data in python easier. GeoPandas extends the datatypes used by pandas to allow spatial operations on geometric types. 
http://geopandas.org/

Shapely: Geometric operations are performed by shapely. 
http://toblerity.org/shapely/

Fiona: Geopandas further depends on fiona for file access
http://toblerity.org/fiona/

* Add Geometry column to the dataframe using shapely library and  using function construct "lambda":

_from shapely.geometry import Point_

_# combine lat and lon column to a shapely Point() object_

_df['geometry'] = df.apply(lambda x: Point((float(x.lon), float(x.lat))), axis=1)_

* Now, convert the pandas DataFrame into a GeoDataFrame. The geopandas constructor expects a geometry column which can consist of shapely geometry objects, so the column we created is just fine:

_import geopandas_

_df = geopandas.GeoDataFrame(df, geometry='geometry')_

* To dump this GeoDataFrame into a shapefile, use geopandas' to_file() method (other drivers supported by Fiona such as GeoJSON should also work):

_df.to_file('MyGeometries.shp', driver='ESRI Shapefile')_

* Import this shapefile to MapD using:

_COPY streams FROM '/home/simon.eves/Downloads/MyGeometries.shp' WITH (geo='true');_


