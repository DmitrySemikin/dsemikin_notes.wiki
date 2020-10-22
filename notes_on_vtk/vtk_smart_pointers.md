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

Constructor is protected, so creation of objects on stack, or using standard
`new` operator is not possible. Instead static factory method
[`vtkObject::New()`](https://vtk.org/doc/nightly/html/classvtkObject.html#a4d5b227267c076d6f9e38483370b6612)
has to be used to create objects on the heap. (Spoiler: there is better way -
using smart pointers - see below).

When the object is created with this method, count of references is 1.

Object is destroyed, when count of references goes down to 0.

To reduce references count one calls method
[`vtkObjectBase::Delete()`](https://vtk.org/doc/nightly/html/classvtkObjectBase.html#aa32595c1d2734908fe30344b77b77b32).
If count of references reaches 0, then the object is deleted.

One can explicitly increase and decrease reference count with methods:
`vtkObjectBase::Register()` and `vtkObjectBase::UnRegister()` (the latter
is effectively the synonym of `vtkObjectBase::Delete()`).

The idea is, that if some VTK object requests other object as an input
and needs to keep a reference to it (keep it alive), one doesn't need to worry
about it. One just creates the object, then passes it further and then
calls `Delete()` to show, that it is not needed anymore at this place. Consumer-object
in turn would call `Register()` (explicitly or implicitly via smart pointers)
to keep the object alive at least as long as it is needed. After it is not needed
anymore, the consumer will also call `Delete()` to notify about it.



### Example of manual handling of reference counting ###

So it could look like this (please, don't use this code - better use smart pointers):

```C++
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

```C++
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



## Smart pointers ##

The idea behind smart pointers is very simple: Smart pointer is a lightweight
object, which is normally created on the stack. It wraps pointer to vtkObject
and automatically unregisters it, when it goes out of scope.

(Of course, smart pointer unregisters the wrapped vtkObject, when in its
destructor.)

That is

```C++
    // To create object wrapped into smart pointer we create it in special way.
    // Details about it will be discussed later.
    vtkSmartPointer<MyObject> myObject = vtkSmartPointer<MyObject>::New();

    // Now we don't need to call myObject->Delete() - smart pointer will do it for
    // us, when it is out of scope.
    // (In fact we MUST NOT! call myObject->Delete() otherwise reference count will be wrong).
    
    // ...
```



## Creating objects wrapped into smart pointers. `vtkNew` class. ##

The most consize and idiomatic way of creating vtkObjects wrapped into smart
pointers is using `vtkNew` class:

```C++
    vtkNew<MyClass> myObject; // now myObject is (kind of) vtkSmartPointer to newly created object.
```

Interesting is, that `vtkNew` is not even a subclass of `vtkSmartPointer`.
Instead it is very slick standalone implementation of smart pointer, which
provides just couple of basic methods (like dereferencing and `GetPointer()`)
and `vtkSmartPointer` provides the whole bunch of automatic conversion methods
and overloads, so that object of type `vtkNew` can be used as if it were
`vtkSmartPointer` seamlesly.

But this class should not be used in method prototype declarations etc.
It should onbly be used for **creation of objects wrapped into smart pointer**.

For those, who don't like `vtkNew` or just uses older versions of VTK
another idiomatic way of creating vtkObjects wrapped into smart pointer
is using `vtkSmartPointer<>::New()` static factory method:

```C++
    vtkSmartPointer<SomeVtkObject> someVtkObject = vtkSmartPointer<SomeVtkObject>::New(); 
```

This method creates an object wrapped into smart pointer. The object's reference count
equals 1. So if no further references given out, then the object will be deleted as
soon as `someVtkObject` variable goes out of scope.



## Wrap existing object into smart pointer ##

It may happen, that we get object, which is not wrapped into smart pointer.

One way of this to happen is, if we have some custom factory method (probably
with arguments), which creates object and then just returns us raw pointer.

E.g. something like this:

```C++
    SomeVtkObject * CreateCustomizedVtkObject(/* some arguments) {
        SomeVtkObject * someVtkObject = SomeVtkObject::New();

        // customize object

        return someVtkObject;
    }
```

(At this point we should also consider - would it be possible to return smart 
pointer? - it will be discussed later).

If we want to avoid manual using of `Delete()` and benefit from using smart pointers
while using `CreateCusomizedVtkObject()` from the example above we need to be able
to wrap existing object into smart pointer.

`vtkSmartPointer` class has two method for this: static method
`vtkSmartPointer::Take()` and object method `vtkSmartPointer::TakeReference()`.

The static method `vtkSmartPointer::Take()` creates new smart pointer object, which wraps
given object without increasing reference count of the object.

```C++
    SomeVtkObject * someVtkObjectUnmanaged = GetRowVtkObject();
    // let's say, reference count of object someVtkObjectUnmanaged is 1 at this point

    vtkSmartPointer<SomeVtkObject> someVtkObjectManaged = vtkSmartPointer<SomeVtkObject>::Take(someVtkObjectUnmanaged)
    // reference count of the wrapped object is still 1, so it will be deleted
    // when smart pointer goes out of scope.

    // We are not allowed to call "Delete()" on unmanaged pointer anymore
    // and we should not use it at all, as it does not control the object anymore.
    someVtkObjectUnmanaged = nullptr;
```

More consize (and realistic) example with static method (without explicit
creation of raw-pointer variable):

```C++
    vtkSmartPointer<SomeVtkObject> someVtkObject = vtkSmartPointer<SomeVtkObject>::Take(GetRowVtkObject());
```

If we already have smart pointer object, then we may wrap raw pointer into it
using `TakeReference()` method:

```C++
    vtkSmartPointer<SomeVtkObject> someVtkObject; // empty
    someVtkObject.TakeReference(GetRawPointer()); // now it wraps object inside.
    // Object reference counter was not changed (e.g. it is still 1, if the object was
    // just created inside `GetRawPointer()`.
```

Beware, that static method does not modify current object, when called on existing object.
E.g. the code below is error:

```C++
    vtkSmartPointer<SomeVtkObject> someVtkObject;
    someVtkObject.Take(GetRawPointer); // <= ERROR!!! 
    // Error: Static method `Take()` did not modify `someVtkObject`.
    // Insead returned value had the reference, but it was not assigned, so
    // it was gone immediately.
    //
    // Instead `someVtkObject.TakeReference(...)` should have been called.
```

One can see, that those two calls are basically equal (even though the second
one is more error prone, thus not recommended):

```C++
    // Two ways to create object wrapped into smart pointer:

    // recommended way:
    vtkSmartPointer<SomeVtkObject> first = vtkSmartPointer<SomeVtkObject>::New();

    // same as above, but not recommended:
    vtkSmartPointer<SomeVtkObject> second = vtkSmartPointer<SomeVtkObject>::Take(SomeVtkObject::New());
```


## Many references to one object ##

Smart pointers become really useful, when they are used to share objects
between their multiple consumers, i.e. in the cases, when the objects
have multiple references.

But how does it happen, that object has multiple references managed by smart
pointers (so far we only had single smart pointer object referencing the
object of interest)?

In fact this is the simplest part. Reference counter is automatically
incremented, when smart pointers are assigned or copy-constructed.

```C++
    vtkNew<SomeVtkObject> someVtkObject;
    // someVtkObject has reference counter equal 1

    vtkSmartPointer<SomeVtkObject> anotherReference = someVtkObject;
    // Now underlying object has reference counter equal to 2
    // Notice, how `vtkNew()` object seamlesly works with vtkSmartPointer
    // Of course, same woud word, if the object would be created
    // with `vtkSmartPointer::New()`

    {
        vtkSmartPointer<SomeVtkObject> thirdReference = someVtkObject;
        // not reference counter is 3

        // ...
    }

    // now reference counter is again 2, because `thirdReference`
    // went out of scope and called `UnRegister()` on the underlying
    // object.
```

Note, then when existing smart pointer is assigned with a new object, the old
object (if any) is unregistered, which may lead to its destruction.

```C++
    vtkSmartPointer<SomeVtkObject> ref1 = vtkSmartPointer<SomeVtkObject>::New();
    // ref1 points to newly created object1

    vtkSmartPointer<SomeVtkObject> ref2 = vtkSmartPointer<SomeVtkObject>::New();
    // ref2 points to newly created object2

    ref2 = ref1;
    // Now ref2 also points to object1 (its reference count is 2), and no
    // smart pointers reference object2. ref2 has called UnRegister() on
    // it, so its reference counter is now 0 and it gets deleted.

    // Same would work if any: ref1 or ref2 or both were created
    // with `vtkNew`.
```

Same way it works with copy constructors.

```C++
    vtkNew<SomeVtkObject> ref1;
    vtkSmartPointer<SomeVtkObject> ref2(ref1);
    // ref2 points to the same object as ref1
    // reference count of the object is 2
```

In similar way raw pointer to vtkObject may be used to assign to
`vtkSmartPointer` or as argument in "copy-like" constructor
(argument is not of the type vtkSmartPointer, so it is not real copy-
constructor, but the idea is very similar).

```C++
    SomeVtkObject * rawPointer = previousOwner->GetRawPointer();
    // Let's assume, that `previousOwner` still manages the object
    // and we don't need to call `Delete()` on rawPointer.
    //
    // If we would like to just use this object in this scope, we would not
    // need smart pointers at all, because the object would be alive till
    // the end of the scope (let's not think about multithreading for now)
    // and we don't need to call "Delete()" at the end.
    //
    // In contrast, if we want to save the reference to this object
    // for later use in some other method, then we want to ensure, that
    // it does not get destroyed (call `Register()`), and then call
    // `UnRegister()`, when it is not needed anymore.
    //
    // For this smart pointers is the best solution
    // (assuming that classVariable is of type `vtkSmartPointer<SomeVtkObject>`):

    classVariable = rawPointer;

    // now we know, that underlying object will not be deleted untill
    // `classVariable` is alive, and that it will be autmaticlly destroyed
    // (or at least UnRegister()-ed) together with classVariable.

```

As already mentioned, same works in "copy-like" constructors, which may be
useful in initializer lists in constructors:

```C++
    class MyOwnerClass {
        private:
        vtkSmartPointer<SomeVtkObject> _classVariable;

        public:
        MyOwnerClass(SomeVtkObject * obj)
        : _classVariable(obj) // This increases reference-counter of obj
        {
            // ...
        }
    };
```

## Conversion between raw pointers and smart pointers ##

We saw, that when raw pointer is assigned or used to create smart pointer,
then the reference counter of underlying object is increased.

```C++
    vtkSmartPointer<SomeVtkObject> ref = rawPointer; // ref-counter is increased
    vtkSmartPointer<SomeVtkObject> ref2(rawPointer); // ref-counter is increased
```

But when the conversion is done in other direction, then reference counter
is not increased:

```C++
    SomeVtkObject * rawPointer = smartPointer; // ref-counter is not increased.
    SomeVtkObject * rawPointer2 = newObject; // ref-counter is not increased. RHS is vtkNew
```

The latter allows to use vtkSmartPointer variables directly as arguments
for the functions, which expect raw pointers as an argument type.


## Getting raw pointer or reference from smart pointer ##

It can be done using `Get()` or `GetPointer()` methods (synonyms) or
simply using implicit conversion discussed above:

```C++
    vtkSmartPointer<SomeVtkObject> ref = ...
    SomeVtkObject * rawPtr1 = ref.GetPointer();
    SomeVtkObject * rawPtr2 = ref.Get();
    SomeVtkObject * rawPtr3 = ref;
```

None of the above increases the reference counter of underlying object.

Dereference operator `*` naturally returns referene to an underlying
object (as one would naturally expect from any pointer). So this code
works:

```
    // prototype of myFunction():
    //     void myFunction(SomeVtkObject & obj);
    vtkNew<SomeVtkObject> someObject;
    myFunction(*someObject);
```

Dereferencing does not influence reference count.


## Passing smart (and raw) pointers to functions ##

If we look at the examples and situations, which we already discussed, there should be nothing unclear about passing smart pointers to functions as arguments.

The most straightforward example will work as expected:

```C++
    void myFunction(vtkSmartPointer<SomeVtkObject> someObject) {
        // smart pointer is passed by value, so it was
        // copied, which means, that the reference count of underlying
        // object was incremented.


        // ... use here the `someObject`

        // at the end of function body the argument
        // `someObject` goes out of scope, so the reference
        // cound is decremented and is the same as before the
        // call.
    }
```

Inside the function body we could assign the smart pointer to
some class variable of some object (e.g. if our function is constructor or setter), then the reference count is further increased and will be decreased, when class variable is reassigned or the owning object is destroyed.

TODO: not completed



## Returning smart (and raw) pointers from functions ##


## Different ways to create smart pointer ##

This section is going to partly repeat material from above.


## Can we unwrap object from smart pointer? ##

The only way I see is to extract raw pointer, manually call
`Register()` on it (to take ownership), and then assign
smart pointer with `nullptr` (or something else).

```C++
    vtkNew<SomeVtkObject> someRef;
    SomeVtkObject * rawPointer = someRef.GetPointer(); // referenc counter was not increased

    rawPointer->Register();
    // now raw pointer has control. Reference count is 2

    someRef = nullptr;
    // now someRef does not have control over the object.
    // ReferenceCount is 1, but this reference is now owned by `rawPointer`
```

## What about thread-safety? ##
