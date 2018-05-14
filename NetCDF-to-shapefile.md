To make use of MapD geo spatial datatypes we converted NetCDF to shapefiles using the method below:

* Netcdf-> Xarray
* Xarray-> Pandas Dataframe
* Make sure that **geopandas** and **shapely** are installed properly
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


