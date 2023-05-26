Welcome to the `metahuman-animator` wiki! The `metahuman-animator` project is a proof-of-concept to leverage Unreal and the MetaHuman framework to render face/body stimuli for psychophysics research. This wiki outlines the progress made on this endeavour. 

## Requirements

To render MetaHuman stimuli using Unreal, you need the following software/libraries/plugins:

- [Unreal Engine](https://www.unrealengine.com/en-US/download) (version 5.1, as the MetaHuman plugin is only available for 5.1); download via the Epic Games launcher
- [MetaHuman plugin](https://www.unrealengine.com/marketplace/en-US/product/metahuman-plugin) (only necessary if you want to create MetaHumans from 3D scans/data)

Note that Unreal Engine (UE) is available cross-platform (Windows, Linux, Mac) but the MetaHuman plugin is only available for Windows! Also, be aware that UE takes up *a lot* of your hard disk storage (on my laptop, it was about 50GB). 

Also, if you want to use Unreal's Python API (i.e., control Unreal Engine through Python commands), I recommend to do so via the [VSCode](https://code.visualstudio.com/) editor in combination with the [Unreal Engine Python](https://marketplace.visualstudio.com/items?itemName=NilsSoderman.ue-python) plugin for VSCode (by Nils Soderman). Using this plugin is way more convenient than copy-pasting code into Unreal's Python cmd console. 

## Conceptual workflow

This proof-of-concept is stringing together data, tools, and software packages from different sources. The text below tries to clarify this workflow in a conceptual manner. In general, we can distinguish three elements in this work flow:

- The input data, i.e., the 3D faces/bodies
- The intermediate representation of the data, i.e., the transformed static (3D) or dynamic (4D) faces/bodies
- The output data, i.e., the rendered image (3D) or video (4D) from the intermediate representation

The input data must be (textured) 3D data, which can vary substantially in terms of complexity, from simple (textured) static meshes without joints (e.g., 3D data in obj files) to more extensive representations of 3D data including joints (e.g., 3D in FBX files). These input data can be rendered with any (3D) rendering program either manually (e.g., Blender, UE, Unity) or programatically (e.g., [pyrender](https://pyrender.readthedocs.io/en/latest/), [PyTorch3D](https://pytorch3d.org/)). This proof-of-concept project uses Unreal Engine as the 3D rendering program, as it is very extensive, offers state-of-the-art rendering quality, and is well-maintained (and funded). And importantly, is integral to the MetaHuman project.

The term "MetaHuman" refers to both the UE plugin itself as well as the specific 3D data object/represention of humans this plugin uses/offers. A "MetaHuman" object in Unreal is relatively detailed (including hair) and can be animated, leading to state-of-the-art full body stimuli. The downside of using MetaHumans is that they can only be created and rendered using UE, which is relatively difficult to use. (Technically, you can export them to other 3D software programs, like Maya, but those programs are as complicated as UE.)

