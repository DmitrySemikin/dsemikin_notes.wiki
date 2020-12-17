[Home](home) / [Other Notes](notes_other)

----------

# VS Code with CMake for C++ development #

* Install CMake, install VSCode.
* Open the directory with CMake project.
* `Ctrl + Shift + P` => type in "settings" => select "Preferences: Open Workspace Settings (JSON)". The file `<working_dir>/.vscode/settings.json` is created.
* Specify configuration options: add `cmake.configureSettings` (or `cmake.configureArgs`) with needed defines (see cmake settings reference: [https://github.com/microsoft/vscode-cmake-tools/blob/master/docs/cmake-settings.md#cmake-settings](https://github.com/microsoft/vscode-cmake-tools/blob/master/docs/cmake-settings.md#cmake-settings)).
* ? How to add libs etc while debugging


----------

[Home](home) / [Other Notes](notes_other)
