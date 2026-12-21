# Windows environment for the winter reconstruction

1. Use the Workspace NVIDIA driver and Blender installation.
2. Install the current Microsoft Visual C++ runtime for the compiled OpenEXR, xatlas and Mitsuba dependencies.
3. Install the project’s Python and Node dependencies on snapshot builds. Keep scene regeneration and renders on demand.

On the Tesla T4, the OpenEXR round trip was exact. Mitsuba’s camera and light tracers measured 0.6195 and 0.6205 mean linear radiance on a diffuse plane under a point light.
