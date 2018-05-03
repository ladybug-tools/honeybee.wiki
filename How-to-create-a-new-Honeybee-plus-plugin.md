

### Is it possible to create a new honeybee[+] library for another 3d modeling tool?

One of the frequently asked questions is if it is possible to create a new honeybee[+] library for other 3d modeling tools (e.g. Blender, ArcGIS)? and if we're going to develop more [+] libraries.

The short answers are yes and yes if someone who is expert in the platform wants to get involved. The development is the easy part, and where it gets hard is the maintenance and support.

Before we get to how you can write a new library you need to understand the structure of the code. Honeybee consists of a [core library](https://github.com/ladybug-tools/honeybee) which is developed in python and is developed on top the simulation engines. The inputs are coordinates, numbers and other standard python inputs. The core library is relatively large and has taken most of the time for the development and since it works with standard inputs it's platform agnostic.

For instance you can create a honeybee surface by having the coordinates of the surface corners as a collection of (x, y, z) values. Then you can use `to_rad_string` and `to_ep_string` to get Radiance and EnergyPlus definitions for the surface.

![honeybee core](https://user-images.githubusercontent.com/2915573/29649249-fa3964d6-8860-11e7-9ec8-0ecf4418783e.png)

What the [+] libraries do is to add a collection of functions that takes geometry inputs and translates them to standard inputs for the core library. These libraries are much smaller and are platform specific but all of them must have the same name, input arguments and outputs. This pattern makes it possible to call the functions from inside the core library regardless of which [+] library is used.

![honeybee[+] libraries](https://user-images.githubusercontent.com/2915573/29649253-ff2c2258-8860-11e7-8b6d-94c3750a6e20.png)

### How does it look like in reality a.k.a show me the code!
Take [the honeybee-grasshopper as an example](https://github.com/ladybug-tools/honeybee-grasshopper/tree/master/honeybee). It currently consists of only two files: `__init__.py` and `plus.py`. To convert the core library to honeybee-grasshopper library all you need to do is to copy these two files in the honeybee installation folder.

![honeybee-grasshopper](https://user-images.githubusercontent.com/2915573/29649261-0918bdc6-8861-11e7-8cfd-237307a36b4c.png)

`__init__.py` will overwrite the __init__ file in the core library. The only difference between the two files is this line:

```python
setattr(sys.modules[__name__], 'isplus', True)
```
This line sets the `isplus` property for honeybee to True. This is important because all the methods inside core libraries which are using the [+] functions have a check for isplus. Take the [`from_geometry` method](https://github.com/ladybug-tools/honeybee/blob/df44000ad217e6a454e38dd664e623f8a14739a9/honeybee/hbfensurface.py#L100) for `HBSurface` as an example. This method calls functions from the [+] library to the geometry to coordinates. The first line in the method checks if the call is coming from a [+] library before executing the main part of the method, and that's why we need to overwrite `isplus` property.

```python
    assert honeybee.isplus, \
            '"from_geometries" method can only be used in [+] libraries.'
```

As you can see the code has no dependencies from Grasshopper or Rhino and so for your new library you can just copy the `__init__.py` from honeybee-grasshopper! Bingo.

The second file is the only file that you really need to re-write. In the [current version](https://github.com/ladybug-tools/honeybee-grasshopper/blob/30a8e955e53e9a799865a473725590a86539ca9f/honeybee/plus.py) there is only 3 methods that you need to re-write: *extract_geometry_points*, *xyz_to_geometrical_points* and *polygon*. The first one is the one that can take an hour or so but the other two function should take a couple of minutes to write. Once you have theses functions you basically have your new [+] library ready to go! As easy at that.

## What about the plugin itself? Can I recreate the nodes from one of the available plugins?
The answer depends on the platform. We have [a script that takes the Grasshopper components and creates the Dynamo nodes](https://www.youtube.com/watch?v=UVMwuBM4cns)! But this is possible because Dynamo nodes are XML files. The script uses [dyfpy](https://github.com/mostaphaRoudsari/dyfpy) library which can be modified for new platforms.

Get in touch if you need help or have any questions.