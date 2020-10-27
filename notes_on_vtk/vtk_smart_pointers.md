[Notes on VTK](notes_on_vtk)

# VTK Smart Pointers #

Good tutorial on VTK smart pointers in VTK wiki:
[https://vtk.org/Wiki/VTK/Tutorials/SmartPointers](https://vtk.org/Wiki/VTK/Tutorials/SmartPointers)

I will try to follow the material in this tutorial, but with a bit more detailed discussion...

## TODO ##

- More links to other resources
- vtkSmartPointer and `auto`
- vtk::TakePointer and vtk::MakePointer (see discussion on vtk forum: [https://discourse.vtk.org/t/page-about-vtksmartpointer/4449](https://discourse.vtk.org/t/page-about-vtksmartpointer/4449))
- (advanced) vtkSmartPointer and stl containers
- (advanced) vtkSmartPointer and const-ness
- weak pointers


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

I personally find, that doing the things the way it is described above is
a good way, because it is explicit and we anyway according to our
conventions and/or best practices should use smart pointers with `vtkObject`s.

But one could argue, that it produces unneeded copying of objects
(which is in my view not really an issue), and besides, sometimes
we may receive raw pointers from some other functions... Besides, sometimes
there are already functions, which take raw pointers to `vtkObject`s as
arguments, so we need to understand, how it works.

In fact it also works quite straight forward. The fact, that reference count
is stored in the object itself (and not in the smart pointer, which references
it) allows us safely switch to raw pointers and back to smart pointers. And
implicit conversions make it convenient to use it.

```C++
    void setSomeObject(SomeVtkObject * rawPointer) {
        // inside function we can assign raw pointer to smart pointer
        // and reference counter will be properly increased
        // (and then decreased at the end of the lifetime of the smart pointer
        // variable).

        // `_someObject` is class variable declared as 
        // vtkSmartPointer<SomeVtkObject> _someObject;
        this->_someObject = rawPointer;
        // now we have it managed...
    }
```

Note, that if we don't need to assign it class variable, then we don't need to
use smart pointer within the function. Normal raw pointer will do the job,
as there is no reason for the underlying object to be destroyed till the end
of the function body (multithready is not considered here). This could be one
more argument from people arguing, that it is better to use raw pointers for
declaration of function arguments. Besides, signature looks little bit clearer.

Anyway, in my understanding, both considered examples are equally safe and
choosing one over another is mostly a matter of taste. I think, the second
one is more widespread.

Let's now see, how these functions may be called, and what happens.

First, let's say we have a function, which has a smart pointer as an argument:

```C++
    void myFunction1(vtkSmartPointer<SomeVtkObject> someObject);
```

It can be called with both: smart pointer and raw pointer:

```C++
    vtkSmartPointer<VtkSomeObject> smartPointer = vtkSmartPointer<vtkSomeObject>::new();
    myFunction1(smartPointer1);
    // OK. Copy of the pointer is created and passed to the function.
    // Reference counter is increased.

    VtkSomeObject * rawPointer = VtkSomeObject::New();
    myFunction1(rawPointer);
    // OK. `rawPointer` is implicitly converted to smart pointer with increasing
    // the reference count. The object is passed then as argument to the function
    //
    // Not sure, if the object is copied at this point, but important is, that
    // at the end same amount of object creations and deletions happens, which
    // brings reference count to the initial state after function completes (if
    // no additional references were created permanently inside the functions, like
    // in setter example above).
```

Now the other variant with arguments as a raw pointers:

```C++
    void myFunction2(SomeVtkObject * someObject);
```

It can be again called in two ways:

```C++
    vtkSmartPointer<VtkSomeObject> smartPointer = vtkSmartPointer<vtkSomeObject>::new();
    myFunction2(smartPointer1);
    // OK. Raw pointer is implicitly extracted from smart pointer
    // and passed to the function. Reference count is not increased,
    // which is not bad, because the object anyway will stay alive at
    // least unhtil the function returns. And if inside the function
    // smart pointer will be created, then the reference count will be
    // handled properly (increased).

    VtkSomeObject * rawPointer = VtkSomeObject::New();
    myFunction1(rawPointer);
    // OK. Raw pointer is just sent to the function. Nothing special
    // to discuss. Inside the function one can still create
    // smart pointers for this object, as discussed above.
```



## Returning smart (and raw) pointers from functions ##

Even though this topic seems to be very similar to the previous one and also
be very straight forward, it is actually not the case.

When we look at different cases, it will become clear, what may be the problem.

Case 1. Object is created inside the function without help of smart pointers
and returned as raw pointer:

```C++
    SomeVtkObject * createSomeObject() {
        SomeVtkObject * someObject = SomeVtkObject::New();
        return someObject;
    }
```

When this functions return an object it assumes, that the caller becomes
responsible for its destruction. I.e. the object has reference count 1 and
nobody is going to aver decrease it. So we need to do it after we done with
the object (either by explicitly calling `UnRegister()` on it or by wrapping
it into smart pointer with taking ownership, i.e. without increasing the
reference counter - methods `Take()` or `TakeReference()`).

```C++
    vtkSmartPointer<SomeVtkObject> someObject = vtkSmartPointer::Take(createSomeObject());
    // OK. Ownership is transfered to `someObject`, i.e. corresponding smart pointer
    // was created without increasing reference count, so it is now still 1
```

If we forget to take ownership, then the resource will be never deleted - memory leak.\

```C++
    vtkSmartPointer<SomeVtkObject> someObject = createSomeObject();
    // WRONG!!!
    // assigning result to smart pointer will increase reference counter to 2.
    // Now the underlying object will not be deleted, when `someObject` goes
    // out of scope.
```

Case 2. Object is owned already by some other object, but is given out as a raw
pointer.

```C++
    class OwnerClass {
        // ...
        SomeVtkObject * getObject() {
            return this->_object.Get();
        }

        private:
            vtkSmartPointer<SomeVtkObject> _object;
    };
```

In this case one is allowed to copy the smart pointer, but is not
allowed to take the ownership, because the `OwnerClass` still keeps
reference to it.

```C++
    vtkSmartPointer<SomeVtkObject> someObject = owner->getObject();
    // OK. Both: `someObject` and `owner` have ownership.
    // referenc count is 2.
    // When `someObject` goes out of scopy, `owner` still keeps
    // ownership and keeps object alive.
```

In constrast:

```C++
    vtkSmartPointer<SomeVtkObject> someObject = vtkSmartPointer<SomeVtkObject>::Take(owner->getObject());
    // WRONG!!!
    // Referenc counter is not increased and is still 1
    // When `someObject` goes out of scope, it decrements the reference
    // counter and the underlying object is deleted. Now `owner` has
    // dangling pointer!
```

As a resume from these two cases one may say, that from the declaration
of the function, which returns raw pointer one cannot say, if the ownership
should be taken or not (by the way, this problem exists also in non-VTK world
with normal pointers). This means, that documentation of the function is
required, which should explicitly state, if caller should take the ownership
or not.

Along with the the implementer of the function should be careful. Consider 
the following case:

Case 1A - Wrong!!! - return raw pointer to object created using smart pointer.

```C++
    SomeVtkObject * createSomeObject() {
        vtkSmartPointer<SomeVtkObject> someObject = vtkSmartPointer<SomeVtkObject>::New();
        return someObject.Get();
        // WRONG!!!
        // At this point `someObject` variable goes out of scope, reference counter
        // is decremented to 0 and underlying object is deleted.
        // So the function always retuns dangling pointer!!!.
    }
```

Conclusion from case 1A: If one plans to return object created inside the function as
a raw pointer, then the object should also be created as a raw pointer.

Now if we look at the case of returning smart poitners, the situation looks
pretty much the same: we don't know if we need to take the ownership.

No matter, if the underlying object was created inside the called function, or
is owned by some other object - the reference counter of returned object will
be 1. So we need to no separately if the object is owned by some one else, or not.
In first case we just assign it to smart poitner and increase counter. But if there
is no other owner, then we need to take ownership by using `Take()`.

And wenn we create object, which we plan to return as smart pointer we should
also be careful to create it using smart pointer. Otherwise when we return it,
smrat pointer will implicitly be created, which will increase the reference
counter to 2, so we will return the object with reference counter 2, so it
will never be deleted even if ownership will be taken by receiving variable.

TODO: Add code examples for last three cases.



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
