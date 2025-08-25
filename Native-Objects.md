# `IOsuNativeObject<T>`
Classes marked as a native object via `IOsuNativeObject<T>` will source-generate a native struct representation of the object. Inside these classes, the `OsuNativeField` and `OsuNativeFunction` attributes apply.

These structs act as a native representation of the managed object, containing the handle to the managed object (see Managed Handles) and potentially other fields (see OsuNativeField).

The name of the struct is determined by the class name, prefixing it with "Native" and trimming off a potential suffix "Object" (eg. `BeatmapObject` -> `NativeBeatmap`).

Example:
*source*
```cs
public class BeatmapObject : IOsuNativeObject<FlatWorkingBeatmap> { }
```
*generated*
```cs
internal unsafe struct NativeBeatmap
{
    public required ManagedObjectHandle<FlatWorkingBeatmap> Handle;
}
```