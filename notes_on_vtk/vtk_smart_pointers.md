# VTK Smart Pointers #

Good tutorial on VTK smart pointers in VTK wiki:
[https://vtk.org/Wiki/VTK/Tutorials/SmartPointers](https://vtk.org/Wiki/VTK/Tutorials/SmartPointers)

I will try to follow the material in this tutorial, but with a bit more detailed discussion...



## `vtkObject` and reference counting ##

The object is discussed in "VTK User Guide (ed.11)", p.20 (p.35 in PDF), section "3.1 System Architecture", subsection "Low-Level Object Model".

[`vtkObject`](https://vtk.org/doc/nightly/html/classvtkObject.html) among other things provides reference counting
(also partly declared/implemented in
[`vtkObjectBase`](https://vtk.org/doc/nightly/html/classvtkObjectBase.html)
).

Constructor is protected, so creation of objects on stack, or usign standard
`new` operator is not possible. Instead static factory method
[`vtkObject::New()`](https://vtk.org/doc/nightly/html/classvtkObject.html#a4d5b227267c076d6f9e38483370b6612)
has to be used to create objects on the heap. (Spoiler: there is better way -
see below).

When the object is created with this method, count of references is 1.

Object is destroyed, when count of references goes down to 0.

To reduce references count one calls method
[`vtkObjectBase::Delete()`](https://vtk.org/doc/nightly/html/classvtkObjectBase.html#aa32595c1d2734908fe30344b77b77b32).
If count of references reaches 0, then the object is deleted.

One can explicitly increase and decrease reference count with methods:
`vtkObjectBase::Register()` and `vtkObjectBase::UnRegister()` (the latter
is effectively the synonym of `vtkObjectBase::Delete()`).

The idea is, that if some vtk object requests other object as an input
and needs to keep a reference to it (keep it alive), one doesn't need to worry
about it. One just creates the object, then passes it further and then
calls `Delete()` to show, that it is not needed anymore at this place. Consumer-object
in turn would call `Register()` (explicitly or implicitly via smart pointers)
to keep the object alive at least as long as it is needed. After it is not needed
anymore, the consumer will also call `Delete()` to notify about it.



### Example of manual handling of reference counting ###

So it could look like this (please, don't use this code - better use smart pointers):

```
    // ...

    // Create vtkObject (subclass of it)
    MyVtkObject * myVtkObject = MyVtkObject::New();

    // Pass it further to some consumer. The consumer will take
    // care to increase reference count to make sure, that the
    // object is not deleted, while it is being used (see also below).
    myVtkConsumer->SetMyVtkObject(myVtkObject);

    // At this place we don't need the object anymore, which we signal
    // through calling `Delete()` method. `UnRegister()` would do
    // exactly the same job. Note, that as soon as `myVtkConsumer`
    // increased the reference count of `myVtkObject`, it will not be
    // deleted at this place.
    myVtkObject->Delete();

    // ...
```

And inside `MyVtkConsumer` it could look like this:

```
    // ...

    MyVtkConsumer::~MyVtkConsumer() {
        // ...
        if (this->myVtkObject != nullptr) {
            this->myVtkObject->Delete();
        }
        // ...
    }

    MyVtkConsumer::SetMyVtkObject(MyVtkObject * myVtkObject) {
        if (this->myVtkObject != nullptr) {
            this->myVtkObject->Delete(); // show, that we don't need current object anymore
        }
        myVtkObject->Register(); // Show that we want to keep new myVtkObject alive while we use it.
        this->myVtkObject = myVtkObject; // Keep reference to the new myVtkObject
    }

    // ...
```

Better way of doing it is using smart pointers, to which the rest of this document is devoted.



## Smart pointers and creating an objects ##




## What about thread-safety? ##
