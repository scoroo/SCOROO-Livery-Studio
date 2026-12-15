<p align="center"><img src="branding/icon-preview.png" width="100" alt="Drift Livery Studio"></p>

# Drift Livery Studio
**Assetto Corsa · Windows · Local Edition · v0.7.14 (experimental)**

A bilingual local livery, material and static parts editor by **scoroo**. Design directly on a 3D car or its UV map and export new skins without overwriting the originals.

> Repository setup in progress: this documentation is available now. The full v0.7.14 program and bundled assets must still be uploaded before Code → Download ZIP provides a runnable application.

## Features
- 3D showroom, UV editor, part/group selection, hide, isolate and explode.
- Editable decals, text, Oman plates, flags, graphics and color-only livery presets.
- Continuous multi-part projection; exterior-only targeting by default; shared UV warnings; background computation with progress and cancellation.
- Material Studio: extract/import maps, generate normals, use bundled procedural materials.
- 3D Parts Studio: donor meshes, static OBJ/GLB, editable projects and experimental car-copy export.
- Local decal library, custom fonts, undo/redo and independent skin export.

## Screenshot

![3D decal placement — development preview](docs/images/decal-preview.jpg)

Actual development screenshot, shown at reduced resolution. Full screenshots are included in the prepared package.

## Windows setup (after the full package is uploaded)
1. Download and extract the project outside the game folder.
2. Install [Python 3.11 or 3.12 (64-bit)](https://www.python.org/downloads/windows/) with Python on PATH. Use Edge or Chrome with hardware acceleration.
3. Run `Start_Studio.bat`. The first launch installs Pillow and numpy into a local virtual environment; internet access is required. Keep the console open.
4. Run `Create_Desktop_Shortcut.bat` to create the branded desktop shortcut.
5. Scan `assettocorsa/content/cars`, choose a car and its base skin, and load it.

## Workflow
- Select a part or a group; position decals in 3D and apply projection. Inspect shared UV warnings before accepting. Start with 2K decal resolution.
- Use Ready Liveries for editable color-only templates, and the UV editor for precision.
- Save a project before experimenting; export a new skin, then refresh Content Manager.
- Material Studio: pick a part, choose a material set, adjust repeat and normal strength, and apply compatible maps.
- Parts Studio: extract or import static meshes, transform them and save your parts project. Experimental car-copy export needs unpacked `data`, a new car ID and manual in-game testing.

## العربية
برنامج محلي لتصميم سكنات أسيتو كورسا وتعديل الخامات والقطع، بواجهة عربية وإنجليزية.

بعد رفع الحزمة الكاملة: فك الضغط وثبّت Python ثم شغّل Start_Studio.bat. لإنشاء اختصار سطح المكتب بالأيقونة الخاصة شغّل Create_Desktop_Shortcut.bat. اختر مجلد سيارات اللعبة، وحدد السيارة والسكن. حدد القطع التي تريدها ثم أضف الملصقات والكتابات واحفظ المشروع وصدّر سكنًا جديدًا. استخدم دقة 2K أثناء التصميم. تصدير سيارة معدلة ميزة تجريبية تحتاج اختبارًا داخل اللعبة.

## Known limitations
- Shared UV pixels cannot hold independent designs without modifying the model. Exterior classification depends partly on mesh/material names.
- WebGL2 preview differs from game shaders. Bundled materials are procedural, not photographic; true chrome reflection and per-decal emboss are not implemented.
- Car-copy export is experimental: original physics are retained; verify sound, animation, collisions, LOD and dash camera.
- No support for bypassing encrypted models. No claim of certified in-game compatibility.

## Credits and rights
Not affiliated with Kunos Simulazioni or any displayed brand. Review third-party asset redistribution rights before uploading them to this public repository. No software license has been assigned on behalf of the owner. Do not commit personal libraries, source cars, game files or user projects.
