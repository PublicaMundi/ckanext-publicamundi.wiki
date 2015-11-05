## Notes on design of multilingual datasets

```python

## Interfaces ## 

class IObject(Interface):
    # Basic interface for all metadata objects
    def to_dict(): pass
    def from_dict(d): pass
    #  ... more method signatures ...

class ITranslatableObject(IObject):
    def source_locale():
       '''Return locale in which source object is expressed'''
            
    def translate_field(key, locale):
       '''Add a new translation in target locale for a given key. 
       This translation should live inside the context of this object.
       ''' 

class ILocalizedObject(ITranslatableObject):
     def locale(): 
        '''Return target locale'''

## Interfaces from schema designer ##
 
class IFoo(IObject):
   # Define an arbitrary schema e.g. INSPIRE, NASA ...
       
## Adaptation ## 

def translation_for(obj, source_locale=None):
   '''Adapt an object to a ITranslatableObject interface.
   If source_locale is not given, try to deduce it from obj.
   '''

def localized(translatable_obj, locale, lazy=False):
   '''Adapt an ITranslatableObject to a ILocalizedObject object for a given locale.
   If lazy, return an object deferring all actual lookups until needed.
   '''

## Classes ##

class Object:
   implements(IObject)
   # Implementation (ours!)
   # ...

class Foo(Object):
   implements(IFoo) # IFoo is an arbitrary interface that inherits from IObject
   # Implementation (schema designer/implementor)
   # ...

class TranslatableObject(Object):
   implements(ITranslatableObject)
   # Implement additional methods from ITranslatableObject (ours!)
   # ...

class LocalizedObject(TranslatableObject):
   implements(ILocalizedObject)
   # Implement: create a snapshot with every attribute localized 
 
class LazyLocalizedObject(TranslatableObject):
   implements(ILocalizedObject)
   # Implement: prevent write access, proxy all read access to parent, 
   # do not lookup until needed.   

```


 