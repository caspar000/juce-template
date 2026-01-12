1. Download dependencies
```
cmake -S . -B build
```

2. Build the project
```
cmake --build build
```

The project will only build `VST3` and `Standalone` by default. Modify the `FORMATS` of the `juce_add_plugin` to build for other targets. The built applications are located in the following folders:

```bash
build/plugin/AudioPlugin_artefacts/VST3
build/plugin/AudioPlugin_artefacts/Standalone
# etc.
```

If you want the `VST3` to be copied to the default VST3 directory, make sure you include the following in the `juce_add_plugin`

```c
// plugin/CMakeLists.txt

juce_add_plugin(${PROJECT_NAME}
    COMPANY_NAME "DarkroomDSP"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    PLUGIN_MANUFACTURER_CODE DDSP
    PLUGIN_CODE AUPL
    FORMATS VST3 Standalone
    PRODUCT_NAME "YourPluginName"

    // Add this line
    COPY_PLUGIN_AFTER_BUILD TRUE
)
```

---

# Running Tests

1. Build the plugin

```
cmake --build build
```

2. Go to the build directory

```
cd build
```

3. Run the tests
```
ctest
```

The default test is made to fail on purpose.

---

# AudioPluginHost with VSCode

Create `.vscode/launch.json` file. Edit the `program` key path to the existing AudioPluginHost instance.
You can specify the saved `.filtergraph` file in the `args` keyword. I usually keep it in the `resources` folder of the root directory along with all the audio test files.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug with AudioPluginHost",
            "type": "lldb-dap",
            "request": "launch",
            "program": "/Users/vanir/JUCE/extras/AudioPluginHost/Builds/MacOSX/build/Release/AudioPluginHost.app",
            "args": ["/Users/vanir/Code/juce-projects/juce-template/resources/audioplugin.filtergraph"],
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

After building the project, you can use the "Debug > Start Debugging" command to run the debugger and open AudioPluginHost.
