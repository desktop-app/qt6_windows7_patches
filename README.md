# qt6_windows7_patches

Patches that make **qtbase 6.12.1** build and run on **Windows 7, 8 and 8.1**, and restore
the ANGLE OpenGL ES / EGL backend Qt 6 dropped.

## Applying

```
git clone https://github.com/desktop-app/qt6_windows7_patches.git qt6_windows7
```

```
win32_win64:
    for %%i in (..\..\qt6_windows7\*.patch) do (
        git apply %%i --ignore-whitespace -v
        if errorlevel 1 (
            echo ERROR: Applying patch %%~nxi failed!
            exit /b 1
        )
    )
win:
    for /r %%i in (..\..\patches\qtbase_%QT%\*) do (
        git apply %%i --ignore-whitespace -v
        ...
    )
```

This series first, `qtbase_$QT` on top.

## The series

Cumulative, apply in order. `0001` is the upstream backport as it came, everything after it
is a separate change on top. Nothing here duplicates `qtbase_6.12.1` patches, they apply on top.

| Patch | Files | What it is |
| --- | --- | --- |
| 0001 | 39 | Windows 7 backport, from [qr243vbi/qt6windows7](https://github.com/qr243vbi/qt6windows7) |
| 0002 | 1 | DirectComposition on Windows 7 path, with `FLIP_SEQUENTIAL` |
| 0003 | 1 | 6.11 `notifyRoleChange` UI Automation call routed through wrapper |
| 0004 | 40 | ANGLE OpenGL ES and EGL backend, from [dimula73/qtbase](https://github.com/dimula73/qtbase) `for-krita/6.11.0`, minus its env-gated resize experiments |
| 0005 | 1 | ANGLE entry points resolved statically, so `libEGL.dll` and `libGLESv2.dll` are not shipped |
| 0006 | 1 | Render-to-texture hole clipped to repainted region, also from Krita fork |
| 0007 | 1 | Opaque windows on blit (DISCARD) swap chain so Present never blocks, same as `qtbase_6.12.1` change for stock path |
| 0008 | 10 | ANGLE device-loss and resource recovery ported from our Qt 5 patches |
| 0009 | 2 | GPU driver exclusions preserved when selecting ANGLE backends |
| 0010 | 1 | System DPI, metrics and font scaling preserved in legacy Windows shims |
| 0011 | 1 | ANGLE clear-surface resize and presentation failures propagated; normal flush is covered by common Qt patch 0064 |
| 0012 | 1 | GDI font database fallback for Windows 10 builds before 1709 |
| 0013 | 1 | Schannel credentials on Windows versions before 1903 |
| 0014 | 1 | ANGLE clear-surface path rejects a failed swap-chain allocation |
| 0015 | 1 | Win7 swap chain uses the Qt 6.12 render-target data layout |
| 0016 | 1 | Waitable timer Ex APIs are resolved at runtime |
| 0017 | 1 | Per-monitor DPI icon helpers are resolved at runtime |
| 0018 | 1 | DirectWrite glyph rendering on Windows 8.1 |
| 0019 | 1 | Avoid repeated warnings when IDWriteFactory2 is unavailable |
| 0020 | 1 | Qt logging looks up GetThreadDescription at runtime and falls back when it is unavailable |
| 0021 | 1 | Window icon DPI uses the existing legacy monitor DPI fallback |
| 0022 | 2 | Schedule short precise timers from one WinMM timer per dispatcher on Windows 7 |
| 0023 | 1 | Share short timers on Windows 8 and later and coalesce 1 ms wake-ups |

## What it does

Qt 6 assumes Windows 10 APIs are always present; the series resolves them at runtime and
falls back on Windows 7.

Short precise timers (1 to 999 ms) share a single WinMM source per event dispatcher.
This includes coarse timers promoted to precise by Qt. On Windows 8 and later, while
a 1 ms timer is active, that source ticks periodically with at most one wake-up queued.
Otherwise the dispatcher schedules the next deadline. If the shared source cannot be
armed, the existing individual timer fallback remains available.

DirectComposition is Windows 8+, so Windows 7 gets the plain swap chain path. QRhi over D3D11
also needs `ID3D11DeviceContext1` from the Platform Update (KB2670838); without it Qt falls
back to OpenGL, and ANGLE over Direct3D 9Ex covers drivers with no usable desktop OpenGL.

## Moving to a new Qt version

```
tools/port_to_version.sh v6.12.0 v6.12.1
```

Re-merges every patched file against upstream and regenerates the series into `<workdir>/out`,
one commit per patch. Review, then copy over. 6.11.2 to 6.11.3 merged without conflicts.

## Line endings

LF everywhere, pinned by `.gitattributes`, because qtbase is LF. A CRLF checkout makes every
file conflict during a port.
