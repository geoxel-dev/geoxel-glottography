# Atlas of the World's Languages as geoxel regions

This folder holds the language areas from the Glottography Consortium map digitisation 
project, converted to **geoxel** files. Currently Atlas of the World's Languages 
(Asher and Moseley 2007) is converted, see https://doi.org/10.5281/zenodo.18613195 
for the original digital records.

![screenshot of the region painter app](region-painter.jpg)


## geoxel

geoxel  represents a geographic region as a set of cells of the
S2 grid, a hierarchical subdivision of the sphere into roughly square cells, instead of
as a polygon. Large cells fill the interior and small cells trace the boundary. A
region in this form is easy to edit (painting a region amounts to adding and removing
cells), easy to combine with other regions (union, intersection and difference are
exact), and easy to keep under version control. In addition, geoxel representation is free 
from complex issues that vector formats can suffer from: intersecting polygon edges, 
misspecified vertex order, tiny polygons that cause numerical issues during computation. 
The cost to pay is the loss of ability to represent small (sub-meter) areas, which 
is well below the precision required for region mapping applications. 

## The file format

A geoxel file is plain UTF-8 text:

```
geoxel 1
---
language: Aari
glottocode: aari1239
converstion_stats:
  max_cell_level: 15
  area_diff: 0.00009
  area_sym_diff: 0.00624
---
17a50a014
17a50a034
17a50a03c
...
```

- The first line names the format and its version.
- Between the `---` lines is optional YAML metadata. Here it holds the language name,
  its Glottocode and statistics from the conversion (see below).
- Every following line is one cell, written as its S2 cell token (the cell id in
  hexadecimal, trailing zeros dropped). Lines are sorted, so a change to a region shows
  up as a small, local diff.

The tokens are standard S2 cell tokens, so any S2 implementation can read them; for
example, in R, `s2::s2_cell(tokens)`

## Conversion

The polygons were rasterized with a pre-release version of the geoxel library, using
the centre rule: a cell belongs to the region if its centre lies inside the polygon.

For each language, the converter tried cell levels 8 to 18, from coarsest to finest,
and kept the first level at which the symmetric area difference between the cells and
the polygon was at most 1%. Each file records the outcome under `conversion_stats`:

- `max_cell_level`: the finest cell level used
- `area_diff`: the relative difference in total area
- `area_sym_diff`: the area covered by only one of the two, relative to the polygon area

Most languages needed levels 14 to 17. Cells at those levels are about 550 m to 70 m
across, so the cell boundary stays within roughly 100 to 700 m of the polygon boundary.
That is well below the accuracy of the original maps.

For 53 very small languages, the 1% target was not reached even at level 18 (cells
of about 35 m). Their area difference is up to 6%.

## Size

All the files together take 77.5 MB, against 93.0 MB for the source GeoJSON. Much
of that saving comes from the large, detailed polygons. For simple polygons with few
vertices, the geoxel file is usually the larger one.

Each coarser cell level roughly halves a file's size. Painting regions by hand rarely
needs better than kilometre precision, and at that resolution the files would be
several times smaller.
