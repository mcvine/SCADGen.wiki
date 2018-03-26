The following code
```
        import numpy as np
        from instrument.geometry.pml import weave
        from instrument.geometry import shapes, operations
        pyramid = shapes.pyramid(thickness="20.*mm", width="20.*mm", height="110.*mm")
        pyramid_along_beam = operations.rotate(pyramid, transversal="1", angle="90.*deg")
        angles = np.arange(-160, 0., 15.)
        pyramids = [operations.rotate(pyramid_along_beam, vertical="1", angle='%s*deg' % a)
                    for a in angles]
        channels = operations.unite(*pyramids)

        hollow_cylinder = operations.subtract(
            shapes.cylinder(radius="55.*mm", height="50.*mm"),
            shapes.cylinder(radius="25.*mm", height="60.*mm"),
            )
        half_cylinder = operations.subtract(
            hollow_cylinder,
            operations.translate(
                shapes.block(height="110*mm", width="110*mm", thickness="110*mm"),
                transversal="-55.*mm",
                )
            )
        all = operations.subtract(half_cylinder, channels)
        weave( all, open('collimator.xml', 'wt'), print_docs = False )
```
generates a collimator.xml file that can be converted to openscad model using SCADgen:

![image](https://user-images.githubusercontent.com/1796155/37934040-01f6b224-311b-11e8-9a76-5bbf44a9c45e.png)
