# `IOsuNativeObject<T>`
Classes marked as a native object via `IOsuNativeObject<T>` will source-generate a native struct representation of the object. Inside these classes, the `OsuNativeField` and `OsuNativeFunction` attributes apply.

These structs act as a native representation of the managed object, containing the handle to the managed object (see Managed Handles) and potentially other fields (see OsuNativeField). They are supposed to be returned to the caller, passing back the handle and optionally additional information.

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

# `OsuNativeField`
Fields marked with the `OsuNativeField` attribute are included in the source-generated native struct.

The name of the field is determined by the field name, trimming a potential `_` and capitalizing it in pascal case.

Example:
*source*
```cs
public class BeatmapObject : IOsuNativeObject<FlatWorkingBeatmap>
{
    [OsuNativeField]
    private readonly int _beatmapId;
}
```
*generated*
```cs
internal unsafe struct NativeBeatmap
{
    public required ManagedObjectHandle<FlatWorkingBeatmap> Handle;
    public required int BeatmapId;
}
```