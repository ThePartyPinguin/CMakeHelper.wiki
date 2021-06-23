This page contains a full version of the CMakeHelper json config file, and all the config value fully filled in.

This json has to be compliant with the included [schema](https://github.com/ThePartyPinguin/CMakeHelper/blob/master/src/schema/project-cmh-schema.json), this will also be assigned when creating a project.

```json
{
  "name": "project.name",
  "isRootProject": true,
  "relativePath": "realtive/path/from/workspace/root",
  "type": "executable",
  "version": "1.0.0",
  "language": {
    "C": 11,
    "CXX": 11
  },
  "sourceDirectory": "dir/of/source/files",
  "includeDirectories": [
    "any/include/directory/the/project/needs"
  ],
  "compileDefinitions": [
    "PRE_COMPILE",
    "DEFINITIONS"
  ],
  "configHeader": {
    "input": "input/file/header.h",
    "output": "output/file/header.h"
  },
  "libraries": [
    {
      "name": "libraryName.dll",
      "includeDirectories": [
        "Special/include/dir/for/this/library"
      ]
    }
  ],
  "packages": [
    {
      "name": "NameOfThePackage",
      "libraries": [
        "nameOfTheLibrary",
        "orCMakeVars"
      ],
      "includeDirectories": [
        "Package/include/dir",
        "orCMakeVars"
      ]
    }
  ],
  "projectLinks": [
    "name.of.another.cmake.project"
  ],
  "outputDirectory": "output/dir/of/theproject",
  "preCompiledHeader": "path/to/precompiled/header.h",
  "platform": {
    "win32": {
      "binary": {
        "name": "project.binary.name.windows",
        "useTargetSubSystem": true
      },
      "compileDefinitions": [
        "WINDOWS_ONLY",
        "COMPILE_DEFINITIONS"
      ],
      "includeDirectories": [
        "windows/only/include/dirs"
      ],
      "packages": [
        {
          "name": "windows_only_package",
          "libraries": [
            "windows_only_lib.dll"
          ],
          "includeDirectories": [
            "windows/only/package/include/dir"
          ]
        }
      ],
      "projectLinks": [
        "name.of.another.cmake.project"
      ],
      "libraries": [
        {
          "name": "libraryName.dll",
          "includeDirectories": [
            "Special/include/dir/for/this/library"
          ]
        }
      ]
    },
    "unix": {
      "binary": {
        "name": "project.binary.name.unix",
        "useTargetSubSystem": true
      },
      "compileDefinitions": [
        "UNIX_ONLY",
        "COMPILE_DEFINITIONS"
      ],
      "includeDirectories": [
        "unix/only/include/dirs"
      ],
      "packages": [
        {
          "name": "unix_only_package",
          "libraries": [
            "unix_only_lib.dll"
          ],
          "includeDirectories": [
            "unix/only/package/include/dir"
          ]
        }
      ],
      "projectLinks": [
        "name.of.another.cmake.project"
      ],
      "libraries": [
        {
          "name": "libraryName.dll",
          "includeDirectories": [
            "Special/include/dir/for/this/library"
          ]
        }
      ]
    },
    "apple": {
      "binary": {
        "name": "project.binary.name.apple",
        "useTargetSubSystem": true
      },
      "compileDefinitions": [
        "UNIX_ONLY",
        "COMPILE_DEFINITIONS"
      ],
      "includeDirectories": [
        "apple/only/include/dirs"
      ],
      "packages": [
        {
          "name": "apple_only_package",
          "libraries": [
            "apple_only_lib.dll"
          ],
          "includeDirectories": [
            "apple/only/package/include/dir"
          ]
        }
      ],
      "projectLinks": [
        "name.of.another.cmake.project"
      ],
      "libraries": [
        {
          "name": "libraryName.dll",
          "includeDirectories": [
            "Special/include/dir/for/this/library"
          ]
        }
      ]
    }
  },
  "sourceFiles": [
    "path/to/a/sourcefile.c",
    "path/to/a/sourcefile.h",
    "path/to/a/sourcefile.hpp",
    "path/to/a/sourcefile.cpp"
  ],
  "childProjects": [
    "relative/path/from/this/config/file/to/another"
  ]
}
```