# Site loader guide

Here we demonstrate the ability of `gplanetary_nav` to handle multiple terrain map types. We use the "JEZ5_sample" dataset (downloaded as explained in the wiki's home page) as an example. This dataset contains maps of a specific area in Jezero Crater, Mars, at a spatial resolution of 5m/pixel.

## Layer system description

The dataset's `settings.yaml` stores metadata about the dataset and indicates which maps to load under the `layers` collection:

```yaml
# JEZ5_sample/settings.yaml

# Coordinates of the current site, only for ephemeris queries, if needed
# We use astroquery's HorizonsClass conventions
# https://astroquery.readthedocs.io/en/latest/jplhorizons/jplhorizons.html
center_longitude: -77.5031
center_latitude: 18.4386
reference_body: Mars
misc_metadata: null

# No-go processing parameters
nogo_processing:

    # Kernel dimensions for a binary dilation operation
    inflation_kernel_dim: null # null, 3, 5, etc.

    # Whether clusters/islands of free space surrounded by no-go regions
    # are also no-go
    free_island_is_nogo: True

    # Free pixels with touching corners are in the same cluster/island
    islands_corners_connect: False

    # Whether pixels along the map border are no-go
    border_is_nogo: True

layers:
    # Elevation, values must be meters
    dem:
        fpath: dem.tif
        min_val: null   # minimum elevation, in meters
        max_val: null   # maximum elevation, in meters

    # Slope magnitude
    slope:
        fpath: slope.tif
        units: deg      # raster units ('deg' or 'rad' allowed)
        max_val: 30     # maximum slope in raster units

    # Slope orientation ("aspect")
    aspect:
        fpath: aspect.tif
        units: deg      # raster units ('deg' or 'rad' allowed)
    
    # Cummulative (rock) Fractional Area
    cfa:
        fpath: cfa.tif
        # normalization constant to convert input raster values to [0,1]
        cfa_norm_factor: 10000
        max_cfa: 0.2    # maximum cfa (between 0 and 1)
    
    # Raster storing integer terrain labels, indexing starting at 0
    terrain:
        fpath: terrain.tif
        labels: !include terrain_labels_spoc.yaml      # optional
        avoid: # terrain labels to avoid
            - 16
            - 17
            - 255 

    # Name of all additional integer no-go rasters (0=free, 1=obstacle)
    nogo:
        - nogo_human.tif
    
    # Any other raster to load. Must have the same UTM coordinate reference
    # system as the above maps, but could have a different resolution, extent,
    # and could be color (i.e. have 3 channels)
    other:
        - mosaic.tif
```

The library loads each map as a "layer". Some layers have a specific type (dem, slope, aspect, cfa, terrain and nogo) while other layers have a generic type (unoriginally called "other" layers). The loader does not require all the layer types to be defined - we're simply providing an example covering all supported layer types.

Different arguments can be provided with different layer types:

- **dem**: Digital Elevation Model (DEM) expressed in meters above the reference ellipsoid/sphere of the planetary body. Raster data type: float.
    - *fpath*: name of the corresponding .tif file name
    - *min_val*: minimum valid elevation value (pixels with a lower value are considered invalid and thus, no-go). Default is null, meaning no threshold.
    - *max_val*: maximum valid elevation value (pixels with a higher value are considered invalid and thus, no-go). Default is null, meaning no threshold.

- **slope**: slope magnitude raster, typically pre-generated using the elevation model. Raster data type: float.
    - *fpath*: name of the corresponding .tif file name
    - *units*: Units of the raster values. deg (degrees) or rad (radians)
    - *max_val*: maximum drivable slope in raster units. Anything above is considered as no-go. Default is null

- **aspect**: slope heading, typically pre-generated using the elevation model. Raster data type: float.
    - *fpath*: name of the corresponding .tif file name
    - *units*: Units of the raster values. deg (degrees) or rad (radians)

- **cfa**: Cummulative Fractional Area (CFA), which characterises large rock density on the surface. Raster data type: integer or float.
    - *fpath*: name of the corresponding .tif file name
    - *cfa_norm_factor*: the CFA number should be expressed as a number between 0 (no rocks) and 1 (surface fully covered in rocks). The input raster values are divided by this number to express the CFA data in the 0..1 range. Default is 1.0 (no normalization).
    - *max_cfa*: the maximum drivable cfa (float between 0 and 1). Anything above is considered as no-go. Default is 1.0.

- **terrain**: terrain classes/categories. Classes are assumed to be numbered in sequential order starting at 0 (0,1,2,...). A category of 255 is assumed to represent invalid data. Raster data type: integer. 
    - *fpath*: name of the corresponding .tif file name
    - *labels*: a list of class number: class name (label). Default is null. It is possible to store this argument as a separate yaml file and automatically include it in the current file at load time using the following syntax: `!include <labels_filename>.yaml`
    - *avoid*: list of terrain classes to avoid. Default is null.

- **nogo**: list of no-go file names to load. Each raster should be integer-valued, using 0 to represent free areas and 1 to represent no-go areas.

- **other**: list of any other raster to load. They should share the same reference system as the previous rasters, but they can have different resolutions or extent as they are mainly used for plotting/visualization purposes.

> The library supports any number of "nogo" and "other" layers. Only one map of the other types (dem,slope,aspect,cfa,terrain) can be loaded at a time.

## Loading the layers

The site loader only requires the path to the dataset in question as argument. It only loads layers specified in the dataset's `settings.yaml`. 

```py
import os
from pathlib import Path
from gplanetary_nav.site.loader import load as site_loader

dirpath = Path(os.environ.get('GNAV_DATASET_PATH'), "JEZ5_sample")
site = site_loader(dirpath)

site.plot_all()  # plot all layers loaded
```

![](media/layers.png)

Every layer object contains the data from the corresponding GeoTIFF raster (first column) and a corresponding no-go map. For example, the slope no-go map identifies locations where the maximum slope threshold is exceeded, the terrain no-go map identifies terrain classes to be avoided, and so on. All these no-go maps are combined (using a pixel-wise OR operation) into a single layer called "nogo" (second to last row in the figure above) and further processed (see dedicated section below). The last row/layer ("mosaic") is an "other"/generic layer and does not influence the combined no-go map calculation.

## Accessing the layers

The `layers` dictionary stores every specific layer instance:

```py
site.layers.keys()
# dict_keys(['dem', 'slope', 'aspect', 'cfa', 'terrain', 'nogo_human', 'nogo'])
```

The raster and no-go map (all expressed as numpy arrays) associated with a layer instance can be accessed the following way:

```py
layer_raster = site.layers['dem'].get_raster()
layer_nogo = site.layers['dem'].get_nogo()
```

Specific site attributes were created to conveniently access the raster of specific layers (dem, slope, aspect, cfa, terrain and nogo): `site.dem`, `site.slope`, etc.

"Other" layer instances are stored in a `other_layers` dictionary:

```py
site.other_layers.keys()
# dict_keys(['mosaic'])
```

> The layers of type "nogo" retain the names of their corresponding input maps. Since the layer name "nogo" is reserved for the combined layer of all no-go rasters, the "nogo.tif" input filename is not permitted. 

## Site loader demonstrations

Refer to the [`05-site_loader_demo.ipynb`](../blob/main/docs/05-site_loader_demo.ipynb) notebook for demonstration of different functionalities with the site loader such as metadata extraction, layer plotting, layer manipulation, etc.

The [SiteLoader class source code](../blob/main/gplanetary_nav/site/loader.py) might also be helpful.

## A note about the "nogo" layer generation

Once the terrain maps are loaded and all no-go maps are combined, the obstacle regions are inflated using a square kernel of the size specified by `inflation_kernel_dim` (null or 1 means no inflation).

Additionally, small clusters/islands of *free* pixels (that is, pixels labelled 0 in all no-go maps) might be fully surrounded by no-go pixels. Examples include the bottom of steep-walled craters, the top of steep mountains and areas surrounded by dangerous terrain classes. By default, the site loader will automatically flag these "islands" of free space as no-go, as these are regions that cannot be visited by the rover. This feature is helpful in saving computation time and memory when using planning graphs or performing calculations with the irradiance data. To disable this functionality, set the `free_island_is_nogo` parameter to False.

Under the hood, this functionality is based on a labelling method that identifies all clusters of free space in the (yet unprocessed) nogo map. Two free pixels are considered part of the same cluster if they are side by side or one on top of the other. Free pixels touching at their corners are not considered part of the same cluster, unless `islands_corners_connect` is set to True. The largest cluster (the one with the most pixels) is kept and all pixels from other (smaller) clusters are labelled as no-go.

![](media/nogo_processing.png)

Lastly, geometric raster calculations (such as slope or aspects map generation) sometimes result in undefined behavior on extremity pixels. Setting `border_is_nogo` to True prevents navigation planning on the edge of maps.