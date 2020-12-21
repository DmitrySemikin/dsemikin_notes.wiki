[Home](home) / [Notes on VTK](notes_on_vtk)

----------

# VTK Data Structures (for vtkUnstructuredGrid and in general) #

## Some official resources about data representation in VTK ##

* [Data structures discussion in VTK Book (Chapter 5)](https://kitware.github.io/vtk-examples/site/VTKBook/05Chapter5/)
* [Mesh types (Dataset types) in VTK Book](https://kitware.github.io/vtk-examples/site/VTKBook/05Chapter5/#56-types-of-datasets)
* [Tuples in VTK Book](https://kitware.github.io/vtk-examples/site/VTKBook/05Chapter5/#the-tuple-abstraction)
* [Data arrays in VTK Book](https://kitware.github.io/vtk-examples/site/VTKBook/05Chapter5/#58-putting-it-all-together)
* [Wiki Tutorial about data arrays (pretty advanced stuff)](https://vtk.org/Wiki/VTK/Tutorials/DataArrays)

Specific classes

* [`vtkUnstructuredGrid`](https://vtk.org/doc/nightly/html/classvtkUnstructuredGrid.html)
* [`vtkCellArray`](https://vtk.org/doc/nightly/html/classvtkCellArray.html)
* [`vtkDataArray`](https://vtk.org/doc/nightly/html/classvtkDataArray.html)


## Why `vtkUnstructuredGrid`? ##

In the project, which I am going to develop I I am going to use almost exclusively
unstructured grids (at least for now). So I am mostly interested about this dataset
type. But I guess, that some basic part (e.g. related to data arrays) is relevant
to all dataset types (mesh types). But even pieces, which are specific to unstructured
grids may have some ideas, which are still relevant for other types of datasets.


## Data structures - bottom up approach ##

### Tuples (within Data Arrays) ###

In the description of API or names of the methods of different data structures in VTK
one may often see the word "tuple" even though there is no correspnding type present
(don't confuse with [`vtkTuple`](https://vtk.org/doc/nightly/html/classvtkTuple.html)).

E.g. method `vtkDataArray::InsertTupple()`.


### IdType ###

### Data Arrays ###

----------
[Home](home) / [Notes on VTK](notes_on_vtk)
