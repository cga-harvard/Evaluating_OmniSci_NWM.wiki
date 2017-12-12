# Output Files Details

* _Time that model was initialized: :model_initialization_time, ssn:valid_time_
* _Time that model predicts: model_output_valid_time, ssn:phenomenon_time_
* _Time that model finishes and generates output (only in file timestamp, not in file), ssn:result_time_

## Analysis & Assimilation: 
Hourly predictions (marked 0h50 to 17h50 for model times ~0-17h) (1 hour latency) -> 70 million rows / day

e.g. nwm.t00z.analysis_assim.channel_rt.tm00.conus.nc 
tm-00 50 min before file time
tm-01 1:50 before file time
tm-02 2:50 before file time

## Short-range: 
Hourly forecasts (marked 01h55 to 17h44 for model times 0-16h) for 1-18 hours in the future with ~2 hour latency = 16 hours from present -> 650 million rows / day
e.g. nwm.t00z.short_range.channel_rt.f001.conus.nc is a channel prediction for 1 hour in the future


## Medium-range: 
4 x day for 0-10 days -> 110 million rows / day
Predictions made every 6 hours (6h, 12h, 18h) for every 3 hours in the future up to 240 hours with 6-hour latency
e.g. nwm.t00z.medium_range.channel_rt.f003.conus.nc

## Long-range: 
daily, 0-30 days -> 85 million rows / day
Predictions are made daily from 4 different models for every 6 hours up to 720 hours with 19 hour latency, (only for channels and 1km grid params)
e.g. filename for 6 hour channel prediction made at 6pm by model 1: nwm.t00z.long_range.channel_rt_1.f006.conus.nc

Complicated by each different model being output at different times during the day, e.g. approximately
* Mem 1: 18h, 01h +1day, 06h +1day, 13h +1day (Model times of ~ 0h, 6h, 12h, 18h)
* Mem 2: 12h, 15h45, 21h45, 03h48 +1day (Model times of ~ 0h, 6h, 12h, 18h)
* Mem 3: 12h, 15h39, 21h43, 03h38 +1day (Model times of ~ 0h, 6h, 12h, 18h)
* Mem 4: 12h, 15h45, 21h45, 03h48 +1day (Model times of ~ 0h, 6h, 12h, 18h)

_Extract from file information for nwm.t00z.long_range.land_4.f024.conus.nc:_

     int time(time=1);
      :units = "minutes since 1970-01-01 00:00:00 UTC";
      :long_name = "valid output time";
      :standard_name = "time";
      :_ChunkSizes = 1048576; // int
      :calendar = "gregorian";
      :_CoordinateAxisType = "Time";

     int reference_time(reference_time=1);
      :units = "minutes since 1970-01-01 00:00:00 UTC";
      :standard_name = "forecast_reference_time";
      :long_name = "model initialization time";
      :_CoordinateAxisType = "RunTime";

    // global attributes:
     :TITLE = "OUTPUT FROM HRLDAS v20150506";
     :model_initialization_time = "2017-11-16_00:00:00";
     :model_output_valid_time = "2017-11-17_00:00:00";
     :Conventions = "CF-1.6";
     :_CoordSysBuilder = "ucar.nc2.dataset.conv.CF1Convention";

# Datasets:

## Hydro Channel Network

2.7 million features with ~8 attributes + geometry

* Record ID
* Model ID
* Phenomenon (predicted) Time
* Result (model run or result) Time
* Segment ID
* Streamflow (streamflow, m3/sec)
* Streamflow data assimilation increment (nudge, m3/sec)
* Stream velocity (velocity, m/s)
* Channel inflow (q_lateral, m3/sec)

***

## Reservoirs

~1200 reservoirs with water surface elevation

* Record ID
* Model ID
* Phenomenon (predicted) Time
* Result (model run or result) Time
* Reservoir ID
* Reservoir water surface elevation (elevation, m)
* Reservoir inflow (inflow, m3/sec)
* Reservoir outflow (outflow, m3/sec)

***

File "nwm.t00z.analysis_assim.reservoir.tm00.conus.nc"
File type: Hierarchical Data Format, version 5
 
netcdf file:/Users/jlieberman/Downloads/nwm.t00z.analysis_assim.reservoir.tm00.conus.nc {
  dimensions:
    reference_time = 1;
    time = UNLIMITED;   // (1 currently)
    feature_id = 1260;
  variables:
    float inflow(feature_id=1260);
      :coordinates = "latitude longitude";
      :mising_value = -8.9999998E15; // double
      :valid_range = -10000, 10000; // int
      :_FillValue = -8.9999998E15f; // float
      :units = "m3 s-1";
      :long_name = "Lake Inflow";

    float outflow(feature_id=1260);
      :long_name = "Lake Outflow";
      :coordinates = "latitude longitude";
      :mising_value = -8.9999998E15; // double
      :valid_range = -10000, 10000; // int
      :_FillValue = -8.9999998E15f; // float
      :units = "m3 s-1";

    float elevation(feature_id=1260);
      :mising_value = -8.9999998E15; // double
      :valid_range = -100, 25000; // int
      :_FillValue = -8.9999998E15f; // float
      :units = "m";
      :long_name = "Water Surface Elevation";
      :coordinates = "latitude longitude";

    int reference_time(reference_time=1);
      :long_name = "model initialization time";
      :standard_name = "forecast_reference_time";
      :units = "minutes since 1970-01-01 00:00:00 UTC";
      :_CoordinateAxisType = "RunTime";

    float latitude(feature_id=1260);
      :long_name = "Lake latitude";
      :units = "degrees_north";
      :standard_name = "latitude";
      :_CoordinateAxisType = "Lat";

    int time(time=1);
      :mising_value = -8.9999998E15; // double
      :units = "minutes since 1970-01-01 00:00:00 UTC";
      :long_name = "valid output time";
      :standard_name = "time";
      :_ChunkSizes = 1048576; // int
      :calendar = "gregorian";
      :_CoordinateAxisType = "Time";

    float longitude(feature_id=1260);
      :standard_name = "longitude";
      :long_name = "Lake longitude";
      :units = "degrees_east";
      :_CoordinateAxisType = "Lon";

    int feature_id(feature_id=1260);
      :long_name = "Lake COMMON ID";
      :comment = "ComID from NHDPlusV2 waterbody layer";

  // global attributes:
  :featureType = "timeSeries";
  :proj4 = "+proj=longlat +datum=NAD83 +no_defs";
  :model_initialization_time = "2017-11-07_21:00:00";
  :model_output_valid_time = "2017-11-08_00:00:00";
  :esri_pe_string = "GEOGCS[GCS_North_American_1983,DATUM[D_North_American_1983,SPHEROID[GRS_1980,6378137.0,298.257222101]],PRIMEM[Greenwich,0.0],UNIT[Degree,0.017453292519943295]]";
  :Conventions = "CF-1.6";
  :_CoordSysBuilder = "ucar.nc2.dataset.conv.CF1Convention";
}

## Inundation grid

250m grid over CONUS with same forecast frequency up to medium range -> ~3 million locations -> 1 billion rows 
* Record ID
* Model ID
* Phenomenon (predicted) Time
* Result (model run or result) Time
* Ponded water depth (sfcheadsubrt, mm)
* Depth to soil saturation (zwattablrt, m)

## Snow / Runoff Grid 

1km grid over CONUS with forecasts up to long-range
* Record ID
* Model ID
* Phenomenon (predicted) Time
* Result (model run or result) Time
* Underground runoff (ugdrnoff, mm)
* Surface runoff (sfcrnoff, mm)
* Accumulated snowmelt (acsnom, mm)
* Snow water equivalent (sneqv, kg/m2)
* Total column soil moisture deficit (soilsat, fraction)
* Total canopy water storage (canwat, mm)
* Near surface soil moisture deficit, 40cm thickness (soilsat_top, fraction)
* Accumulated evapotranspiration (accet, mm)