How should we define and also register a new (metadata) schema ??

A simple solution could use named null adapters (i.e. named implementors) to `IMetadata`:

#### 1.a. Decorate your class

```python

## Define schema ##

class IFooMetadata(IMetadata):
    # Define schema ...

## Implement schema ##

@dataset_type("foo")    # register as named implementation of IMetadata
@object_null_adapter()  # register as default (unnamed) implementation of IFooMetadata
class FooMetadata(Metadata):
   implements(IFooMetadata)
   # Implement schema (or just use base functionality)
   
```

So, in this case, we just have to provide a proper `dataset_type` decorator:
```python
def dataset_type(name):
    def decorate(cls):
        # a. Register cls as a named null adapter for IMetadata
        # b. (optional) Store the dataset type as class attribute e.g. cls.__dataset_type__
        return cls 
    return decorate
```

#### 1.b. Provide ini settings

The schema designer should somehow instruct our extension to load the module. Expect configuration settings of this kind:

```ini
ckanext.publicamundi.dataset_types = foo inspire nasa_dif
# Provide the full module path
ckanext.publicamundi.dataset_type.foo.module = foo.spam.types
# More  ...
``` 

Alternatively, we could expect a path to a class, so that the schema designer doesn't have to decorate the class (since we can do it afterwards). For example:

```ini
ckanext.publicamundi.dataset_type.foo.type = foo.spam.types:Foo
```

