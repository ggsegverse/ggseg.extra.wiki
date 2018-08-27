Welcome to the ggbrain wiki!

In this wiki, we will focus on describing how to provide the package with more atlases.

Creating new data.frames with atlas information, is a slightly labourious task, as it involved several steps.

**1. Create a base raster image (png) that will serve as your template.**
This will need to as "flat" an image as possible. i.e. have no shading effects or the like.
You should also know the actual number of colours the image contains for the next step.

**2. Turning raster image to vector (svg)**
This step requires the use of a program that can detect the contours of the colours in the raster image, and convert each into a vector.
We have tried using online converters, Inkscape and several packages in R to do this, but by far Adobe Illustrator is the most effective in doing this.
We recommend [this](https://www.youtube.com/watch?v=NAQ2S_4ElC8) video tutorial on how to do this in illustrator, if you have the program available. 

As noted, we have tried several other options, Inkscape does a fair job with its `trace bitmap` function, but requires much more manual labour after conversion. Illustrator requires minimal to none.

If you know of any other solution that may work, please let us know, so we can test it out.

**3. Turn vector graphic to GIS**
Working with vector graphics in R is possible, but we found it to be a little tedious. This is why we opted for converting the vector graphic into shape-files that use geograpical coordinates. 

**4. Turn GIS to data.frame**
The GIS data may be loaded into R using OGR reading packages, and then fortified into a data.frame using ggplot2. This will create a data.frame ready for plotting!

**5. Add information on regarding the polygons.**
Each polygon (id) in the data.frame represents on of the vectors from the svg. 
Each of these need information on their hemispheres, side (lateral,medial etc), in addition to the name of either the topographical area or the network they belong to

As a minimum, the data.frame must contain the columns:
lat = x-axis coordinates
long = y-axis coordinates
area = name of network or topographical region
hemi = hemisphere the polygon is in
side = which side the of the brain the polygon is viewed from (lateral, medial, axial or sagittal)
label = the label used in the software the atlas is taken from (Freesurfer for instance has internal labels for its atlases like `lh_transverse` for left transverse in the DKT atlas.)


