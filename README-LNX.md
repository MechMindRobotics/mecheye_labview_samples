# Split LNX Profiler LabVIEW

Open `LNX_Main.vi` to discover and connect to a split LNX profiler, configure acquisition, display intensity and depth images, and save XYZ point clouds. The VI uses LabVIEW 2023 format and requires Windows x64, LabVIEW x64, .NET Framework 4.8, and the matching Mech-Eye SDK runtime.

## Directory layout

The examples share the SDK runtime in its standard directories. Keep this directory tree together when moving the package:

```text
API/
  dll/
    MechEyeApi.dll
    MechEyeApiCSharpNative.dll
    MechMindGenTL*.cti
    ... other SDK native dependencies
    net48/
      MechEyeApiNet.dll
      LnxLabViewSdk.dll
      LnxLabViewAlgorithms.dll
      ... other SDK .NET dependencies
      x64/libSkiaSharp.dll
  samples/labview/
    README-LNX.md
    config/lnx_profiler/
      xyz-correction.json
      xyz-demo-transform.json
    lnx_profiler/
      ... all LNX VI files
```

The `lnx_profiler` directory contains only VI files. `LnxLabViewSdk.dll` adapts the saved LabVIEW interfaces to the current SDK; `LnxLabViewAlgorithms.dll` provides point-cloud processing support. Both use the shared `API/dll/net48` directory. SDK libraries are reused without modification.

## Open Main

Open `API/samples/labview/lnx_profiler/LNX_Main.vi` directly with LabVIEW x64. No project file or preparation script is required in the installed package.

Acquisition modules and support VIs are implementation dependencies in the same VI directory.

Keep the shared SDK libraries in the directory layout above. Close copies of the same VI from other directories before switching packages.

After updating the shared libraries, close LabVIEW and reopen the VI to release the previous assemblies. Missing-file or SDK-version diagnostics require the complete matching SDK runtime. If LabVIEW reports an obsolete `MechEyeApiNet` binding redirect in `LabVIEW.exe.config`, back up that host configuration, remove only the obsolete SDK redirect, restart LabVIEW, and open the VI again.

## Discovery and acquisition

1. Run Main with an empty `ipAddress` to discover cameras. The device list remains visible, and the panel displays: `Enter a camera IP address, then click the Run arrow again to connect.` This discovery-only run ends with error code zero.
2. Enter the camera IP in `ipAddress`, then click the LabVIEW Run arrow again. The example connects and reads its current settings. Check the connection indicator.
3. Select `Software` for the data trigger and `FixedRate` for the line trigger. Start with single-frame acquisition, 64 scan lines, and a 5000 ms timeout.
4. Enable point-cloud saving and select a new PLY path in an existing writable folder. Click `开始采集` (Start acquisition). Check the intensity/depth images, saved PLY, and runtime status.
5. Click `停止采集` (Stop acquisition) to cancel a pending capture while retaining the connection. Click `断开连接` (Disconnect) to end the VI, release resources, and disconnect. Click the Run arrow to start a new session.

Exposure, gain, scan-line count, X resolution, scan rate, trigger sources, and encoder interval configure the next capture. Changes affect the camera; restore the settings required by your application after testing.

Allow enough time to scan the requested lines. For example, 10000 lines at 1000 Hz require about 10 seconds of scanning, so use a timeout of at least 15000 ms. External data triggering and encoder-based line triggering require a real signal source. A software trigger does not generate encoder pulses.

An acquisition timeout reports code 5003 and keeps the connection available. Check the signal source, line count, scan rate, and timeout, then start acquisition again. Invalid nonempty IP addresses, communication failures, parameter failures, and saving failures retain their error diagnostics. A saving failure ends the session; choose a writable path with an existing parent folder before retrying.

Main displays intensity and depth images. Saved PLY point clouds can be opened in other software.

## Process a saved point cloud

The former FullPipeline entry is replaced by two explicit steps: use Main to save a new PLY file, then open `LNX_Example_TransformXYZ.vi` to process that file with the correction options in `config/lnx_profiler/xyz-correction.json`. The offline example writes `corrected.ply` and `report.json` in a new output directory and returns the report through `Result JSON`.

Main saves the acquired point cloud; it does not automatically run the offline correction or produce its report. The retained algorithm support VIs provide the shared processing implementation.

## Image display

Intensity uses grayscale: low intensity is dark and high intensity is bright, with a fixed 0 to 255 scale, including all-zero and constant frames. Depth uses grayscale with a range calculated from depth values, in millimetres. Each image and its colorbar share the same mapping. NaN samples do not affect the range; a constant or all-invalid depth frame uses a nonzero display span.

## Custom reference frame

Configure and apply the custom reference frame in Mech-Eye Viewer first. In Main, use the `启用自定义坐标系` (Enable custom coordinates) switch, to the right of and aligned with the point-cloud saving switch, to select the coordinate system for the next acquisition. A running acquisition retains its current setting; stop it and start again to apply a changed switch state or updated Viewer configuration.

When enabled, depth values and the saved point cloud use the Viewer-configured transform. Intensity values remain unchanged. When disabled, output uses the camera reference frame. An unavailable or invalid transform produces an error instead of silently using camera coordinates.

The depth image keeps the original sensor grid and contains each point's transformed Z value. It is not rasterized again using the transformed XY coordinates.
