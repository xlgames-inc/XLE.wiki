#Destructors in classes with virtual methods

**Prefer** to always include a virtual destructor in any class with virtual methods.

**Consider** making that destructor out-of-line in a source file.

##Example

```C++
class ISomeInterface
{
public:
  virtual OnInput(const InputEvent&) const = 0;
  virtual Render() const = 0;

    // we have virtual methods, so we should also have a destructor.
  virtual ~SomeClass();
};
```

##Rationale

Consider the following case:

```C++
class ImplementedInterface : public ISomeInterface
{
public:
  static std::shared_ptr<ISomeInterface> Create();

  virtual OnInput(const InputEvent&) const;
  virtual Render() const;

  ~ImplementedInterface();
private:
  class Pimpl;
  std::unique_ptr<Pimpl> _pimpl;
};

std::shared_ptr<ISomeInterface> ImplementedInterface::Create()
{
  return std::make_shared<ImplementedInterface>();
}

ImplementedInterface::~ImplementedInterface()
{
  // some required cleanup...
}

void Function()
{
  auto ptr = ImplementedInterface::Create();
  ptr->Render();
  ptr.reset();
}
```
Here, we create a `ImplementedInterface` and then assign a `std::shared_ptr<ISomeInterface>` to it. We will then delete it via that pointer to `ISomeInterface`.

In this case, because we're deleting a pointer of type ISomeInterface, the destructor for ImplementedInterface() will only be called if ISomeInterface has a virtual destructor. Similarly, that members of ImplementedInterface will only be properly cleaned up if there is a virtual destructor.

This is particularly important to remember when writing an interface class that you expect another programmer to implement. We can't predict what other programmers are going to do, so it's best to stay on the safe side.

Since it's common for cases like this to occur for interface classes and class with virtual methods, we can create a general rule. Any class that has virtual methods should also have a virtual destructor.

###Another reason...

There's another important reason. In the C++ compilation process, we start off by compiling "translation units" (eg compiling .cpp files into .obj files), and then those translation units are linked together to create libraries and executables.

When we define an abstract interface class, often that class will only exist in a header file. If all of the methods are abstract with no implementation, then there doesn't need to be any implementation for that class in any .cpp file.

But there does need to be some compiler generated data associated with that class. At the least, this will be a virtual table (but it might also involve type information for RTTI or other compiler features).

That virtual table needs to allocated within one of the executable segments, just like a class-scope static variable. But when we declare a class-scope static variable, we must explicitly definite  it in a single .cpp file, right? If we don't define it, we get a linker error. Or if we define it in multiple files, we may also get linker errors. That definition determines which "translation unit" the data should belong to.

So, if the virtual table is just like a hidden class-scope static member, what translation unit does it belong to? The class is defined in a header file, and that header file could be #included into multiple .cpp files. So how does the compiler know where to put it?

If there are some implemented methods, then the problem becomes a little bit easier. The compiler can use the method implementations as a hint, and put the virtual table in the same translation unit.

So, this is another reason to include a virtual table, with an out-of-line  implementation in a .cpp file. That gives a hint to the compiler to place the virtual table in the same translation unit. For interfaces that are included into many .cpp files, this could reduce the linker workload a little bit by avoiding many duplicates of the same data.
